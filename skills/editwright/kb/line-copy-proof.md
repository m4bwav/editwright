---
title: Line, copy and proof passes
kind: kb
checked: 2027-01-02
summary: Read when running a line, copy or proof pass, reading ew.py stats counts, or deciding how many suggestions to deliver.
---
# Line, copy and proof passes

Scope limits per level: [levels.md](levels.md). Sources: [editing craft note](../../../ai-docs/research/2026-10-08-editing-craft.md), [tools survey](../../../ai-docs/research/2026-10-08-tools-survey.md).

## Line pass
- Told where showing would serve, or shown where one line of telling would serve better? (Browne & King ch. 1)
- Narration explaining what the scene already showed? (Gardner)
- Unbridged psychic-distance jumps inside a paragraph? (Gardner)
- Dialogue mechanics: ornate tags, adverbs, too many or too few beats? (Browne & King)
- Unintended repetition of a word, gesture or idea? (Browne & King, Le Guin)
- Slow page with no inner pull? (Maass, microtension)
- Read aloud: does rhythm snag, does sentence length go monotonous? (Le Guin)
- Where would a first-time reader's interest drop? (Saunders)
- Every suggestion offered, not imposed, and keeps the author's diction (CIEP p. 6).

## Copy pass
- Style sheet first: references, numbers, punctuation, word list, characters, places, timeline, world terms, deliberate deviations ([deliverables.md](deliverables.md)).
- Spelling, grammar, usage, punctuation against the sheet.
- Continuity: ages, eye colour, travel times, days of the week, who knows what. A revised fact: [changed-fact.md](changed-fact.md).
- Dialogue and thought styling per Chicago 18 fiction guidance or the author's stated style.
- Query obvious factual errors; do no research. Flag legal risks; do not solve them.
- Queries valid, clear, concise, humble, numbered, polite (ACES).
- No substantial rewriting (CIEP p. 17).

## Before a pervasive or laborious change
From Saller, [cited in deliverables.md](deliverables.md).
- Is it wrong? Is it confusing? Is it ugly in a way that hinders the reader? An odd style that is consistent and clear stays, unless a house style binds it (ch. 6).
- Time on tiny conformity can hide a content problem. Raise the big problem first (ch. 6).
- Style rules are convenience and can be negotiated; grammar far less so. A query says which it is raising (ch. 3).

From Cameron, *Verbal Hygiene* (1995), ch. 2 and ch. 6.
- Name the ground of each style flag: reader harm, the house rule, or plain taste. Taste is allowed if labelled as taste; it is not a finding.
- Consistency has to earn its place. Her informants could not show that readers complain about harmless variants, so do not rank such a variant as a confusion. Where a house style binds, the house style is the reason: say so.
- Shorter and plainer are values, not neutral facts. Do not flag a passage as wordy unless the words cost this reader something.

## Repeated fixes
- A pattern that looks inconsistent may be deliberate, above all in fiction. Saller mass-added accents to a name and had to remove each by hand, since the author used them by context (ch. 6).
- So query the pattern first with a sample. Then list the fix per location, one ID each, for acceptance; use `occurrence` when it repeats in a paragraph. Never one sweeping suggestion.
- Mass replace also breaks words: her examples are Paris Peach Conference, and causal turned to casual (ch. 7). Read each location.
- Against the volume cap below, a repeated fix counts as one finding: show the sample and the count first.

## Proof pass
- Typos, layout errors, style decisions applied.
- Earlier corrections actually made (compare stages).
- Figures and tables numbered and placed; index consistent.
- Out of scope: rephrasing for flow, changing spelling preferences, restructuring (CIEP p. 16).

## Reading ew.py stats
Counts are prompts to look, never verdicts. A count names where to read; the finding is what the reading shows.
- Sentence lengths: look for monotony in a passage (Le Guin, read aloud). Do not push toward short and plain; that is Hemingway's known bias and drags prose to one shape.
- Close repeats: check each against intent. An echo can be deliberate (Le Guin's crowding); accidental repetition is the target (Browne & King, "once is usually enough").
- -ly adverbs and dialogue tags: look hardest at adverbs on tags and at ornate tags (Browne & King). A plain count is the simple-rule approach writers criticise in AutoCrit; for the first pages of fiction there is a published range ([opening.md](opening.md)).
- Filter words, crutch words, was+ing: treat as places to read, like ProWritingAid's narrow named reports. Nothing in the research sets a threshold for them.
- Stock gestures (nods, sighs, smiles, pounding hearts) in narration: over 5 per 1,000 words is rare in published short stories (25 of 805; crime 13 of 173) and common in amateur ones (66 of 320). Below that they hardly differ; which ones to raise is `stock-beat` in [story-checks.md](story-checks.md). Not counted: novels, romance, scripts. Speech in single quotation marks or after a dash reads as narration.
- The `look` block points to [story-checks.md](story-checks.md); the `clarity` and `structure` lines to [clarity.md](clarity.md) and [structure.md](structure.md).
- Set the genre first (AutoCrit lesson); what counts as a problem depends on it.
- Check the style sheet's "author style, keep" entries before flagging. Fragments, odd punctuation and long sentences are often deliberate: [slip or choice](syntax.md#slip-or-choice).
- Compare against the book's own baseline, not a bestseller average (regression to the mean).
- Run the counts before any model call: cheap, deterministic, explainable.

## Volume cap
- Floods kill trust: one ProWritingAid user found about one real problem per thirty flags (tildes.net thread); Lex users accept under half of brevity and readability flags (adopter.substack.com).
- Cap findings per pass, rank by severity, deliver the top ones first. No source gives a number; the cap is editwright's choice.
- Let the author pick which checks run; explain every suggestion (Lex).
- Keep the suggestion list the source of truth; formats are views of it ([delivery.md](delivery.md)).

## Replacement limits
A replacement is allowed only for the smallest span (typo, comma, tense slip, cut, reorder) and must reuse the author's words. Anything needing new wording is a query. Counting rules: [ai-text-rules.md](ai-text-rules.md).

Related: [levels.md](levels.md), [fiction.md](fiction.md), [deliverables.md](deliverables.md), [ai-text-rules.md](ai-text-rules.md)
