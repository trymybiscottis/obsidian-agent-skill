# LLM Wiki Protocol

Use this reference when deciding where knowledge belongs in the user's default/current Obsidian vault or how to maintain the wiki after reading/writing. Keep the protocol generic: the active/default vault is determined by the configured MCP backend, not by a hard-coded vault name.

## Core Model

The vault follows the Karpathy LLM Wiki pattern:

1. `raw/` - immutable source material. The agent reads but does not edit this layer.
2. `wiki/` - LLM-maintained compiled knowledge. The agent may create and update these notes.
3. Schema/protocol - behavioural rules encoded in the skill and any vault-local `CLAUDE.md` / `AGENTS.md`.

The key distinction from ordinary RAG is ingest-time compilation. Sources are not merely retrieved at query time; they are summarized, cross-linked, reconciled, and filed so later queries start from compiled knowledge.

## Folder Conventions

Use existing vault conventions when they differ from this reference. Do not impose a new structure across legacy pages.

| Folder | Purpose | Write policy |
|---|---|---|
| `raw/` | Original articles, PDFs, clippings, transcripts, imports, media | Read-only unless user explicitly asks to add a raw source |
| `wiki/sources/` | One source summary per paper/article/tool/page | Safe to create/update |
| `wiki/concepts/` | Reusable concepts and technical/clinical ideas | Safe to update when directly relevant |
| `wiki/entities/` | People, tools, organisations, projects, standards | Safe to update when directly relevant |
| `wiki/syntheses/` | Cross-source synthesis and state-of-the-art notes | Safe to update when evidence warrants |
| `wiki/outputs/` | Filed answers from agent sessions | Safe to create |
| `wiki/sops/` | Documented processes and workflows | Ask before material edits unless user requested SOP work |
| `wiki/index.md` | Master catalogue / navigation | Safe to update narrowly |
| `wiki/log.md` | Append-only change log | Safe to append |
| `Projects/` | Project hubs and working project notes | Safe for backlinks/status snippets; ask before changing canonical plans |

## Page Type Guidance

- **Source note:** one source, neutral summary, metadata, key claims, relevance, citation, backlinks.
- **Concept note:** one durable idea, clinical/technical caveats, related source links, open questions.
- **Entity note:** person/tool/org/project summary, relevance, relationships, source links.
- **Synthesis note:** cross-source judgement, evidence table, gaps, recommendations, citations.
- **Output note:** useful answer from a session that should be findable later.
- **Project hub update:** short project-relevant link or finding that helps future agents orient.

## Frontmatter

Use the page's existing frontmatter style when editing. For new `wiki/` notes, prefer:

```yaml
---
type: source | concept | entity | synthesis | output | sop
title: "Human-readable title"
aliases: []
tags: []
status: active | draft | reference | archived
confidence: high | medium | low | uncertain
last-updated: YYYY-MM-DD
---
```

For source notes, add available bibliographic fields such as `authors`, `year`, `doi`, `url`, `zotero_key`, `local_pdf`, or `source`.

## Ingest Workflow

1. Identify the source and check whether a `wiki/sources/` note already exists.
2. Create/update the source note with summary, provenance, confidence, and backlinks.
3. Update directly relevant concepts/entities/syntheses.
4. Update the project hub if the source materially affects an active project.
5. Update `wiki/index.md` if it exists and the new note should be discoverable there.
6. Append `wiki/log.md` with date, operation, source/note title, and affected pages.
7. Verify created/changed pages through MCP.

## Query Workflow

1. Identify the likely project/topic.
2. Read current Obsidian file if available.
3. Search `Projects/`, `wiki/index.md`, and the relevant wiki subfolders.
4. Read the hub/synthesis first, then supporting concept/source notes.
5. Answer with clear provenance and note links.
6. Offer or perform writeback only if the answer creates durable knowledge.

## Lint Workflow

Lint checks are normally read-only:

- broken wikilinks;
- orphaned or unindexed wiki pages;
- duplicate concepts/entities;
- stale `last-updated` on active project/synthesis notes;
- missing source provenance for clinical, academic, regulatory, or technical claims;
- contradictions not represented as open questions or caveats;
- project hubs missing links to relevant source/synthesis notes.

When fixing lint, prefer narrow additive edits. Ask before schema-wide changes.
