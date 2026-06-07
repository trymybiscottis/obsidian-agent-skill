# Obsidian Agent Skill

A portable Agent Skill for using an Obsidian vault as an LLM Wiki from Codex, Claude Code, and other skill-aware agentic tools.

The skill exposes `/obsidian` as a read/write knowledge-base workflow. It can query relevant notes before a task, ingest sources, write back durable findings, and maintain a compiled wiki layer without hard-coding a specific vault name.

## What It Does

- Uses the user's default/current Obsidian vault through an MCP backend.
- Treats the vault as a Karpathy-style LLM Wiki: immutable `raw/` sources, LLM-maintained `wiki/` pages, and project-linked syntheses.
- Supports `/obsidian query`, `/obsidian write`, `/obsidian ingest`, `/obsidian writeback`, and `/obsidian lint`.
- Allows safe automatic writeback for low-risk wiki/project-linked notes.
- Requires approval before risky edits such as canonical plans, personal notes, source-of-truth pages, deletes, moves, or broad restructures.
- Never falls back to direct vault filesystem access unless an MCP backend is unavailable and the user explicitly approves.

## Repository Layout

```text
obsidian/
  SKILL.md
  agents/openai.yaml
  references/
    claude-code.md
    llm-wiki-protocol.md
    mcp-backends.md
    writeback-policy.md
```

`obsidian/` is the installable skill folder. Repository-level files such as this README are not required inside an installed skill.

## Install

### Codex

Copy the skill folder to:

```text
~/.codex/skills/obsidian
```

### Claude Code

Copy the skill folder to:

```text
~/.claude/skills/obsidian
```

Claude Code discovers `/obsidian` from the folder name and `SKILL.md` frontmatter. If the skills directory did not exist when Claude Code started, restart Claude Code after installing.

## MCP Requirement

Configure an MCP backend named `obsidian` when possible. Supported patterns include:

- Obsidian Claude Code MCP plugin over HTTP/SSE.
- MCPVault pointed at the user's default/current vault.
- Filesystem MCP limited to the vault root as a cautious fallback.

See `obsidian/references/mcp-backends.md` for setup patterns and tool mappings.

## Security Posture

This skill is instruction-only: it contains no executable scripts, credentials, tokens, local vault paths, or production environment configuration.

The skill instructs agents to:

- use MCP-backed vault operations;
- keep writes project-limited by default;
- ask before risky or privacy-sensitive edits;
- preserve `raw/` source material;
- verify every write by reading/searching through MCP;
- stop and report setup guidance if no MCP backend is available.

## License

MIT. See `LICENSE`.
