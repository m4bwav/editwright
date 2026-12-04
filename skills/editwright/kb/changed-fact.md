---
title: Changed fact (ripple pass)
kind: kb
checked: 2026-12-03
summary: Read when the author revised one fact (a date, a place, a price, a format) and other lines may still state the old one.
---
Idea from awesome-llm-apps ripple (harvest alla-ripple, https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_llm_apps/ripple, Apache-2.0), written fresh. A method, not yet checked against real manuscripts.

1. Take the before and after wording. Run `EW ripple <job> --before "..." --after "..."` for candidate paragraphs. It is a prefilter: read the rest too when the piece is short.
2. For each candidate ask one question: was it compatible with BEFORE, and is it incompatible with AFTER, in its own words, for the same entity, event and time?
3. Rank it `conflict` (it contradicts AFTER outright) or `review` (it leans on the fact, but no conflict is shown). Leave historical, conditional, other-entity and merely related lines alone.
4. Give each flag one `action`: `replace` (fix only the obsolete clause and keep the rest), `delete` (a dead instruction or promise; never turn it into a negation), `keep` (say why), or `query` (the new value is unknown: ask one question).
5. Never drop the specific detail to make a line look fixed. Never invent an address, date, name or price.
6. In human-authored mode a `replace` that brings new words is still a query ([ai-text-rules.md](ai-text-rules.md)). `EW suggest` refuses a replace identical to its quote and a delete that carries text.
