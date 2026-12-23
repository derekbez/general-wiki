---
name: manage-wiki-pages
description: Add, view, list, search, rename and delete pages in the general-wiki wiki using the SimpleWiki `wiki` CLI. Use when the user asks to create, find, rename, delete or inspect a wiki page, or to check the wiki's state.
---

# Manage wiki pages

The tool lives in `D:\dev\simplewiki`; this folder
(`D:\dev\general-wiki`) is the wiki home. `wiki` is not installed
globally. Every command runs from the tool repository with an
explicit `--home`:

```powershell
cd D:\dev\simplewiki
uv run wiki --home D:\dev\general-wiki <command> ...
```

Each PowerShell call starts fresh, so `cd` and the command must be in
the same call. Read [AGENTS.md](../../../AGENTS.md) for the full
rules; this skill is the procedure.

## Before acting

1. Run `wiki list` first when the request depends on what exists
   (duplicate titles, page IDs, warnings). `wiki list` is sorted by
   title, then page ID, and shows warnings and unopenable files.
2. Use page IDs, not titles, for `view`, `edit`, `rename` and
   `delete`. A page ID is a slug or `section/slug`. The tool
   normalises input (trims, lower-cases, `\` → `/`), so
   `Nature\Composting` finds `nature/composting`.

## Add a page

```powershell
uv run wiki --home D:\dev\general-wiki add "Page title" --content "Markdown body."
```

- `add` takes only a title and `--content`. There are no options for
  tags, summary, author, status or section. New pages are `draft`
  with empty `author`/`summary` and `tags: []`.
- The slug is generated from the title (ASCII-folded, lower-case,
  hyphens). If a page with the same slug already exists in the same
  section, `add` is refused — never overwrite or invent a numbered
  slug. Report the duplicate and ask how to proceed.
- If the body is long, write it carefully in one `--content` value
  (PowerShell quoting matters), or create the page with a short
  `--content` and then edit it. Verify with `wiki view <page-id>`.

## View and search

```powershell
uv run wiki --home D:\dev\general-wiki view <page-id>
uv run wiki --home D:\dev\general-wiki search <query>
```

- `view` prints the complete file, frontmatter included. Warnings
  go to stderr. Quote the query for `search`; it matches titles and
  bodies only, case-insensitively, with no ranking or snippets.
- An empty search query is an error. A missing page is an error —
  report it, do not create the page unless asked.

## Rename a page

```powershell
uv run wiki --home D:\dev\general-wiki rename <page-id> "New title"
```

This changes the title, slug and filename and keeps the section. It
refuses if the new slug collides with another page. Verify with
`wiki list` afterwards.

## Delete a page

```powershell
uv run wiki --home D:\dev\general-wiki delete <page-id> --yes
```

- Deleting moves the file to `trash/<slug>--<UTC timestamp>.md`
  (section subfolder for sectioned pages). It never destroys it.
- Use `--yes` only when the user has clearly asked for that page to
  be deleted. Otherwise run without `--yes` and let the tool prompt,
  or ask first.
- To restore a deleted page: move the file from `trash/` back into
  `pages/` (or its section folder), remove the `--<timestamp>`
  suffix, then run `wiki list` to check it.

## Handling warnings

`wiki list` and `wiki view` report problems instead of crashing:
`no-frontmatter`, `unreadable-frontmatter`, `missing-fields`,
`slug-mismatch` (openable, with fallback values), and unopenable
files (`invalid-name`, `too-deep`, `not-utf8`). Report them to the
user. Repair openable pages by editing and saving through
`wiki edit`; fix unopenable files by renaming/moving them to a valid
slug path. Never delete a problem file to silence a warning.

## Verify

After any change, run `wiki list` (and `wiki view <page-id>` when
content matters) and report what the tool actually shows, including
any warnings.
