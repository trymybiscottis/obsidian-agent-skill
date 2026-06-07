# Claude Code Usage

Use this reference when deciding whether Claude Code needs any files beyond this skill package, or when explaining `/obsidian` and automatic invocation.

## Required Files

Claude Code requires only:

```text
~/.claude/skills/obsidian/SKILL.md
```

The skill directory name creates the `/obsidian` command. The frontmatter `description` tells Claude when to invoke the skill automatically. Supporting files such as `references/*.md` are optional and should be linked from `SKILL.md` so Claude knows when to read them.

## Optional Files

- `references/*.md` - useful for protocol details that should not bloat `SKILL.md`.
- `.claude-plugin/plugin.json` - only needed if distributing as a Claude Code plugin that bundles MCP servers, hooks, agents, or output styles.
- `.claude/commands/obsidian.md` - legacy slash-command format. Do not create it by default because a skill with the same name already provides `/obsidian`, and Claude Code gives the skill precedence.

## Not Required by Claude Code

- `agents/openai.yaml` is OpenAI/Codex UI metadata. It is harmless in the folder, but Claude Code does not need it to discover or invoke the skill.
- A root `CLAUDE.md` is not required for this skill. Vault-local `CLAUDE.md` or `AGENTS.md` files can still define project/vault conventions that the skill should respect after reading them.

## Automatic Invocation

Claude Code loads skill descriptions into context and the model chooses when to invoke a skill. Strengthen automatic invocation through:

1. A broad but precise `description` in `SKILL.md`.
2. Clear instructions in `SKILL.md` telling the agent when to use the vault proactively.
3. Explicit user wording such as "use Obsidian", "use my vault", "use my knowledge base", or `/obsidian`.

Automatic invocation is probabilistic model behaviour, not a deterministic hook. For deterministic enforcement, use a Claude Code hook or a plugin policy, but do not add that by default because it can over-trigger and slow ordinary tasks.

## Live Reload

Claude Code watches existing skill directories for `SKILL.md` changes. If `~/.claude/skills/` did not exist when the current Claude Code session started, restart Claude Code so the new directory is watched.
