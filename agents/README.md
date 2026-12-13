# Agents on top of the brain

An "agent" here is a **role with written instructions** that any AI tool can take on (Claude, Grok, ChatGPT, Copilot).
The brain (raw sources + wiki) is the shared memory; each agent reads from it and writes back to it.
Because the instructions are plain text, the same agents work in any tool, which is the point of a company brain.

**How to run one:** open the repo folder in an AI tool that can edit files and say, for example:
*"Read CLAUDE.md, zapdos/CLAUDE.md and agents/lead-finder.md, then act as the lead-finder agent for metalworking companies in Singapore."*

| Agent | Job | Reads | Writes |
|---|---|---|---|
| [lead-finder](lead-finder.md) | Find companies and work out why now | public web, `zapdos/wiki/topics/` | `zapdos/raw/`, `zapdos/wiki/accounts/`, priority list |
| [meeting-prep](meeting-prep.md) | Brief the CEO before a meeting | account page, raw sources | `zapdos/wiki/meeting-prep/` |
| [call-notes](call-notes.md) | Turn call notes into follow-ups | your notes in `zapdos/raw/` | account page, `zapdos/pipeline.md` |
| [pipeline-keeper](pipeline-keeper.md) | Keep the pipeline honest | `zapdos/pipeline.md`, `log.md` | a weekly "who owes what" summary |

## Human-in-the-loop by design
Agents **draft**; a person **sends**. No agent sends emails or messages, scrapes LinkedIn, or contacts anyone on its own:
- Sending messages on someone's behalf needs their approval each time.
- LinkedIn's terms do not allow scraping or automated messaging.
- In enterprise sales, one bad automated message to a senior buyer costs more than the time saved.

## Ideas for later (not built)
Inspired by setups other people use: a **proposal agent** (pricing logic and past projects), a **brand agent** (fonts, templates and colours so every deck looks the same), and an **ops-monitor agent** (flags failed jobs and suggests a quick fix or an engineering ticket).
