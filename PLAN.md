# PLAN

## Important Notes

- Repository: `aundal/opencode-session-search`
- Install target: `~/.config/opencode/commands/find.md`
- This is an opencode custom command, not a plugin.
- opencode loads custom commands from `~/.config/opencode/commands/`.
- The command uses `opencode db` to query the local session database.

## Future Tasks

- Convert to an npm opencode plugin only if opencode adds a supported way for plugins to provide slash commands.
- Revisit self-session exclusion if opencode adds a documented current-session placeholder for custom commands.
