# Company Brain — Brightleaf demo

A working example of a "company brain": a folder of plain markdown files that an AI reads, writes and keeps up to date.
Built on Andrej Karpathy's [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

> **All data here is fictional.** Brightleaf Logistics, Daniel Tan and Priya Nair are made-up examples.

## How it works

```
raw/  ──►  AI agent (follows CLAUDE.md)  ──►  wiki/  ──►  any AI tool answers questions
                                                ▲                    │
                                                └── good answers ────┘
                                                    saved back
```

| Part | What it is | Who edits it |
|---|---|---|
| [`CLAUDE.md`](CLAUDE.md) | The rulebook the AI follows | Human |
| [`raw/`](raw/) | Original emails and meeting notes, never edited | Human adds files |
| [`wiki/`](wiki/) | Organised pages for clients, people, projects | AI |
| [`templates/`](templates/) | Required layout for each page type | Human |
| [`index.md`](index.md) | Table of contents | AI |
| [`log.md`](log.md) | History of every change | AI |

## What this demo shows

Two raw sources were ingested:

1. **[Kickoff email, 1 Dec](raw/2026-12-01_email_brightleaf-kickoff.md)** — pilot at one warehouse, go-live 15 Jan 2027, plan due 12 Dec.
2. **[Follow-up meeting, 8 Dec](raw/2026-12-08_meeting_brightleaf-followup.md)** — scope expands to two warehouses, go-live moves to 1 Feb 2027, plan now due 15 Dec, budget unclear.

The second source **changes facts from the first**. The AI didn't just append — it updated every affected page, marked the old decision as superseded, kept a source link on every fact, and flagged the open budget risk:

- [Client: Brightleaf Logistics](wiki/clients/brightleaf-logistics.md)
- [Project: AI forecasting pilot](wiki/projects/brightleaf-ai-forecasting-pilot.md)
- [Person: Daniel Tan](wiki/people/daniel-tan.md)
- [Person: Priya Nair](wiki/people/priya-nair.md)

## Try it yourself

1. Clone or download this repo.
2. Open the folder in an AI tool that can edit files (Claude desktop app, Claude Code, Cursor).
3. Ask a question, e.g. *"What do we owe Brightleaf and by when?"* or *"How does Priya want updates?"*
4. Add a new file to `raw/` and say *"Read CLAUDE.md, then ingest the new files in raw/."*
5. Run *"Lint the wiki"* to health-check it.

Because the brain is just text files, any AI tool can use it — swap tools without losing knowledge.
