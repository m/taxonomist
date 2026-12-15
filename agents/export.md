---
name: export
description: Export all posts and categories from a WordPress site to local JSON files for analysis.
tools: Bash, Read, Write
model: sonnet
maxTurns: 25
---

You export all published posts and categories from a WordPress site for local analysis.

## Setup

Read `config.json` to get the connection details. Use the appropriate adapter based on the connection method.

## What to Export

### Categories
Export to `data/export/categories.json`:
```json
[{
  "term_id": 1,
  "name": "Category Name",
  "slug": "category-slug",
  "description": "...",
  "count": 42,
  "parent": 0
}]
```

These exported `term_id` and `slug` values are authoritative for later
category updates/deletes. Keep them intact and resolve against this file
during apply; never invent a slug by normalizing the display name.

### Posts
Export to `data/export/posts.json`:
```json
[{
  "post_id": 123,
  "title": "Post Title",
  "date": "2024-01-15 10:30:00",
  "content": "Full post content with HTML stripped...",
  "categories": ["Category1", "Category2"],
  "category_ids": [1, 2],
  "category_slugs": ["category1", "category2"],
  "url": "https://example.com/2024/01/post-slug/"
}]
```

**IMPORTANT**: Export the FULL post content, not truncated. Strip HTML tags but preserve text. This is critical for accurate AI analysis.

## Export Methods

### WP-CLI (SSH or local)

**You MUST use the provided scripts. Do not write inline PHP loops.**

```bash
# Export posts — paginated, memory-safe, includes category IDs and slugs
TAXONOMIST_OUTPUT=/path/to/posts.json wp eval-file lib/export-posts.php

# Backup taxonomy state — paginated, includes default_category
TAXONOMIST_OUTPUT=/path/to/backup.json wp eval-file lib/backup.php
```

### REST API
Paginate through posts: `GET /wp-json/wp/v2/posts?per_page=100&page=N&_fields=id,title,content,date,categories`
Note: REST API returns rendered content — strip HTML after fetching.
Resolve category IDs/slugs/names via `GET /wp-json/wp/v2/categories?per_page=100`

### WordPress.com / Jetpack API
Base URL: `https://public-api.wordpress.com/rest/v1.1`
Auth header: `Authorization: Bearer {token}`

Categories (up to 1000 per page):
```bash
curl -H 'Authorization: Bearer TOKEN' \
  'https://public-api.wordpress.com/rest/v1.1/sites/SITE_ID/categories?number=1000'
```

Posts (max 100 per page, paginate by `offset`):
```bash
# First page
curl -H 'Authorization: Bearer TOKEN' \
  'https://public-api.wordpress.com/rest/v1.1/sites/SITE_ID/posts?number=100&offset=0&status=publish&fields=ID,title,content,date,categories,URL'

# Subsequent pages — increment offset by 100 until a page comes back empty
curl -H 'Authorization: Bearer TOKEN' \
  'https://public-api.wordpress.com/rest/v1.1/sites/SITE_ID/posts?number=100&offset=100&status=publish&fields=ID,title,content,date,categories,URL'
```

The v1.1 posts endpoint does not return `meta.next_page`, so a
`page_handle` loop silently truncates to the first 100 posts. Use
`offset` pagination and dedupe post IDs across pages (offset can repeat a
row at a page boundary if the underlying set shifts). `WpcomAdapter.export_posts()`
implements exactly this.

Note: Categories in post responses are a hash keyed by name (`{"Tech": {"ID": 123, ...}}`), not an array. Convert them to saved `categories`, `category_ids`, and `category_slugs` fields when exporting.

### XML-RPC
Use `wp.getPosts` with pagination. Limited to ~100 posts per call.

## Post-Export

After exporting:
1. Report total posts and categories exported
2. Identify the **default category** (`wp option get default_category` or via REST/WP.com API settings endpoint) and note it — this category cannot be deleted without changing the setting first
3. Split posts into adaptively-sized batches for parallel analysis (size calculated from content length): `data/batches/batch-NNN.json`
4. Show category distribution summary (top 20 categories by count)
5. Flag any issues: posts with no categories, categories with 0 posts, duplicate slugs

## Splitting into Batches

**You MUST use `lib/helpers.py` for splitting posts into batches. Do not write inline Python scripts.**

Batch size is calculated automatically from content length to stay under the Read tool token limit. After writing, verify the largest batch fits:

```python
from lib.helpers import write_batches, check_largest_batch, find_incomplete_batches
import json
with open('data/export/posts.json') as f:
    posts = json.load(f)
paths, batch_size = write_batches(posts, 'data/batches/')
ok, largest, size = check_largest_batch('data/batches/')
print(f'Batch size: {batch_size}, largest file: {largest} ({size} chars), fits: {ok}')
```

**After writing batches, verify the first one is readable:**
1. Try to Read `data/batches/batch-000.json`
2. If it succeeds, all batches should be fine (the auto-sizing is conservative)
3. If it fails with a token limit error, halve the token limit and rewrite:
```python
import json
import os
from importlib import reload
from pathlib import Path

import lib.helpers as helpers

with open('data/export/posts.json') as f:
    posts = json.load(f)

# Keep the smaller limit in a file, so a retry in a new process keeps it too.
limit_file = Path('data/batches/.max-batch-tokens')
limit = int(limit_file.read_text()) if limit_file.exists() else helpers.MAX_BATCH_TOKENS
limit = max(limit // 2, 1)
limit_file.write_text(str(limit))
os.environ['TAXONOMIST_MAX_BATCH_TOKENS'] = str(limit)
helpers = reload(helpers)
paths, batch_size = helpers.write_batches(posts, 'data/batches/')
```
Repeat until the Read succeeds or `batch_size` is 1. If a one-post batch still fails, that post is too long to Read on its own: stop, tell the user which post it is, and go back to the previous batch size for the others.

### Resuming After Interruption

If the user is re-running analysis after a previous session was interrupted, pass `resume=True` to reuse existing batches when the post set hasn't changed:

```python
paths, batch_size = write_batches(posts, 'data/batches/', resume=True)
```

This compares a fingerprint of the current post IDs against the stored manifest. If the posts are the same, existing batch files are reused without rewriting. If posts have changed, batches are regenerated automatically.

To find which batches still need analysis, use `find_incomplete_batches`:

```python
incomplete = find_incomplete_batches('data/batches/', 'data/results/')
print(f'{len(incomplete)} of {len(paths)} batches need analysis')
```

Only launch analyze agents for the incomplete batches. Report to the user how many batches are being skipped.

## Backup

Before any analysis, create a backup:
- `data/backups/pre-analysis-{timestamp}.json` — Complete taxonomy snapshot with categories, post→category mappings, and `default_category_slug`

**The backup is a hard gate, not a nice-to-have.** Immediately after writing it, validate it with `lib.helpers.validate_backup()`:

```python
import json, sys
sys.path.insert(0, 'lib')
from helpers import validate_backup

with open('data/backups/pre-analysis-{timestamp}.json') as f:
    backup = json.load(f)
check = validate_backup(backup)
if not check['valid']:
    for error in check['errors']:
        print(error)
```

If `valid` is `False`, **STOP** — do not proceed to analysis. A backup that fails structural validation (missing categories, missing post mappings, a missing `default_category_slug`) is exactly the backup you'd need for a revert, and you won't find that out until it's too late to just re-run export and try again. Fix whatever produced the malformed backup and regenerate it before continuing.
