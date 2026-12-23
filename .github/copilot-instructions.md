# Copilot instructions for general-wiki

This folder is a SimpleWiki **wiki home**, not a code repository. The
wiki tool lives in `D:\dev\simplewiki`. You are a user of that tool:
manage the pages in this folder with it. Do not edit the tool's code
here.

[AGENTS.md](../AGENTS.md) is the source of truth for operating rules.
Read it before managing pages. Task procedures are in the skills under
[`.github/skills/`](./skills).

## Non-negotiables

- Run the tool from the tool repository, with an explicit home:

  ```powershell
  cd D:\dev\simplewiki
  uv run wiki --home D:\dev\general-wiki <command> ...
  ```

  `wiki` is not installed globally and `uv run wiki` fails from this
  folder. Every PowerShell call starts fresh, so `cd` and the command
  must be in the same call.

- Use the tool, then verify with the tool (`wiki list`, `wiki view`).
  Prefer the tool over hand-editing page files; if you hand-edit, run
  `wiki list` and `wiki view` afterwards.
- Never delete a page without clear confirmation. `wiki delete`
  moves the page to `trash/`; it never destroys it.
- `wiki add` and `wiki edit` cannot set `tags`, `summary`, `author`
  or `status` — the web interface (`wiki serve`) can. Do not invent
  metadata; leave fields empty unless the user supplies them.
- Do not assume wiki links `[[...]]`, attachments, section creation
  or AI features exist. They are draft plans (Phases 4–7) in
  `D:\dev\simplewiki\.knowledge`. The renderer handles ordinary
  Markdown plus tables only.
- Never run `wiki serve --lan` or forward the port to the internet.
  The web interface has no accounts or passwords.
- Write page prose in clear British English. Do not rewrite a user's
  wording unnecessarily.
- Keep `config.yaml` empty unless a feature needs settings.

## Commands

```text
wiki add <title> [--content TEXT]
wiki view <page-id>
wiki list
wiki search <query>
wiki edit <page-id>          # body only, via $EDITOR/$VISUAL
wiki rename <page-id> <new title>
wiki delete <page-id> [--yes]
wiki home [--set <folder>]
wiki serve [--lan] [--port N] [--no-browser]
```

Page IDs are slugs, or `section/slug`. The filename decides the slug
and the folder decides the section. Frontmatter order is `title`,
`slug`, `author`, `created`, `updated`, `tags`, `summary`, `status`;
timestamps are UTC `YYYY-MM-DDTHH:MM:SSZ`; `status` is `draft` or
`published`. See [AGENTS.md](../AGENTS.md) for the full rules.
