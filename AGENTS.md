# LLM Wiki: World Models

This project is a persistent, Obsidian-friendly LLM Wiki. Codex maintains the generated wiki layer; the user curates sources and directs priorities.

## Project Structure

- `raw/` - Immutable source documents. Read from this directory but do not modify files here unless explicitly asked.
- `wiki/` - LLM-generated and maintained markdown pages.
- `wiki/index.md` - Master content catalog. Read first and update after every durable wiki change.
- `wiki/log.md` - Append-only chronological operation log.
- `outputs/` - Generated reports, lint results, exports, and other deliverables.

## Page Conventions

Every generated wiki page must have YAML frontmatter with `title`, `type`, `sources`, `related`, `created`, `updated`, and `confidence`.

- Use kebab-case filenames.
- Use `[[wikilinks]]` for internal wiki links.
- Cite raw files with relative paths such as `raw/articles/example.md`.
- Mark contradictions and unresolved uncertainty with Obsidian callouts.

## Workflows

### Ingest

1. Read `wiki/index.md` and recent `wiki/log.md` entries.
2. Read the source file from `raw/`.
3. Create or update one source summary in `wiki/sources/`.
4. Update or create related concept, entity, comparison, or question pages.
5. Add cross-links and source paths.
6. Update `wiki/index.md`.
7. Append a dated entry to `wiki/log.md`.

### Query

Read `wiki/index.md` first, search `wiki/` with `rg` when needed, consult `raw/` for exact evidence, and save durable synthesis when requested.

### Lint

Check for contradictions, stale claims, orphan pages, broken wikilinks, missing concept pages, un-ingested raw sources, missing source paths, and index drift. Save substantive results to `outputs/lint-YYYY-MM-DD.md`.

### Remote Mirrors

Remote/server mirrors may omit PDFs and other bulky source files. This is acceptable for query and synthesis work when `wiki/`, raw markdown notes, `wiki/index.md`, `wiki/log.md`, and `AGENTS.md` are present.

- Treat missing PDF paths in source metadata as intentionally unavailable unless the user says otherwise.
- If exact PDF evidence is needed, use source URLs, temporary downloads, or ask the user before changing source-backed claims.
- For write access, use a pull-edit-health-check-commit-push loop and avoid concurrent writes from multiple agents.

## Safety

- Do not modify `raw/` unless explicitly asked.
- Do not delete wiki pages without explicit approval.
- Preserve user-authored notes outside `wiki/`.

Initialized: 2026-06-03
