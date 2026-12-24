# Company Brain: from client updates to finding the next clients

A working "company brain": a folder of plain markdown files that an AI reads, writes and keeps up to date.
Built on Andrej Karpathy's [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

**The scenario:** we're a small (fictional) startup selling an AI demand-forecasting tool to warehouses.
- **Part 1** shows how the brain keeps an existing client's information up to date as emails and meetings come in.
- **Part 2** shows how the same brain supports business development: researching real companies from public sources and deciding who to approach next.
- **Part 3** applies it to a real company: a BD brain for **[Zapdos Labs](zapdos/README.md)**, with prospects, a pipeline and a meeting brief, plus **[agents](agents/README.md)** that run on top of the brain.

> **What's real and what isn't:** our startup, Brightleaf Logistics, Daniel Tan and Priya Nair are fictional.
> The five prospect companies in Part 2 are **real**, researched from **public sources only**, with a link to every source.

## How this was made
Built with Claude (Anthropic). Claude did the web research, saved the sources and drafted the pages and repo commits. My own decisions, checks and corrections are recorded in **[my decisions log](zapdos/my-decisions.md)**.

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
| [`raw/`](raw/) | Original emails, meeting notes and source notes, never edited | Human adds files |
| [`wiki/`](wiki/) | Organised pages for clients, prospects, people, projects, topics | AI |
| [`templates/`](templates/) | Required layout for each page type | Human |
| [`index.md`](index.md) | Table of contents | AI |
| [`log.md`](log.md) | History of every change | AI |

## Part 1: Keeping a client up to date (fictional)

Two raw sources were ingested:

1. **[Kickoff email, 1 Dec](raw/2026-12-01_email_brightleaf-kickoff.md)**: pilot at one warehouse, go-live 15 Jan 2027, plan due 12 Dec.
2. **[Follow-up meeting, 8 Dec](raw/2026-12-08_meeting_brightleaf-followup.md)**: scope expands to two warehouses, go-live moves to 1 Feb 2027, plan now due 15 Dec, budget unclear.

The second source **changes facts from the first**. The AI updated every affected page, marked the old decision as superseded, kept a source on every fact, and flagged the open budget risk:

- [Client: Brightleaf Logistics](wiki/clients/brightleaf-logistics.md)
- [Project: AI forecasting pilot](wiki/projects/brightleaf-ai-forecasting-pilot.md)
- [Person: Daniel Tan](wiki/people/daniel-tan.md) · [Person: Priya Nair](wiki/people/priya-nair.md)

## Part 2: Finding the next clients (real companies, public sources)

16 public sources (company reports, press releases, news) were saved in `raw/` as short notes with links, then ingested into:

- **[Market overview](wiki/topics/market-overview.md)**: what's happening in Singapore logistics and AI
- **[Priority list](wiki/topics/priority-list.md)**: the five prospects ranked on pain, budget, build-vs-buy and timing, plus a draft first outreach email
- Account pages: [SingPost](wiki/accounts/singpost.md) · [Ninja Van](wiki/accounts/ninja-van.md) · [YCH Group](wiki/accounts/ych-group.md) · [CWT](wiki/accounts/cwt.md) · [SATS](wiki/accounts/sats.md)

Every account page separates **facts** (each with a source) from **"Our read:"** inferences, so a reader can check what is known versus what is judgment.

**Short version of the ranking:** SingPost first (a public cost-to-serve target and a new single hub where forecasting errors are expensive), Ninja Van second (clearest pain, but budget risk), YCH as a channel partner rather than a buyer, and CWT and SATS last because both are building AI in-house.

## Part 3: A BD brain for Zapdos Labs (real companies, public sources)

A practice run of a business development intern's first week at Zapdos Labs, which runs AI video agents on a site's existing cameras. **[Start here](zapdos/README.md).**

- **[Why now](zapdos/wiki/topics/why-now.md):** large Singapore construction sites must already have cameras, contractors are adopting AI video, and safety pressure rose in 2026.
- **[Priority list](zapdos/wiki/topics/priority-list.md):** Chip Eng Seng, Seatrium, metalworking SMEs, Woh Hup, Zheng Keng.
- **[Pipeline](zapdos/pipeline.md):** every prospect with a next step, an owner and a date.
- **[Meeting brief](zapdos/wiki/meeting-prep/chip-eng-seng-brief.md):** one page for a first call with the top prospect.
- **[Installer channel](zapdos/wiki/topics/installer-channel.md):** selling through the CCTV installers already on every large site.

## Agents on top of the brain

**[agents/](agents/README.md)** holds written roles any AI tool can take on: a **lead-finder**, **meeting-prep**, **call-notes** and **pipeline-keeper** agent. They read from the brain and write back to it. They draft; a person decides and sends.

## Try it yourself

1. Clone or download this repo.
2. Open the folder in an AI tool that can edit files (Claude desktop app, Claude Code, Cursor).
3. Ask a question, e.g. *"Who should we approach first and why?"* or *"What do we owe Brightleaf and by when?"*
4. Add a new file to `raw/` and say *"Read CLAUDE.md, then ingest the new files in raw/."*
5. Run *"Lint the wiki"* to health-check it.

Because the brain is just text files, any AI tool can use it, so you can swap tools without losing knowledge.
