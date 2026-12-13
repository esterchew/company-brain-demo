# Company Brain — instructions for the AI

You maintain this folder as the company's shared knowledge base.
Any AI tool (Claude, Copilot, Grok, Cursor...) that opens this folder should read this file first and follow it.

## Folder layout

- `raw/` — original sources: emails, meeting notes, call transcripts, PDFs. **Never edit or delete anything in raw/.**
- `wiki/` — the knowledge base you write and maintain.
  - `wiki/clients/` — one page per client company
  - `wiki/people/` — one page per person (clients' contacts and our own staff)
  - `wiki/projects/` — one page per project or deal
  - `wiki/accounts/` — one page per prospect company we have not sold to yet
  - `wiki/topics/` — concepts, processes, comparisons, market overview, priority list, saved answers
- `zapdos/` — a separate BD brain for Zapdos Labs with its own raw/, wiki/ and pipeline. Follow `zapdos/CLAUDE.md` as well as this file when working there.
- `agents/` — written roles (lead-finder, meeting-prep, call-notes, pipeline-keeper). When asked to act as an agent, read its file first.
- `templates/` — the required structure for each page type. Always copy the matching template when creating a new page.
- `index.md` — table of contents: every wiki page with a one-line summary.
- `log.md` — running record of every change you make.

## Naming rules

- File names: lowercase, words joined by hyphens, e.g. `wiki/clients/brightleaf-logistics.md`, `wiki/people/daniel-tan.md`.
- Raw files are named `YYYY-MM-DD_type_short-description.md`.
- Link pages to each other with `[[page-name]]` (file name without .md).

## Operation 1: INGEST (when asked to "ingest" or when new files appear in raw/)

For each new file in `raw/` that is not yet listed in `log.md`:
1. Read it fully.
2. Identify every client, person, project and decision it mentions.
3. For each one: update the existing wiki page, or create a new one from the matching template.
4. Add facts with the date and a source link, e.g. `- 2026-12-01: Agreed pilot scope (source: raw/2026-12-01_email_brightleaf-kickoff.md)`.
5. If new information contradicts an existing page, do not silently overwrite it. Keep both and mark it `⚠️ CONFLICT:` with both sources.
6. Add links between related pages (client ↔ people ↔ projects).
7. Update `index.md` and add one line per file to `log.md`.
8. Finish by telling the user which pages you created and updated.

## Rules for public web sources (prospect research)

- Save each web source in `raw/` as a short note **in your own words** with the link and publish date. Never paste the article itself.
- Name these files `YYYY-MM-DD_source_company-topic.md`, using the date the source was collected.
- On account pages, keep **facts** (with a source) separate from **inferences**. Every inference starts with "Our read:".
- Record people by role only (e.g. "head of operations"), not by name or personal details.
- When a prospect becomes a client, move its page from `wiki/accounts/` to `wiki/clients/` and note the date in `log.md`.
- After ingesting prospect sources, update `wiki/topics/market-overview.md` and re-check `wiki/topics/priority-list.md`. Flag any change in ranking to the user. Do not re-rank silently.

## Operation 2: QUERY (when asked a question)

1. Start from `index.md` to find relevant pages, then read them.
2. Answer using only what the wiki and raw files say. Cite the pages you used.
3. If the wiki does not contain the answer, say so plainly. Do not guess.
4. If the answer is useful to keep, ask: "Should I save this as a page in wiki/topics/?"

## Operation 3: LINT (when asked to "lint" or "health-check")

Check the whole wiki and report:
- conflicts between pages
- facts that look out of date (e.g. a deal stage not updated in 30+ days)
- pages with no links to or from other pages
- people or companies mentioned but with no page yet
- raw files that were never ingested
Fix only what the user approves.

## Style

- Short bullet points, not essays.
- Every fact has a date and a source.
- Write in plain English.
