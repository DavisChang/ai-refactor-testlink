# TestLink Research Wiki Agent Guide

This workspace is a research project for understanding `raw/testlink-code` and planning a rewrite with React, Next.js, and PostgreSQL.

## Directory Model

- `raw/`: immutable source material. Keep original repositories, documents, datasets, meeting notes, screenshots, and clipped web articles here.
- `wiki/`: compiled knowledge written by the LLM. This is not a mirror of raw files; it is the working knowledge base.
- `AGENTS.md`: operating rules for ingestion, query, lint, and update work.

## Core Commands

### wiki-init

Initialize or repair the research workspace.

1. Ensure `raw/` and `wiki/` exist.
2. Ensure `wiki/index.md` exists and links major pages.
3. Ensure `wiki/log.md` exists and records timestamped operations.
4. Do not move or rewrite raw source unless the user explicitly asks.

### wiki-ingest

Compile a new source into wiki pages.

1. Put the source under `raw/<source-name>/`.
2. Identify source type, ownership, runtime, dependencies, entry points, data stores, and externally visible behavior.
3. Create or update `wiki/source-<source-name>.md` with:
   - Source identity
   - Summary
   - Important files and directories
   - Functional responsibilities
   - Open questions
   - Links to related wiki pages
4. Create or update concept pages when the source clarifies a reusable concept.
5. Add backlinks from related pages.
6. Append a concise entry to `wiki/log.md`.

### wiki-query

Answer questions from the wiki first, then inspect `raw/` only when needed.

1. Start with `wiki/index.md`.
2. Follow concept backlinks before searching raw files.
3. When answering implementation or migration questions, cite both the wiki page and the raw file path when available.
4. If the wiki is stale or incomplete, update it before or after answering.

### wiki-lint

Health-check the wiki every 5 to 10 ingests or after broad updates.

Check:

- Every page reachable from `wiki/index.md`.
- Every concept page has backlinks or is marked as standalone.
- No page claims behavior without either a raw path reference or an explicit inference label.
- `wiki/log.md` contains the latest operation.
- Migration pages distinguish current behavior from proposed rewrite design.

### wiki-update

Update existing pages when knowledge changes.

1. Read the current page and any linked concept pages first.
2. Preserve stable headings and backlinks.
3. Replace incorrect claims rather than appending contradictory notes.
4. Add a `wiki/log.md` entry with changed pages and reason.

## Writing Rules

- Use Traditional Chinese for narrative documentation unless the source term is an English product, class, table, route, or file name.
- Keep raw source paths in monospace.
- Use wiki links like `[[domain-model|Domain Model]]` and `[[migration-plan|Migration Plan]]`.
- Mark uncertain conclusions as `推論：`.
- Separate current system facts from rewrite recommendations.
- Prefer concise architecture and behavior summaries over line-by-line code descriptions.

## Current Priority

The active source is `raw/testlink-code`, a legacy TestLink PHP application. The immediate goal is to understand the complete product surface and produce a migration plan for React / Next.js / PostgreSQL.
