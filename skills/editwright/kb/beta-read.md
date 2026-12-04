---
title: Beta read with simulated readers
kind: kb
checked: 2026-12-03
summary: Read when the author asks for a beta read, test readers, or where readers would stop.
---
<!-- Method adapted from the Apache-2.0 first-reader skill in Shubhamsaboo/awesome-llm-apps (agent_skills/first-reader); text written fresh. -->

# Beta read with simulated readers

An editor sees the whole piece at once, remembers all of it and never gets bored. A reader has none of those powers. A beta read measures the reader's experience, not the text's properties, so it has to be run by readers who cannot see ahead. It complements the developmental pass; it never replaces it.

## Who reads

- One fresh subagent per reader, two or three readers, each with a one-line persona drawn from the piece's real audience (who they are, why they picked it up, how busy they are). Add one skeptical skimmer for nonfiction.
- If the piece is already in your own context, you are not a reader. Every reading step goes through fresh subagents.

## The no-lookahead read

1. Split the piece into passages of a few paragraphs (`EW show <job> --para N-M`).
2. Hand each reader one passage at a time. After each, the reader writes one line: lean in, steady, drift, or quit, with the phrase that caused it. A reader who quits gets no more passages.
3. The skimmer sees only the title, headings and first sentences (`EW show <job> --firsts`) and says what they think it is and whether they would read it.

## The recall test

After the read, without the text, each reader retells what they still have: the point, the example they would repeat, one image or line. What nobody recalls did not land, however well it is written. Generic claims a reader could have met in any piece are a sign the draft is hollow.

## The report

- Three to six plain sentences: whether the skimmer would open it, where each reader leaned in, drifted or left (by passage number and quoted phrase), what survived recall, and one question back to the author.
- Readers say what happened to them, never how to fix it. No rewrites, no suggested sentences. Findings that need a fix become editorial-letter items or queries, under the usual rules.
- The author can ask a reader a follow-up. The answer comes from that reader's own passage log, not a fresh look at the text.

## When it does not fit

- Reference material (API docs, FAQ, changelog) is foraged, not read in order: run the skimmer with a lookup question instead.
- Under about 150 words: one cold reader, first reaction and what they would retell.
- Fiction and poetry: the read and the recall test work; skip the hollow-claims check.

Related: [deliverables.md](deliverables.md), [argument.md](argument.md), [levels.md](levels.md)
