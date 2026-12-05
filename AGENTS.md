# obsidian-open

## Purpose & Boundaries
- **Purpose**: Public static GitHub Pages redirect (`index.html`) turning `https://mclbautista.github.io/obsidian-open/#vault=...&file=...` links into tappable `obsidian://open` URLs for chat apps.
- **Boundaries**: Static client-side HTML only; consumed by the Hermes cockpit plugin in `agent-skills`. Never add server components, external tracking, or alternate redirect schemes.

## Repo Map
- `index.html` — Fragment parser and `obsidian://open` redirect page
- `README.md` — Usage format and privacy guarantees

## Commands
- **Build / Test**: No build step or automated test suite; verify edits by opening `index.html#vault=Test&file=Note` in a browser and inspecting the generated `obsidian://open` target.

## Guardrails & Gotchas
- **Strict redirect target**: Read only `vault` and `file` from `location.hash`; target must remain `obsidian://open` so it cannot become an open redirect.
- **Fragment-only paths**: Keep vault/note parameters after `#` so note paths never reach GitHub's servers.

## Agent Skills & Deeper Docs
- `README.md` — Read for URL format and caller integration details.
