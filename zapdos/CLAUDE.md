# Zapdos BD brain: instructions for the AI

This folder is a business-development brain for **Zapdos Labs** (AI video agents on a site's existing cameras).
It was built as a practice exercise from public sources only. It is not Zapdos's internal data.

Follow all rules in the root `../CLAUDE.md` (ingest, query, lint, web-source rules, facts vs "Our read:").
Extra rules for this folder:

## Folder layout
- `raw/` — public source notes (own words + link). Never edit.
- `wiki/accounts/` — one page per prospect company, or per segment (marked "Segment").
- `wiki/topics/` — what Zapdos sells, why now, competitors, priority list.
- `wiki/meeting-prep/` — one brief per upcoming meeting.
- `pipeline.md` — every live prospect: stage, next step, **who owes it, by when**.

## Rules
- Every account page must answer **"why now?"** with a dated, sourced signal.
- Tone: never lead outreach with a company's accident or court case. Use incidents to understand priorities, not as a sales hook.
- Record people by role only until a meeting is booked; then the meeting-prep brief may name the attendee.
- After any ingest or call note, update `pipeline.md`: no row without a next step, an owner and a date.
- Product claims must come from `wiki/topics/zapdos-offer.md`. Don't invent features, prices or customers.
- When Ester makes a call (keeps, drops or re-ranks something, corrects a fact, changes tone), label it **"My call:"** on the page and add an entry to `my-decisions.md`. Never write "My call:" for your own suggestions; those stay "Our read:".
- When you get something wrong and Ester catches it, add it under "What broke" in `my-decisions.md`.
