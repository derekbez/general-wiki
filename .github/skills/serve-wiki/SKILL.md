---
name: serve-wiki
description: Start the SimpleWiki web interface for the general-wiki wiki, including editing tags, summary, author and status. Use when the user asks to browse the wiki in a browser, start the server, or change page metadata that the CLI cannot set.
---

# Serve the wiki

The tool lives in `D:\dev\simplewiki`; run it from there with
`--home D:\dev\general-wiki`:

```powershell
cd D:\dev\simplewiki
uv run wiki --home D:\dev\general-wiki serve
```

This starts `http://127.0.0.1:5000` and opens a browser. Press
Ctrl+C in the terminal to stop it. Run it as a detached/background
process only if the user wants the server left running; verify it
responds (for example with `curl http://127.0.0.1:5000/`) before
reporting success.

## Options

- `--port N` — use another port, for example `--port 5001`. If the
  port is in use, the tool says which port to try next.
- `--no-browser` — start without opening a browser.
- `--lan` — let other devices on the local network use the wiki.
  **Only use on a trusted home network.** The interface has no
  accounts or passwords, so anyone on the network can read and
  change pages. Never forward the port to the internet. Do not use
  `--lan` unless the user explicitly asks for network access.

## What the web interface adds

The browser can read, add, search, edit, rename and delete pages,
and it can also edit a page's `tags`, `summary`, `author` and
`status` — the CLI cannot. Use it for metadata changes.

## Notes

- A running `wiki serve` keeps serving the folder it started with.
  If the home folder changes, stop the server and start it again.
  The browser interface does not change the wiki folder; use
  `wiki home --set` from the command line instead.
- If the server fails to start, report the exact error (port in
  use, permission denied) and the suggested next port. Do not
  silently retry on a different port without telling the user.
