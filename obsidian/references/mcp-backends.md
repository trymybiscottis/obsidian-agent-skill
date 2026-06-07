# MCP Backends

Use this reference when discovering or troubleshooting Obsidian access.

## Discovery Order

1. Search available tools for `obsidian`, `vault`, `note`, `markdown`, `MCPVault`, or `filesystem`.
2. Prefer a server/tool namespace named `obsidian`.
3. If the Obsidian Claude Code MCP plugin is running, prefer its native tools.
4. If MCPVault is configured, use its read/search/write/patch tools.
5. If only filesystem MCP is configured for the vault, use it cautiously and only within the approved vault root.
6. If no MCP backend is available, stop and explain setup. Do not use direct local filesystem access without explicit user approval.

## Obsidian Claude Code MCP Plugin

Typical local endpoint:

```text
http://localhost:22360/sse
```

Common tools exposed by the plugin:

| Tool | Use |
|---|---|
| `get_current_file` | Find the active Obsidian note for context |
| `get_workspace_files` | List/search vault files, optionally by pattern |
| `view` | Read a note or directory |
| `create` | Create a new note |
| `insert` | Insert text at a line |
| `str_replace` | Replace exact text in a note |
| `obsidian_api` | Last resort for native API access; use with caution |

Best practice:

- Use `get_current_file` first when available.
- Use `get_workspace_files` for search/orientation.
- Use `view` before every edit.
- Prefer `str_replace` for targeted edits and `insert` for append/additive edits.
- Verify with `view` after every edit.
- Avoid `obsidian_api` unless ordinary tools cannot do the job.

Claude Code setup pattern:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:22360/sse"]
    }
  }
}
```

## MCPVault

MCPVault is useful when Obsidian is not running or when the agent needs fast vault search with lower token overhead.

Expected capabilities vary by version, but commonly include:

- file search / BM25 search;
- read note;
- write/create note;
- patch/update note;
- tag/frontmatter-aware operations;
- batch read.

Use the same policy:

- search first;
- read before writing;
- patch narrowly;
- verify after writing;
- avoid `.obsidian/` internals.

Claude Code setup pattern:

```bash
claude mcp add obsidian --scope user npx @bitbonsai/mcpvault "/path/to/vault"
```

## Filesystem MCP

Filesystem MCP is acceptable only when configured specifically for the vault root and no richer Obsidian backend is available.

Use it as a plain markdown backend:

- list/search files;
- read markdown;
- create/edit markdown.

Do not:

- edit `.obsidian/`;
- bypass the writeback policy;
- perform bulk moves/renames unless user explicitly asks and understands link risks.

Setup pattern:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem", "/path/to/vault"]
    }
  }
}
```

## Backend Unavailable Message

If no backend is available, say:

```text
I cannot access the Obsidian vault because no Obsidian MCP backend is currently available in this session. Configure one of:

1. Obsidian Claude Code MCP plugin via http://localhost:22360/sse
2. MCPVault pointed at the user's default/current Obsidian vault
3. Filesystem MCP limited to the vault root

I will not read or write the vault through raw filesystem access unless you explicitly approve that fallback.
```
