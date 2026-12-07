# avassa-claude-skills (moved)

> **This repository has moved to [avassa-systems/agent-skills](https://github.com/avassa-systems/agent-skills).** It is no longer updated. Please install from the new location.

## Switching to the new location

If you installed the plugin from this repository, remove it and add the new marketplace.

From inside Claude Code:

```
/plugin uninstall avassa@avassa-skills
/plugin marketplace remove avassa-skills
/plugin marketplace add avassa-systems/agent-skills
/plugin install avassa@avassa-skills
```

Or from the shell:

```sh
claude plugin uninstall avassa@avassa-skills
claude plugin marketplace remove avassa-skills
claude plugin marketplace add avassa-systems/agent-skills
claude plugin install avassa@avassa-skills
```

Restart Claude Code afterwards.

If you installed the skill manually (copied into `~/.claude/skills/`), replace it with the copy from the new repository:

```sh
git clone git@github.com:avassa-systems/agent-skills.git
rm -rf ~/.claude/skills/avassa-app-spec
cp -r agent-skills/skills/avassa-app-spec ~/.claude/skills/
```

The plugin name (`avassa`), the marketplace name (`avassa-skills`) and the skill (`avassa-app-spec`) are unchanged. Installation, update and usage instructions are in the [new repository's README](https://github.com/avassa-systems/agent-skills#readme).

## License

See [LICENSE](LICENSE).
