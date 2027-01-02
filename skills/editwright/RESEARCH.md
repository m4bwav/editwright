# Research: editwright

Findings that back [SKILL.md](SKILL.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); test runs and their evidence in [TESTS.md](TESTS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: Professional editing practice (levels of edit, editorial letters, style sheets, fiction and nonfiction craft, script coverage), AI-text provenance rules (watermarks, detectors, copyright, publisher and contest policies) and manuscript-editing tools, for an agent that diagnoses and never rewrites the author. Tier `moderate`. Last refresh 2026-10-08; next due 2026-11-07.

## Current understanding

Full notes, every claim sourced and dated, are in the repository's `ai-docs/research/` (five notes of 2026-10-08); the distilled rules are in [kb/](kb/INDEX.md).

- Levels of edit are settled practice (CIEP, EFA, ACES, Chicago 18th of 2024): big to small, each level with hard scope limits; a copyedit does no substantial rewriting, a proof does no rephrasing. CIEP: an editor should not change the author's tone or style unless it fails the intended readers. EFA and CIEP disagree on where line editing and assessment sit. Confidence high.
- Fiction craft lenses (Gardner, Swain, Browne and King, Saunders, Le Guin, Maass, Story Grid, Truby, McKee) are current and respected; Cron's brain-science framing is criticised; Gardner's "continuous dream" is contested for metafiction. Confidence high for the questions, medium for status claims.
- Since 2026-08-14 Anthropic watermarks text that new Claude models write (a SynthID-Text variant); only words Claude chooses carry it, and a light proofread of human text leaves "very little (if anything)" to detect. Google SynthID Text and OpenAI textGrain (2026-10-05, EU) work alike. EU AI Act Art. 50 applies since 2026-08-02 with an editing exemption; the Omnibus grace for marking by systems already on the market ended 2026-12-02, and the final Code of Practice (2026-06-10) allows one marking layer for free-form text and lifts the deployer label where a human holds editorial responsibility (R-20261218-1). Confidence high (primary pages fetched); detector access is limited to eligible organisations. Moving fast.
- The rules that matter to authors are about who wrote the words: KDP (AI-assisted editing needs no disclosure, AI-generated text does), Authors Guild Human Authored (de minimis AI), US Copyright Office (disclaim more than de minimis AI text), strict magazines and contests (Clarkesworld, Asimov's, Uncanny, Writers of the Future, Nebulas) ban AI-written text and some ban AI help of any kind. No policy publishes a percentage; editwright's 0 (fiction) and 1% capped at 50 words (nonfiction) are its own choice. Confidence medium; some policy pages could not be fetched.
- Tools: generators (Sudowrite, Novelcrafter, NovelAI, Squibler) rewrite; analysers (Marlowe, Fictionary, Plottr) diagnose. Grammarly Authorship labels spans but once laundered its own rewrites as human. The closest open plugin, APODICTIC, has a no-drafting firewall but no ledger. No tool combines diagnosis, an enforced no-rewrite rule and an author-owned ledger. Confidence medium.
- Delivery: a stdlib .docx with tracked changes and comments is feasible (read back by pandoc and LibreOffice; not yet opened in Word). python-docx 1.2.0 has comments but no tracked changes. The Google Docs API gained SUGGEST write mode and range comments on 2026-09-30; uploading a .docx converts tracked changes into suggestions. Confidence medium; Word and the Google conversion of editwright's output are untested.
- Long manuscripts: whole-book context does not make global judgements reliable (NoCha, FABLES and 2025 follow-ups); use chapter cards, a story bible and quoted evidence for every global note. Tokens per word on the newest tokenizer is unsettled (about 1.3 to 1.8).

## Open questions

- Does Word open editwright's review.docx without a repair prompt? Does Google Docs import it as suggestions? (untested 2026-10-08)
- Tokens per word on the current Claude tokenizer: measure with the token-counting API.
- Society of Authors, Medium, Simon & Schuster and NYC Midnight AI rules: pages unreachable or not found on 2026-10-08.
- Black List evaluation categories and US stage-play format pages were blocked; facts from secondary sources.
- Should editwright use the Docs API SUGGEST mode directly once it settles (it is weeks old)?

## Search plan

Four tracks; every refresh runs at least one query on each (scope each to the period since the last refresh; add the year). Protocol §4 explains the tracks and how tooling, practice and testing findings are judged.

Subject (the goal and the latest thinking on reaching it):

- `Claude text watermark OR SynthID text OR textGrain <year>`; `anthropic.com/news` watermark updates
- `"AI-assisted" "AI-generated" KDP OR "Authors Guild" OR "Copyright Office" policy <year>`
- `Clarkesworld OR Asimov's OR "Writers of the Future" AI policy submissions <year>`
- `Chicago Manual of Style 18th OR 19th edition update <year>`; `CIEP OR EFA levels of editing <year>`
- `AI detector false positive study <year>`; `EU AI Act Article 50 code of practice text marking <year>`

Tooling (skills, plugins, MCP servers, scripts, knowledge graphs built for this subject):

- `path:SKILL.md "manuscript editing"` on GitHub code search, sorted by recently updated; `npx skills find "manuscript editing"` and skills.sh for install counts
- `https://registry.modelcontextprotocol.io/v0/servers?search=manuscript editing`; fallback `"manuscript editing" mcp server site:glama.ai OR site:pulsemcp.com`
- `"manuscript editing" skill OR plugin OR "mcp server" <year> site:github.com`
- Most used: skills.sh weekly and 24-hour installs for `manuscript editing` (never all-time; exclude meta and installer skills); `anthropics/claude-plugins-official` and `claude-plugins-community` searched for `manuscript editing` (record the tier)
- Practitioner test on every candidate: commit in the last 90 days, issues answered, no bundled `*.test.*` or `conftest.py` from an unknown author, author has other work in the area, ships `evals/` or paired results; `path:SKILL.md "manuscript editing" evals OR benchmark`
- Provenance tiebreaker: which model and reasoning setting wrote each candidate (`evals.json` / frontmatter `model`, README or changelog credit, commit messages); prefer the latest frontier model at its highest reasoning setting, read over inferred
- Supersession sweep: `"manuscript editing" skill deprecated OR superseded OR archived <year>`; archive flag on every tool already listed here

Most discussed and the converged thinking (comment volume over points; what the most-used and most-discussed sources agree on becomes a claim in Current understanding):

- `hn.algolia.com/api/v1/search_by_date?query=manuscript editing` and `site:reddit.com/r/ClaudeAI OR r/ClaudeCode "manuscript editing" <month>`
- OpenAlex `works?search=manuscript editing agent&sort=cited_by_count:desc&filter=from_publication_date:<last check>`; the two most-cited through Semantic Scholar

Practice (how others use AI agents on this goal, and everything in between):

- `"how I use" OR "my workflow" "manuscript editing" "claude code" OR codex OR cursor <year>`
- `site:arxiv.org "manuscript editing" agent "case study" OR empirical OR telemetry <year>`
- `"manuscript editing" site:simonwillison.net OR site:latent.space OR site:anthropic.com/engineering <year>`; hn.algolia.com `"manuscript editing" agent` sorted by date

Testing (how work on this subject is verified, and how skills for it are tuned):

- `"manuscript editing" verify OR validate OR "smoke test" OR checker agent <year>` (what evidence shows the job was done)
- `path:SKILL.md "manuscript editing" test OR eval OR evals` on GitHub; `"manuscript editing" evals OR "eval suite" OR regression "agent skill" <year>`
- `site:arxiv.org "manuscript editing" agent evaluation OR benchmark <year>`; promptfoo, Inspect or DeepEval docs for assertion types that fit this subject

Best sources (primary first): CIEP, EFA and ACES pages; Chicago Manual of Style Online; anthropic.com/news and the policy pages of KDP, the Authors Guild, the US Copyright Office and each magazine; GitHub code search for SKILL.md files. Sources that proved noisy: SEO lists of AI writing tools, spam pages about an APA 8th edition, Reddit (blocked; use search snippets).

## Findings log

Newest first. One entry per material finding; a quiet refresh gets one entry saying so. `Track` is subject, tooling, practice, or testing.

### R-20270102-3 · 2027-01-02 · Tense slips and broken-off sentences: no counter, one question
- Summary: the book says an unwanted change of tense escapes its own writer, and that a fragment, a passive or a change of tense is right when it has a purpose. `tense` was a label here with no check behind it.
- A counter was tried and dropped. A paragraph whose narration stands in the other tense occurs in 39 to 56 of 100 published short stories (805, seven draws) and in 60 of 120 amateur ones. One action verb in the present between two past sentences: 1 to 17 of 100 published stories, 7 and 23 of 100 amateur ones, and most of the amateur hits read by eye were stories told in the present or verbs with one form.
- The question instead, on two local models: 16 published paragraphs a round, eight left alone (each with a change of tense or a fragment of the writer's own) and eight with one planted slip. On the second round, with fresh paragraphs and the final wording, planted slips raised went from 8 to 8 and from 2 to 4 of 8; other lines fell from 48 to 29 and from 55 to 35. Both models still raised something on most untouched paragraphs, because the test asked them to look for it.
- Limits: one draw per paragraph, two small models, short stories only. Six of eight planted slips were tenses.
- Track: subject, testing
- Sources: Roy Peter Clark, The Glamour of Grammar (2010), ch. 33, 35 and 38, paraphrased
- Magnitude: n/a (added source)
- Applied: C-20270102-3

### R-20270102-2 · 2027-01-02 · Books for young readers: what levelled storybooks hold, and what commas do not say
- Summary: the book gives each kind of children's book measures of its own. Checked on English books with a level from their publisher. African Storybook, 2,354 books, five levels: middle values 8, 13, 26, 38 and 55 words a page, 6.2, 7.6, 10.0, 10.0 and 10.9 words a sentence. Pratham Books, 154 books, levels 1 to 4 (not used while the counts were written): 14, 31, 70 and 141 words a page, 6.2, 7.3, 10.6 and 9.2 words a sentence. So both start at 6 words a sentence, as the book says for its first level (five to seven), and differ by up to four times in words a page.
- On one half of the African Storybook set, cuts between the middle values of the other half named the right level from words a page in 47 of 100 books, the right one or its neighbour in 91; from sentence length in 26 and 60.
- Commas: the book reads many commas as a sign of hard text. On 3,543 passages for grades 3 to 12 ranked by teachers (CLEAR corpus), commas and clause words added nothing once sentence and word length were known (partial correlation with ease -0.03 and +0.02); the share of words of eight letters or more did (-0.24).
- Can a page stop an editor from calling the refrain of a picture book a fault? Two local models gave five notes each on stories with a refrain. Without the page 15 of 124 notes (one model, 24 stories) and 9 of 60 (the other, 12 stories) raised a repeat; with a section on what to leave alone 25 of 116 and 9 of 60; with an order to list the refrain first, more again (14 of 59 for the second). Naming it drew the eye to it. Striking such notes in a second pass took the second model from 14 to 1, at the price of 9 of 45 other notes, and the first only from 25 to 18. So the page has the strike as its last step, and nothing about repeats before it.
- A third model, twelve other stories: the strike took its notes on repeats from 4 to 1, at the price of 14 of 56 other notes.
- The page finder on eleven picture-book manuscripts by strangers (GitHub): at first it missed most marks in three of them (`Page 4 (Spread 1 - Left)`, `Spread 2 (pages 6-7)`) and counted `*Illustration: ...*` lines as story in others. Mended; one manuscript that states its own length, 536 words, now counts to exactly 536.
- Limits: publishers set the levels, partly by the length of the text itself, so this is what they publish and not what a child can read. Many of the storybooks are translations or by new writers. The questions in the page are book rules, unverified.
- Track: subject, testing
- Sources: Kathleen T. Horning, From Cover to Cover (2nd ed., 2010), ch. 5 and 6, paraphrased; github.com/global-asp (asp-raw-db, pb-source); storyweaver.org.in (levels); CommonLit CLEAR corpus
- Magnitude: n/a (added source)
- Applied: C-20270102-2

### R-20270102-1 · 2027-01-02 · Stock gestures: published and amateur stories differ at the top only
- Summary: the book says familiar gestures (a racing heart, a lit cigarette) fill pages and tell nothing. Counted in the narration of whole stories: 160 from two fantasy and science fiction magazines and 472 from two literary ones, beside 320 amateur ones from two open writing sites. Over 5 per 1,000 words: 7 of 160, 5 of 472, 66 of 320. Medians are close (1.4 to 2.9 published, 2.5 to 2.8 amateur), and below the limit the rate says nothing; on the first 1,250 words the science fiction magazine was no different from the amateurs at all. 55 hits read by eye: 52 were such gestures.
- Held out: 173 stories from a crime magazine, 13 over 5 (median 2.4), so 25 of 805 in all; 222 stretches of 3,000 words from ten books of stories printed between 1892 and 1922, 4 over 5. 50 more hits read by eye: 49 were such gestures.
- Limits: short stories only, amateurs from two open sites, no romance or novels. The limit was read off the same stories, except half of the literary ones (4 of 233 over it), the crime stories and the older books. Single quotation marks and dashes are not read as speech. Nothing here says that cutting gestures sells a story.
- Track: subject, testing
- Sources: Francine Prose, Reading Like a Writer (2006), ch. 2 to 10, paraphrased; counts with `ew.py stats`

### R-20270101-1 · 2027-01-01 · First pages: which of Lukeman's signs hold on published openings
- Summary: the book gives the order an agent reads in and some signs to go by. Counted on the first 1,250 words of 160 stories from two online fantasy and science fiction magazines, 120 stories from an open writing-prompt set and 200 from an open story forum (the last held out while the count was chosen), then on 239 stories from two literary magazines. -ly adverbs separate published from amateur (chance that an amateur opening has the higher rate: 0.79 and 0.73 against the first two magazines, 0.69 and 0.63 against the literary ones; published median 7 to 9 per 1,000, middle 80% from about 3 to 16), and amateur openings start with speech two to four times as often. The first range, 3 to 14, came from the fantasy magazines alone and called 17% of the literary openings high; 3 to 16 calls 10% high, and 8% of 233 later ones from the same two. Names in -ly (Emily, Sully) and adjectives (deadly, ghostly) are left out of the count. Question marks, brackets, adjectives and the number of names do not separate them, or point the other way. A counter for small talk was tried and dropped (14% against 18%). On the forum no sign went with votes (adverbs +0.12, 95% interval -0.02 to +0.27).
- Limits: four magazines, short stories only, no crime or romance, online amateurs who mostly post first drafts. Nothing here says that cutting adverbs sells a story.
- Track: subject, testing
- Sources: Noah Lukeman, The First Five Pages (Fireside, 2000), introduction and ch. 1 to 19, paraphrased; counts with `ew.py stats` and a part-of-speech tagger
- Magnitude: n/a (added source)
- Applied: C-20270101-1

### R-20261218-1 · 2026-12-18 · Subject: EU text-marking dates settled; no new author-policy changes
- Summary: Art. 50(4) deployer labelling applies since 2026-08-02; Art. 50(2) machine-readable marking for generative systems already on the market before then had an Omnibus grace to 2026-12-02, now passed. The final Code of Practice (published 2026-06-10) needs two marking layers but one for free-form text, and human review with editorial responsibility removes the deployer's labelling duty, which matches editwright's suggest-only stance (the author keeps the pen). KDP, Authors Guild, Clarkesworld: no policy change found since 2026-11-07 (search returned only the 2023 KDP rule). Tooling, practice, testing: nothing new found in this pass.
- Track: subject. Sources: https://www.reedsmith.com/our-insights/blogs/viewpoints/102nbz0/transparency-obligations-for-ai-generated-content-the-code-of-practice-adequacy/, https://digital-strategy.ec.europa.eu/en/news/commission-publishes-code-practice-marking-and-labelling-ai-generated-content, https://www.jonesday.com/en/insights/2026/06/european-commission-publishes-final-code-of-practice-on-marking-and-labelling-aigenerated-content
- Magnitude: 0.2 · applied: research only (Current understanding)

### R-20261107-1 · 2026-11-07 · Contract clause on publisher AI use; Nebula primary wording; detector spread; watermark coverage
- Summary: Authors Guild model clause restricts publisher AI use (2026-04-22), and intake never asked who the user is. Nebula rule 10.7.1 read directly; the kb's "must be disclosed" came from a secondary report and is not in the rule. Authors Guild detector test shows a large spread between tools. Claude's text marks now cover older models; Bedrock completes 11-10. Prize dispute reportedly settled by drafts and notes, secondary, The Atlantic not confirmed. arXiv 2603.18161: grammar-only LLM edits changed meaning, abstract only, supports Rule 2. Docs MCP preview has comment and suggestion operations; unmarked OAuth clients rejected from 11-11. Tracked-change MCP servers exist (Safe Docx, Adeu, docx-mcp, revisedoc), listings only; the stdlib exporter stays. Word and Docs import of review.docx still unproven. Quiet: KDP help, Sudowrite, Marlowe, Fictionary, ProWritingAid. APODICTIC active, still no ledger.
- Track: subject, tooling, practice, testing
- Sources: https://authorsguild.org/news/use-of-ai-in-publishing-and-new-model-contract-clause, https://nebulas.sfwa.org/about-the-nebulas/nebula-rules/, https://authorsguild.org/news/can-ai-detectors-be-trusted/, https://support.claude.com/en/articles/16266773-how-claude-labels-ai-generated-content, https://theweek.com/culture-life/books/ai-commonwealth-prize-jamir-nazir, https://arxiv.org/abs/2603.18161, https://developers.google.com/workspace/docs/release-notes, https://www.cobalt.legal/news-cases/digital-omnibus-on-ai/, https://github.com/anotherpanacea-eng/apodictic
- Magnitude: 0.4
- Applied: C-20261107-1

### R-20261104-1 · 2026-11-04 · Saller on copyediting: triage, queries, repeated fixes, handover
- Summary: test before a pervasive change (wrong, confusing, ugly in a way that hinders); style negotiable, grammar far less; ask about a pattern before the pass; explain a repeated change once; a repeated fix goes per location since an odd pattern may be deliberate and mass replace breaks words; report uneven coverage and silent changes; an author editing the source can lose changes. Paraphrased, no quotation.
- Track: subject
- Sources: Carol Fisher Saller, The Subversive Copy Editor (U. Chicago Press, 2009, first edition; a 2nd edition exists and was not compared), ch. 1, 2, 3, 4, 6, 7, read by the maintainer, who supplied the paraphrases and chapter citations
- Magnitude: n/a (added source)
- Applied: C-20261104-1 (kb/deliverables.md, kb/line-copy-proof.md, cmd_apply, cleanup)

### R-20261008-5 · 2026-10-08 · Delivery formats (testing track: how output is checked)
- Summary: stdlib tracked-change and comment .docx verified by reading back with pandoc and LibreOffice; pandoc can write tracked changes from spans; CriticMarkup for markdown; Google Docs API SUGGEST mode is new; the Drive connector can upload and convert but not comment.
- Track: testing
- Sources: ../../ai-docs/research/2026-10-08-delivery-formats.md
- Magnitude: n/a (initial)
- Applied: C-20261008-1 (review.docx export, kb/delivery.md)

### R-20261008-4 · 2026-10-08 · Scripts, nonfiction and long manuscripts
- Summary: cinewright-script covers writing; editwright covers notes, coverage and format proofreading. Toulmin, They Say / I Say, The Craft of Research, Borel's fact-checking guide; AP 58th (2026-08-01), APA 7, MLA 9, Chicago 18. Long-manuscript procedure with chapter cards and token budgets.
- Track: subject, practice
- Sources: ../../ai-docs/research/2026-10-08-scripts-nonfiction-books.md
- Magnitude: n/a (initial)
- Applied: C-20261008-1 (kb/scripts.md, kb/nonfiction.md, kb/long-manuscripts.md, `ew.py chunk`)

### R-20261008-3 · 2026-10-08 · Editing tools and public skills
- Summary: survey of ProWritingAid, Grammarly (Superhuman), Sudowrite, Novelcrafter, AutoCrit, Marlowe, Fictionary, Hemingway, Lex, Plottr and public skills (APODICTIC, gerunds, humanizer skills). Ideas taken: provenance that cannot be laundered, an enforced firewall, the KDP line, anchored comments, the genre contract first, countable line reports, short ranked lists.
- Track: tooling, practice
- Sources: ../../ai-docs/research/2026-10-08-tools-survey.md
- Magnitude: n/a (initial)
- Applied: C-20261008-1 (echo rule in apply, severity ranking, stats)

### R-20261008-2 · 2026-10-08 · AI-text provenance: watermarks, detectors, copyright, policies
- Summary: Claude text watermark since 2026-08-14 (only on words Claude chooses); SynthID, textGrain; EU Art. 50; detector false positives; KDP, Authors Guild, Copyright Office, strict magazines and contests. Defaults: 0 AI-written words in fiction, 1% capped at 50 words in nonfiction.
- Track: subject
- Sources: https://www.anthropic.com/news/claude-text-watermark (fetched 2026-10-08), ../../ai-docs/research/2026-10-08-ai-text-provenance.md
- Magnitude: n/a (initial)
- Applied: C-20261008-1 (THRESHOLDS in ew.py, kb/ai-text-rules.md)

### R-20261008-1 · 2026-10-08 · The craft of editing
- Summary: levels of edit and their limits (CIEP, EFA, ACES, Chicago 18), deliverables (letter, queries, style sheet, story bible), fiction and short-story craft lenses with status and criticism, full-manuscript method, checklists per level.
- Track: subject
- Sources: ../../ai-docs/research/2026-10-08-editing-craft.md
- Magnitude: n/a (initial)
- Applied: C-20261008-1 (SKILL.md passes, kb/levels.md, kb/deliverables.md, kb/fiction.md, kb/short-story.md, kb/line-copy-proof.md)

### R-20261218-3 · 2026-12-18 · Epistemic Erosion: A New Error Class Beyond Hallucination in LLM Text Generation
- Summary: When LLMs summarize or rewrite clinical, legal and scientific text, expressed certainty drifts: the commonest distortion is dropping a qualified claim entirely (66%), and surviving claims shift toward more certainty; no model scored above 0.49 on the Epistemic Faithfulness Score, and ROUGE/BERTScore barely track it. For editwright: after any rewrite, diff hedges and qualifiers (may, likely, suggest) source-to-output and flag dropped or strengthened ones.
- Track: subject
- Sources: https://doi.org/10.48448/5bap-w814
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-b1-keepers.json)

### R-20261218-2 · 2026-12-18 · The Limits of Automatic Evaluation of Creativity in Large Language Models
- Summary: Comparing human ratings of human and AI short stories on 11 creativity dimensions, LLM judges systematically preferred AI-written stories and common automatic metrics showed near-zero alignment with humans. For editwright: do not use an LLM judge or automatic metric to score creative quality; keep such verdicts to the human.
- Track: subject
- Sources: https://arxiv.org/abs/2608.23705
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-b1-keepers.json)
