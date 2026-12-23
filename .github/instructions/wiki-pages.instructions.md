---
applyTo: "pages/**/*.md"
description: Rules for editing SimpleWiki page files in this wiki home.
---

# Wiki page files

These files are SimpleWiki pages. The filename decides the slug and
the folder decides the section; the frontmatter `slug` is only a copy.
Pages live at most one folder deep under `pages/`.

## Frontmatter

Keep the fields in this order, and keep unknown fields:

```yaml
---
title: Page title
slug: page-title
author: ''
created: '2026-12-23T10:00:00Z'
updated: '2026-12-23T10:00:00Z'
tags: []
summary: ''
status: draft
---
```

- Timestamps are UTC text, `YYYY-MM-DDTHH:MM:SSZ`. `created` never
  changes after creation. `updated` changes when the tool saves the
  page.
- `status` is `draft` or `published` only.
- `tags` is a list of strings. `author` and `summary` are strings.
- Files are UTF-8, LF line endings, and end with a newline.

## Body

- Write ordinary Markdown. Tables are supported. Wiki links
  (`[[Title]]`), attachments and backlinks are **not** implemented
  yet — do not write them expecting them to work.
- Do not add a heading that duplicates the title; the tool shows the
  title from frontmatter. (Existing pages do start with a heading;
  leave existing pages as they are unless asked to change them.)
- Write clear British English.

## Prefer the tool

Prefer `wiki add`, `wiki edit`, `wiki rename` and `wiki delete` (run
from `D:\dev\simplewiki` with `--home D:\dev\general-wiki`) over
hand-editing files. If you hand-edit a file, afterwards run
`wiki list` and `wiki view <page-id>` to check for warnings. The tool
reports problems (`no-frontmatter`, `unreadable-frontmatter`,
`missing-fields`, `slug-mismatch`) instead of crashing, and saving
through `wiki edit` repairs them.
