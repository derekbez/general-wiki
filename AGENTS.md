# Agent instructions: general-wiki

This folder is a **wiki home**, not a code repository. It holds the
content of one SimpleWiki wiki. The wiki tool itself lives in a separate
repository, `D:\dev\simplewiki`. You are a **user** of that tool: use it
to manage the pages in this folder. Do not edit the tool's code here,
and do not treat this folder as a Python project.

This file is the source of truth for agents working in this folder.
[`.github/copilot-instructions.md`](./.github/copilot-instructions.md)
summarises the same rules for VS Code Copilot, and the skills in
[`.github/skills/`](./.github/skills) give step-by-step procedures.

## How to run the tool

`wiki` is not installed globally. It only runs from the tool repository:

```powershell
cd D:\dev\simplewiki
uv run wiki --home D:\dev\general-wiki <command> ...
```

Always pass `--home D:\dev\general-wiki` explicitly. The saved home
(`%USERPROFILE%\.simplewiki\home`) currently points here too, but an
explicit `--home` keeps every command correct even if the saved home
changes. Precedence is: `--home`, then `SIMPLEWIKI_HOME`, then the
saved home, then `~/SimpleWiki`. `SIMPLEWIKI_HOME` is not set on this
machine.

Every PowerShell call starts in a fresh process, so `cd` does not
persist. Put the `cd` and the `uv run wiki ...` command in the same call.

## Commands

| Command | What it does |
| --- | --- |
| `wiki add <title> [--content TEXT]` | Create a page. No other options exist. |
| `wiki view <page-id>` | Print the complete file source, frontmatter included. Warnings go to stderr. |
| `wiki list` | List pages sorted by title (case-insensitive), then page ID, with warnings and unopenable files. |
| `wiki search <query>` | Plain-text, case-insensitive search of titles and bodies only. No ranking or snippets. |
| `wiki edit <page-id>` | Edit the **body only** in `$EDITOR`/`$VISUAL`. |
| `wiki rename <page-id> <new title>` | Change title, slug and filename. Keeps the section. |
| `wiki delete <page-id> [--yes]` | Move the page to `trash/`. Never destroys it. |
| `wiki home [--set <folder>]` | Show or save the wiki folder for future runs. |
| `wiki serve [--lan] [--port N] [--no-browser]` | Start the web interface on `127.0.0.1:5000` by default. |

## Pages and files

- Pages are Markdown files under `pages/`, at most one folder deep:
  `pages/<slug>.md` or `pages/<section>/<slug>.md`. Only `.md` files
  count; names starting with `.` or `_` are ignored. Files deeper than
  one folder, with non-slug names, or not valid UTF-8 are reported as
  unopenable by `wiki list` — fix them by renaming or moving, not by
  guessing.
- The **filename decides the slug** and the **folder decides the
  section**. The frontmatter `slug` is only a copy. A page ID is the
  slug, or `section/slug`, using `/`. When typing a page ID, the tool
  trims spaces, lower-cases it and turns `\` into `/`.
- A slug is lower-case letters, digits and single hyphens between
  groups. The tool folds accented letters to ASCII (`Café` → `cafe`)
  and rejects titles with no ASCII letters or digits. Two titles that
  produce the same slug in the same section are duplicates: the second
  `add` is refused. The tool never overwrites a page or invents a
  number to make a slug unique.
- Frontmatter is always written in this order: `title`, `slug`,
  `author`, `created`, `updated`, `tags`, `summary`, `status`.
  Timestamps are UTC text, `YYYY-MM-DDTHH:MM:SSZ`. `status` is `draft`
  or `published`. New pages start as `draft` with empty `author` and
  `summary` and `tags: []`. Files are UTF-8, LF line endings, ending
  with a newline. Unknown frontmatter fields are preserved on save.
- `wiki add` and `wiki edit` cannot set `tags`, `summary`, `author` or
  `status`. Those are set in the web interface (`wiki serve`) only.
  Do not hand-edit frontmatter to set them unless the user asks; if you
  do, keep the field order and timestamp format above, then verify
  with `wiki view` and `wiki list`.
- `wiki edit` opens the body in the editor from `VISUAL` or `EDITOR`.
  Neither is set on this machine, so it falls back to Notepad on
  Windows. Prefer setting `$env:EDITOR = "code --wait"` for the
  session. Saving checks the `updated` value: if the page changed
  while editing, the save is refused and a rescue copy is saved.
  Saving a page with problems repairs its frontmatter. An edit that
  changes nothing does not rewrite the file.
- `wiki delete` moves the file to `trash/<slug>--<UTC timestamp>.md`
  (inside a matching section subfolder for sectioned pages). To
  restore a page, move the file back into `pages/` (or its section
  folder), remove the `--<timestamp>` suffix from the filename, then
  run `wiki list` to check it. The tool never empties `trash/`.

## What is not implemented yet

Do not assume these exist. They are draft plans in
`D:\dev\simplewiki\.knowledge` (Phases 4–7):

- Wiki links `[[Title]]`, backlinks, dead-link reports, attachments.
  The web renderer handles ordinary Markdown plus tables only. Write
  ordinary Markdown; do not write `[[...]]` expecting it to link.
- Creating sections (`wiki section add`, `wiki add --section`,
  `wiki move`). Section folders can be created by hand, and pages
  inside them are listed, viewed, edited and searched, but the tool
  cannot create or move pages into them yet.
- AI assistance, tags view, sections view, graph view.

## Working rules

1. **Use the tool, verify with the tool.** After adding, renaming,
   editing or deleting, confirm with `wiki list` (and `wiki view`
   when the content matters). Do not claim a change worked from the
   command's echo alone if the user asked for content.
2. **Prefer the tool over hand-editing files.** Hand-editing a page
   file is allowed when the user asks, but then run `wiki list` and
   `wiki view` afterwards: the tool tolerates hand edits and reports
   problems as warnings (`no-frontmatter`, `unreadable-frontmatter`,
   `missing-fields`, `slug-mismatch`) instead of crashing. Fix
   warnings by editing and saving through the tool where possible.
3. **Never delete without confirmation.** Use `wiki delete --yes`
   only when the user has clearly asked for that page to be deleted.
   Otherwise let the tool prompt, or ask first.
4. **Do not invent metadata.** Leave `author`, `summary` and `tags`
   empty unless the user supplies them. Do not change `status` to
   `published` unless the user asks.
5. **Do not touch the tool repository** (`D:\dev\simplewiki`) to fix
   a wiki-content problem. Report the tool problem instead.
6. **Keep `config.yaml` empty** unless a feature needs settings. It
   is currently empty; no feature reads settings yet.
7. Write page prose in clear British English, matching the existing
   pages. Do not rewrite a user's wording unnecessarily.
8. Never run `wiki serve --lan` or forward the port to the internet.
   The web interface has no accounts or passwords. See the
   [serve-wiki skill](./.github/skills/serve-wiki/SKILL.md).

## Current content

Checked 2026-12-23 with `wiki --home D:\dev\general-wiki list`:

| Page ID | Title | Status |
| --- | --- | --- |
| `frontier-and-openweight-models-202612` | Frontier and openweight models 202612 | draft |
| `teaching-and-delegating-differences-and-similarities` | Teaching and delegating differences and similarities | draft |

Both pages have empty `author`, `summary` and `tags`. Re-run
`wiki list` before relying on this table; it goes stale.
