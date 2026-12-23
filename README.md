# general-wiki

This folder is a [SimpleWiki](https://github.com/derekbez/simplewiki)
wiki home: it stores the pages of one personal wiki as ordinary
Markdown files. It is **not** a code repository and has no build,
tests or dependencies of its own.

The wiki tool lives in `D:\dev\simplewiki`. Run it from there, always
pointing it at this folder:

```powershell
cd D:\dev\simplewiki
uv run wiki --home D:\dev\general-wiki list
```

`wiki` is not installed globally, so `uv run wiki` fails from this
folder. The saved home (`%USERPROFILE%\.simplewiki\home`) also points
here, but `--home` is passed explicitly so commands stay correct if
that changes.

## Layout

```text
general-wiki/
├── config.yaml          Settings. Currently empty; no feature reads it yet.
├── pages/               All pages, as Markdown files.
│   ├── frontier-and-openweight-models-202612.md
│   └── teaching-and-delegating-differences-and-similarities.md
├── trash/               Deleted pages (created on first delete).
├── AGENTS.md            Operating rules for AI agents managing this wiki.
├── README.md            This file.
└── .github/             Copilot instructions and skills for agents.
```

Only files under `pages/` are pages. Everything else in this folder
is documentation or tooling for agents and is ignored by the wiki.

## Everyday use

```powershell
cd D:\dev\simplewiki
uv run wiki --home D:\dev\general-wiki add "New page" --content "First notes."
uv run wiki --home D:\dev\general-wiki list
uv run wiki --home D:\dev\general-wiki search "keyword"
uv run wiki --home D:\dev\general-wiki view <page-id>
uv run wiki --home D:\dev\general-wiki edit <page-id>
uv run wiki --home D:\dev\general-wiki rename <page-id> "New title"
uv run wiki --home D:\dev\general-wiki delete <page-id> --yes
uv run wiki --home D:\dev\general-wiki serve
```

`wiki serve` opens `http://127.0.0.1:5000` in a browser. It is local
only unless `--lan` is given, and it has no passwords — never forward
the port to the internet.

## For agents

Start with [AGENTS.md](./AGENTS.md). It records how to run the tool,
the page and frontmatter rules, what is not implemented yet, and the
working rules. Task procedures live in the skills under
[`.github/skills/`](./.github/skills):

- [manage-wiki-pages](./.github/skills/manage-wiki-pages/SKILL.md) —
  add, view, list, search, rename and delete pages.
- [write-wiki-page](./.github/skills/write-wiki-page/SKILL.md) —
  draft and edit page content and frontmatter.
- [serve-wiki](./.github/skills/serve-wiki/SKILL.md) — run the web
  interface safely.

The authoritative product rules are in the tool repository:
`D:\dev\simplewiki\.knowledge\specification.md`. If this folder's
instructions and that specification disagree, the specification wins
and this folder's instructions should be updated.
"# general-wiki" 
