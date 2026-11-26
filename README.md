# obsidian-open

One static page that turns a tappable https link into an `obsidian://open` link, because Telegram and other chat apps only make http(s) links tappable.

`https://mclbautista.github.io/obsidian-open/#vault=T6&file=Cockpit%2F2026-11-27`

- Only `vault` and `file` are read, and the target is always `obsidian://open`. It cannot redirect anywhere else.
- The note path stays in the `#` fragment, so it never reaches GitHub's servers.
- Used by the Hermes cockpit plugin (`agent-skills/hermes-plugins/cockpit`).
