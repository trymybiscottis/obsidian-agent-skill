# Writeback Policy

Use this reference before creating or changing vault notes.

## Default

The skill uses **auto safe writes** with project-limited scope.

That means the agent may automatically write low-risk knowledge improvements, but must ask before risky or source-of-truth changes.

## Safe Automatic Writes

Allowed without additional approval when directly relevant to the task:

- Create `wiki/outputs/` notes for durable answers.
- Create/update `wiki/sources/` notes from reviewed sources.
- Update `wiki/concepts/`, `wiki/entities/`, or `wiki/syntheses/` with small, sourced additions.
- Add backlinks from active project hubs to relevant wiki notes.
- Add concise project-relevant findings to an existing project hub or watchlist section.
- Append `wiki/log.md`.
- Update `wiki/index.md` narrowly for created/changed notes.
- Add `last-updated` to a note already being safely edited, following local style.

## Ask Before Writing

Ask for explicit approval before:

- Editing canonical project plans, protocols, grant submissions, SOPs, clinical governance documents, or regulatory/source-of-truth pages.
- Editing personal diary, reflective, private, or identity notes.
- Deleting, moving, renaming, or bulk-restructuring notes.
- Rewriting a page's argument, conclusion, or status.
- Changing frontmatter schema across many notes.
- Making writes outside the current project and directly linked wiki neighbourhood.
- Creating a strong clinical, regulatory, academic, financial, or legal claim without adequate source provenance.
- Using direct filesystem fallback instead of MCP.

## End-of-Task Writeback Decision

At the end of every `/obsidian` task, decide:

| Durable result? | Action |
|---|---|
| No durable new knowledge | Do not write. Say no writeback was needed. |
| Useful but transient answer | Ask whether to save or create `wiki/outputs/`. |
| Durable project finding | Update relevant project-linked wiki note and log. |
| New source reviewed | Create/update `wiki/sources/`, relevant concepts/syntheses, index, and log. |
| Existing knowledge corrected | Update affected note with provenance and log the correction. |

## Write Shape

- Prefer additive, concise edits over broad rewrites.
- Preserve the note's existing voice, frontmatter, headings, and citation style.
- Keep clinical/academic/regulatory claims cited.
- Mark uncertain claims with `confidence: medium`, `low`, or inline caveats.
- Use Obsidian wikilinks for internal references.
- Use web URLs or bibliographic references for external sources.

## Verification

After every write:

1. Re-read the changed note through MCP.
2. Confirm that wikilinks render as intended where practical.
3. Re-search for the created/updated note by title or slug.
4. Report changed paths and the writeback rationale to the user.

## Failure Behaviour

- If MCP write fails, do not attempt raw filesystem edits.
- Report the failed operation, target path, and next safe action.
- If a note already exists, switch from create to targeted replace/insert after reading it.
