# opencode-session-search

Global `/find` command for [opencode](https://opencode.ai/) that searches your local opencode session database.

It returns matching sessions as a markdown table with title, latest user prompt time, a text snippet, and a ready-to-run resume command.

## Usage

```text
/find mysql
/find java
/find databricks
```

## Install

Paste this into opencode:

```text
Install opencode-session-search.

Fetch this file from GitHub:

https://raw.githubusercontent.com/aundal/opencode-session-search/main/commands/find.md

Place it exactly here:

~/.config/opencode/commands/find.md

Create missing directories.

After writing the file, tell me to restart opencode.
```

## Manual Install

```powershell
New-Item -ItemType Directory -Path "$HOME/.config/opencode/commands" -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/aundal/opencode-session-search/main/commands/find.md" -OutFile "$HOME/.config/opencode/commands/find.md"
```

Restart opencode, then run `/find mysql`.

## What It Does

- Searches top-level opencode sessions.
- Excludes the active session.
- Searches titles, text parts, and tool output.
- Shows a short snippet around the match.
- Highlights the matched term.
- Returns `opencode -s <session-id>` resume commands.

## Notes

This is an opencode custom command, not an opencode plugin. opencode loads custom commands from `~/.config/opencode/commands/`.

## License

MIT
