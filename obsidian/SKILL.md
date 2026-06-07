---
name: obsidian
description: Use when the user invokes /obsidian, mentions Obsidian, their default/current vault, LLM Wiki, Karpathy wiki, knowledge-base context, durable notes, vault writeback, source ingestion, note synthesis, wiki linting, or asks to read from or write to an Obsidian knowledge base. Also use proactively when a task would materially benefit from the user's persistent project or knowledge-base context. Provides a router for query, ingest, write, writeback, and lint workflows using MCP-backed vault access only.
metadata:
  short-description: Use Obsidian as read/write LLM Wiki context
---

# Obsidian

Use this skill to treat the user's default/current Obsidian vault as a Karpathy-style LLM Wiki: a persistent, interlinked markdown knowledge base that the agent reads before work and improves after work when durable knowledge is created. Do not hard-code a vault name; let the configured MCP backend determine the active/default vault.

## Hard Rules

- Use MCP-backed vault tools for all Obsidian operations. Do not read or write the vault through raw filesystem access unless the MCP backend is unavailable and the user explicitly approves a fallback.
- Prefer a configured MCP server named `obsidian`. If tool discovery is available, search for Obsidian/vault/note tools before attempting any other route.
- Never pretend to have read the vault. If MCP is unavailable, say so and give setup guidance from `references/mcp-backends.md`.
- Preserve `raw/` as immutable source material. Read it when needed; do not modify it.
- Keep writes project-limited by default: current project, directly linked wiki notes, and global `wiki/index.md` / `wiki/log.md`.
- Use "auto safe writes": write low-risk wiki/project-linked updates when warranted; ask before editing canonical plans, clinical/source-of-truth notes, personal notes, broad restructures, deletes, or moves.
- Verify every write by reading/searching the updated note through MCP.

## Automatic Invocation

Invoke this skill even without `/obsidian` when the user's request would materially benefit from persistent vault context, such as project history, prior research, personal notes, source provenance, durable decision logs, or previous agent writebacks. Do not invoke it for generic coding, factual, or web tasks where vault context is unlikely to change the answer.

Claude Code and compatible agents discover this skill from the folder name and frontmatter `description`; `/obsidian` works because the skill directory is named `obsidian`. Codex/OpenAI clients may additionally read `agents/openai.yaml`; Claude Code does not require that file.

## Router

If invoked as `/obsidian <task>`, infer the mode:

| User intent | Mode |
|---|---|
| asks what is known, wants context, says "use my vault" | `query` |
| asks to add/update/capture findings | `writeback` |
| supplies a paper, URL, clipping, transcript, or new source | `ingest` |
| asks to create or edit a specific note | `write` |
| asks for broken links, stale claims, or cleanup | `lint` |

Also support explicit subcommands:

- `/obsidian query <question>`
- `/obsidian write <target/change>`
- `/obsidian ingest <source>`
- `/obsidian writeback <finding>`
- `/obsidian lint <scope>`

## Core Workflow

1. **Connect.** Discover available Obsidian MCP tools. Start from the current Obsidian file if the backend exposes one.
2. **Orient.** Search likely entry points: `Projects/`, `wiki/index.md`, `wiki/concepts/`, `wiki/sources/`, `wiki/syntheses/`, and current-project hubs.
3. **Read selectively.** Read the project hub first, then follow links to source, concept, and synthesis notes. Keep context lean.
4. **Do the user's task.** Answer or work from vault context, citing vault notes and external sources when used.
5. **Decide writeback.** If the task produced durable knowledge, update the relevant wiki/project note and append `wiki/log.md`. If not, do not write.
6. **Verify.** Re-read updated notes through MCP and report what changed.

## Mode Details

### Query

- Start with the current Obsidian file when available.
- Search for project hubs and established syntheses before reading raw source notes.
- Prefer compiled wiki pages over raw sources for orientation, but use raw/source notes for citation-sensitive claims.
- Answer with links to the notes used. If the vault is incomplete, say what is missing.
- Do not write unless the user asks to save the answer or the answer creates a clearly durable synthesis.

### Ingest

- Treat new material as source input. If it is already in `raw/`, leave it there.
- Create or update a `wiki/sources/` note for the source, then update directly relevant `wiki/concepts/`, `wiki/entities/`, and `wiki/syntheses/` pages.
- Include provenance, confidence, and useful backlinks.
- Update `wiki/index.md` if present, and append `wiki/log.md`.
- For clinical, academic, regulatory, or technical claims, cite source material and note confidence.

### Write / Writeback

- Use the writeback policy in `references/writeback-policy.md`.
- Safe automatic writes include low-risk source notes, output notes, synthesis notes, project-hub backlinks, and concise log entries.
- Ask first for edits to canonical project plans, clinical source-of-truth notes, personal notes, vault-wide schema changes, deletes, moves, or broad rewrites.
- Keep edits narrow and additive unless the user explicitly requests revision.

### Lint

- Lint is read-only unless the user asks for fixes.
- Check for broken wikilinks, orphan pages, stale claims, missing provenance, duplicate/conflicting concepts, and project notes missing links to relevant wiki pages.
- Report findings by priority with suggested fixes. Do not silently repair risky items.

## References

Load these only when needed:

- `references/llm-wiki-protocol.md` - default vault folder rules, page types, and LLM Wiki operations.
- `references/writeback-policy.md` - automatic write boundaries, approval gates, and end-of-task writeback rules.
- `references/mcp-backends.md` - backend discovery and tool mapping for Obsidian MCP plugin, MCPVault, and filesystem MCP.
- `references/claude-code.md` - Claude Code skill/slash-command behaviour and optional legacy command notes.
