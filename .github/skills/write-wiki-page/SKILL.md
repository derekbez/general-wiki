---
name: write-wiki-page
description: Draft or edit the content of a page in the general-wiki wiki — body text, structure and frontmatter metadata. Use when the user asks to write, rewrite, expand or fix a wiki page's content, or to set its tags, summary, author or status.
---

# Write a wiki page

Pages are Markdown files under `pages/` with YAML frontmatter. The
tool lives in `D:\dev\simplewiki`; run it from there with
`--home D:\dev\general-wiki`. Read [AGENTS.md](../../../AGENTS.md)
and the [wiki-pages instruction file](../../../.github/instructions/wiki-pages.instructions.md)
first.

## What the CLI can and cannot set

- `wiki add <title> --content TEXT` sets the title and body only.
- `wiki edit <page-id>` edits the **body only**, in the editor from
  `VISUAL` or `EDITOR`. Neither is set on this machine, so it falls
  back to Notepad. For a session, set `$env:EDITOR = "code --wait"`
  first. Saving checks the `updated` value; if the page changed
  while editing, the save is refused and a rescue copy is saved.
  Saving repairs a page with frontmatter problems. An edit that
  changes nothing does not rewrite the file.
- `tags`, `summary`, `author` and `status` can only be set in the
  web interface (`wiki serve`). The CLI has no options for them.
  If the user asks for metadata the CLI cannot set, say so and
  either use the web interface (see the
  [serve-wiki skill](../serve-wiki/SKILL.md)) or, only if the user
  explicitly asks, hand-edit the frontmatter and verify with
  `wiki view` and `wiki list`.

## Frontmatter rules

Keep this order: `title`, `slug`, `author`, `created`, `updated`,
`tags`, `summary`, `status`. Timestamps are UTC text,
`YYYY-MM-DDTHH:MM:SSZ`; `created` never changes. `status` is `draft`
or `published`. Preserve unknown frontmatter fields. Files are
UTF-8, LF endings, ending with a newline. The filename decides the
slug — do not change the `slug` field without renaming the file
through `wiki rename`.

Do not invent metadata. Leave `author`, `summary` and `tags` empty
unless the user supplies them, and do not set `status` to
`published` unless asked.

## Writing the body

- Write ordinary Markdown. Tables are supported. Wiki links
  (`[[Title]]`), attachments and backlinks are not implemented yet
  (draft Phase 4 plans) — do not write them expecting them to link.
- Write clear British English. Do not rewrite the user's wording
  unnecessarily; preserve their structure and meaning unless asked
  to restructure.
- Do not add a heading that duplicates the title. Existing pages
  start with a heading; leave existing pages as they are unless
  asked to change them.
- Keep headings, tables and lists consistent with the rest of the
  page. When expanding a page, match its existing style.

## Procedure

1. `wiki list` and `wiki view <page-id>` to see the current page
   and any warnings before changing it.
2. For a new page, use `wiki add` with the full body in
   `--content` when it fits comfortably; otherwise add a short
   placeholder and edit the body. For an existing page, prefer
   `wiki edit` (body only). Hand-edit the file only when the user
   asks or the tool cannot do what is needed.
3. Verify with `wiki view <page-id>` and `wiki list`. Report any
   warnings the tool shows, and state what changed.
