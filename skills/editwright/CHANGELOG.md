# Changelog: editwright

Every change to [SKILL.md](SKILL.md) and its companions, newest first, each with the reason. Reasons cite findings in [RESEARCH.md](RESEARCH.md) (`R-`), lessons in [LEARNINGS.md](LEARNINGS.md) (`L-`), and test runs in [TESTS.md](TESTS.md) (`T-`). State in `evergreen.json`. Protocol: MAINTENANCE.md.

Entry shape: `### C-YYYYMMDD-n · date · one-line summary`, then `because:` (IDs or "user request"), `files:` (file and section), and a sentence on what changed. Cite section headings, not line numbers.

### C-20270102-3 · 2027-01-02 · Slip or choice: a question for a change of tense and a broken-off sentence (0.9.1)
- because: R-20270102-3 (Roy Peter Clark, The Glamour of Grammar); the pages said that fragments are often deliberate and gave no way to tell, and nothing looked for a tense slip
- files: kb/syntax.md (new section), kb/line-copy-proof.md (link), kb/INDEX.md, version fields
- Raise it when the sentences around it go on as before and it does no job; what does a job is not mentioned.

### C-20270102-2 · 2027-01-02 · A page for picture books and early readers, and `stats --young` (0.9.0)
- because: R-20270102-2 (Kathleen T. Horning, From Cover to Cover); the kb judged every story by adult measures, and `stats` lists as repeats what a picture book is built on
- files: kb/young-readers.md (new), kb/INDEX.md, SKILL.md (pointer), scripts/ew.py (`young_pages`, `young_stats`, `stats --young`), tests/test_ew.py, README.md, version fields
- `stats --young` finds the pages (`Page 3`, `Pg. 4`, `Spread 2 (pages 4-5)`, `[page turn]`, `---`), names them by the manuscript's own numbers, leaves notes to the artist out (in brackets, or a line `*Illustration: ...*`), names other labelled lines it counted, and prints words a page, sentences over ten words and words of eight letters or more with their pages, beside the middle values of 2,354 levelled storybooks.

### C-20270102-1 · 2027-01-02 · `stats` counts stock gestures, with what published stories have (0.8.0)
- because: R-20270102-1 (Francine Prose, Reading Like a Writer); the check `stock-beat` had no count to start from, as `stated-emotion` has
- files: scripts/ew.py (`STOCK_GESTURES`, `stock_gestures`, `stats`), tests/test_ew.py, kb/story-checks.md, kb/line-copy-proof.md, kb/fiction.md (two questions: who is told the story, and talk that only carries plot), README.md, version fields
- One more line from `stats`: nods, shrugs, sighs, smiles, pounding hearts and the like in narration, per 1,000 words, with the paragraphs. Two longer wordings of `stock-beat` were tried on two local models and dropped: one model then raised more of the gestures that should stay.

### C-20270101-1 · 2027-01-01 · A page for the opening pages, and a published range for adverbs in `stats` (0.7.0)
- because: R-20270101-1 (Noah Lukeman, The First Five Pages); the kb had five lines on openings and no order to read them in
- files: kb/opening.md (new), kb/INDEX.md, kb/fiction.md, kb/short-story.md, kb/line-copy-proof.md, SKILL.md (pointer), scripts/ew.py (`opening_lists`, `stats`), tests/test_ew.py
- The page reads the first 1,250 words in the order a stranger stops: sentences, talk, people and place, promise. It gives named checks, at most three findings, and a list of signs that published openings show as often as amateur ones, so they are never raised as faults by themselves. `stats` prints one more line for a text of 500 words or more: the -ly rate of the opening beside the published range, and whether it opens with speech. The adverb count of `stats` no longer takes names (Emily, Kelly) or adjectives and nouns in -ly (deadly, butterfly) for adverbs.

### C-20261223-1 · 2026-12-23 · `ew.py --version` and reports name the right version (0.6.3)
- because: the script still said 0.6.1 in 0.6.2, so a report did not show which version wrote it
- files: scripts/ew.py, tests/test_ew.py
- A test now compares the script, the header of SKILL.md and the plugin's manifest. Nothing else changed.

### C-20261212-1 · 2026-12-12 · Fiction KB: Cron scene card, three whys, named failures (0.6.2)
- because: book harvest (Lisa Cron, Story Genius, ch. 8-15)
- files: kb/fiction.md (Stakes and desire)
- Five checkable questions: the scene card (plot job, change, conclusion, next action), three whys in order for a doubtful plot point, the string of equal obstacles, unexplained calm about known danger, and an ending told after the fact.

### C-20261205-1 · 2026-12-05 · Budget counts only read text (0.6.1)
- because: user request (yellow size rows came from scripts and content that never enter the model's context)
- files: scripts/budget.py
- The size budget counts only what an agent reads. The installed-folder KB row is now "readable markdown in skills/, KB" (.md and .txt under skills/, evals and fixtures excluded; green 200, yellow 325, 143 KB today). Raw installed size, tracked repository size and the largest file under skills/ are info rows: printed, never yellow, red only past an accident ceiling (installed 5 MB, repository 20 MB, any file under skills/ 1 MB). No skill content changed.

### C-20261203-4 · 2026-12-03 · Provenance link for changed-fact.md
- because: user request (harvest provenance rule)
- files: kb/changed-fact.md (header)

The provenance line names the harvest ID alla-ripple and links the source folder.

### C-20261203-3 · 2026-12-03 · Release 0.6.0
- because: C-20261203-2
- files: plugin.json, .claude-plugin/plugin.json, scripts/ew.py (VERSION), SKILL.md (metadata.version), evergreen.json (version)
- Version 0.5.0 to 0.6.0. Minor: a new `ripple` command and an optional `action` field.

### C-20261203-2 · 2026-12-03 · Changed-fact ripple pass: rubric, `ew.py ripple`, fix-action checks in suggest
- because: user request (harvest alla-ripple, Apache-2.0 ripple app in Shubhamsaboo/awesome-llm-apps); method unverified against real manuscripts
- files: kb/changed-fact.md (new), kb/INDEX.md, kb/line-copy-proof.md (Continuity pointer), SKILL.md (Step 2), references/suggestion-format.md (`action`), scripts/ew.py (ripple, check_action, no-op change check), tests/test_ew.py (TestRipple)
- When the author revises one fact, `EW ripple <job> --before ... --after ...` lists paragraphs that share a changed term, for the agent to rank conflict or review. Suggest now refuses a change identical to its quote, and checks an optional `action` (replace, delete, keep, query): delete may not carry text, keep and query take no change. The rubric got its own kb file because line-copy-proof.md was at the byte cap; the Continuity line points to it.

### C-20261203-1 · 2026-12-03 · Beta read: no-lookahead simulated readers and a recall test
- because: user request (harvest alla-first-reader, Apache-2.0 first-reader skill in Shubhamsaboo/awesome-llm-apps); method unverified against real readers
- files: kb/beta-read.md (new), kb/INDEX.md, SKILL.md (Step 3, item 1)
- "Beta read this" was a trigger with no method. Fresh-subagent readers now get one passage at a time and log lean in, drift or quit; a skimmer judges first sentences; a recall test shows what landed. Readers never suggest fixes.

### C-20261121-2 · 2026-11-21 · Release 0.5.0
- because: C-20261121-1
- files: plugin.json, .claude-plugin/plugin.json, scripts/ew.py (VERSION), SKILL.md (metadata.version), evergreen.json (version)
- Version 0.4.0 to 0.5.0, tag v0.5.0. Minor: bracketed cuts and new skim, link-count and argument-order checks.

### C-20261121-1 · 2026-11-21 · Bracketed cuts, first-sentence skim, paragraph-link count, argument-order checks
- because: user request (book harvest round 7: Zinsser, *On Writing Well*, ch. 3, 9; Garner, *Legal Writing in Plain English*, sec. 5, 24, 25, 30; Scalia and Garner, *Making Your Case*, sec. 7-12, 19-21); book rules, unverified against readers; the one-third bridge floor is a seminar target
- files: kb/argument.md (new), kb/INDEX.md, kb/nonfiction.md (pointer), SKILL.md (Step 3, item 2), references/suggestion-format.md (`bracket`), scripts/ew.py (bracket items, show --firsts, bridge_lists, stats line), tests/test_ew.py
- A suggestion with `"bracket": true` is a zero-word cut rendered as `[quote]` in review.md and suggestions.md, so the author reads the sentence without it and decides. `EW show --firsts` prints first sentences only for the skim test. `EW stats` prints `bridged openers: N of M` with the unlinked paragraphs (pointing word, connective, or an echo from the last two sentences before). On this repository's README and research notes it read 17-44%, low on list-heavy notes as expected. New kb file for argument order (scattershot, strongest first, objections in the middle, concessions, motive attacks, label drift, weak close, source-by-source facts): nonfiction.md was at the byte cap.
- Dropped: stats counts of qualifiers, modifier pairs, contractions and absolutes (everwrite's job or untested), lead and alarm-clock checks (overlap with the short-story and nonfiction openings), date-litany, whether-issue and drafting-trap queries (legal-only, lexwright's side), dangling-across-sentence (syntax.md covers misattached modifiers), business voice, paragraph-length rule (already "uniform length" in story checks).

### C-20261120-2 · 2026-11-20 · Release 0.4.0
- because: C-20261120-1
- files: plugin.json, .claude-plugin/plugin.json, scripts/ew.py (VERSION), SKILL.md (metadata.version), evergreen.json (version)
- Version 0.3.0 to 0.4.0, tag v0.4.0. Minor: ew.py stats gains clarity and structure lines.

### C-20261120-1 · 2026-11-20 · Clarity, syntax and document-architecture checks; stats clarity and structure lines
- because: user request (book harvest 2026-11-20: Pinker, *The Sense of Style*, 2014; Armstrong and Terrell, *Thinking Like a Writer*, PLI 2009); book rules, unverified against readers; thresholds (four map items, eight to ten sentences per paragraph) are the authors' experience
- files: kb/clarity.md (new), kb/syntax.md (new), kb/structure.md (new), kb/INDEX.md, kb/nonfiction.md (pointer), kb/line-copy-proof.md (Reading ew.py stats), SKILL.md (Step 4, item 2), scripts/ew.py (clarity_lists, structure_lists, cmd_stats), tests/test_ew.py
- Three kb files of things to read for, never auto-fixes: nonfiction word-level clarity (zombie nouns, light verbs, metaconcepts, scare quotes, hedges where a condition belongs, abbreviations, role names), sentence syntax for any genre (agreement, paired markers, pronoun case, garden paths, misattached modifiers, centre-embedding, heavy last, known before new) and document architecture (introductions before blocks of detail, maps of four or fewer, roadsigns, the ways maps fail, default orders, memo, issue statement and email rules). nonfiction.md and line-copy-proof.md were at the 6,000-byte cap, so they carry pointers only.
- `EW stats` gains a `clarity` line (nominalisations per 1000 words, paragraphs dense with them, light verb + noun pairs) and a `structure` line (announced lists of five or more). Measured on five book extracts (27k words, real legal briefs and memos among them) and 316 real repository docs (648k words): nominalisation rate 27.9 against 11.5 per 1000; dense paragraphs 12 and 32, most of a 10-paragraph sample plausible in the books, mixed in notes; light verb pairs 3 hits, 3 true after a following-word filter (16 hits, 9 true before it); lists over four 12 hits, each a real announced list, after a filter for "the last eight points" style counts. Dropped after measurement: announced count against the parts that follow (about 20 distinct hits, all false: nested lists, whole-document headings, questions that are not maps) and abbreviations used before expansion (3,480 hits in the repository docs, nearly all familiar technical terms). Existing stats output is unchanged on the same inputs.

### C-20261119-2 · 2026-11-19 · Release 0.3.0
- because: C-20261119-1
- files: plugin.json, .claude-plugin/plugin.json, scripts/ew.py (VERSION), SKILL.md (metadata.version), evergreen.json (version)
- Version 0.2.3 to 0.3.0, tag v0.3.0. Minor: ew.py stats gains a look block.

### C-20261119-1 · 2026-11-19 · Named story checks; stats look-lists
- because: user request (book round 6: Browne & King, Self-Editing for Fiction Writers; Truby, The Anatomy of Story; Bradbury, Zen in the Art of Writing; Hemingway on Writing; McKee, Story); book rules, unverified against readers; L-004
- files: kb/story-checks.md (new), kb/scripts.md (story checks for coverage), kb/line-copy-proof.md (Reading ew.py stats), kb/INDEX.md, scripts/ew.py (text_stats look block, story-bible template), tests/test_ew.py
- Named developmental and line checks with codes, each a flag and a question, plus a rule that every cut names what it must keep. `EW stats` gains a `look` block: -ing/as openers, paragraphs over half a page and over a page, exclamation marks and named feelings in narration, chapter-length variation. The story bible template asks for backstory. No version bump.

### C-20261118-3 · 2026-11-18 · Release 0.2.3
- because: C-20261117-1, C-20261118-1, C-20261118-2
- files: plugin.json, .claude-plugin/plugin.json, scripts/ew.py (VERSION), SKILL.md (metadata.version), evergreen.json (version)
- Version 0.2.2 to 0.2.3, tag v0.2.3. Patch: kb guidance only since 0.2.2; ew.py unchanged apart from VERSION.

### C-20261118-2 · 2026-11-18 · Nonfiction book checks from Norton, Germano and Hart
- because: user request (book round 21: Norton, Developmental Editing; Germano, From Dissertation to Book, 2nd ed.; Hart, Storycraft); book rules, unverified, no check on our tools behind them
- files: kb/nonfiction.md (Argument check, book level; Fact-check)
- Adds thesis-or-topic labels per chapter with a borrowed-framework flag, a cut menu for over-length books, scholarly-to-book flags, and narrative nonfiction flags (reconstructed scenes, unrecorded dialogue, composites, implied presence, changed names, one-sided sources). Every item is a flag or an option for the author; nothing is drafted for them.

### C-20261118-1 · 2026-11-18 · Conflict-scene lens: tag lines by stress behaviour, flag same-type scenes
- because: user request (book distillation, Patterson and others, Crucial Conversations, 3rd edition); book rule, unverified, no check on our tools behind it
- files: kb/conflict-scenes.md (new), kb/fiction.md (Dialogue), kb/INDEX.md
- Each line in a conflict scene gets one of six stress behaviours or a repair; scenes where every line is one type, or the mix never moves, become author queries. No version bump.

### C-20261117-1 · 2026-11-17 · Fiction questions: proportion, planted rescues, POV count, narrator foreshadowing, payoff ledger
- because: user request (book distillation, Dodd, The Writer's Compass); book rule, unverified, no check on our tools behind any item
- files: kb/fiction.md (POV and psychic distance, Scene and sequel, Stakes and desire, Pacing, Openings, Lenses)
- Five new questions; the backstory point merged into the existing Openings item. A beat-by-beat summary deliverable was not added: the Saunders page-by-page summary already covers it. No version bump.

### C-20261107-2 · 2026-11-07 · Dialogue check: escalating habits and missed refusals
- because: user request (book distillation pre-approved)
- files: kb/fiction.md (Dialogue)
- Adds one query from Tannen, You're the Only One I Can Tell (2017). Applying it to fiction is inference; no version bump.

### C-20261107-1 · 2026-11-07 · Non-author intake question; Nebula wording from the rule; detector and watermark facts
- because: R-20261107-1
- files: SKILL.md (Step 1: intake), kb/ai-text-rules.md, kb/short-story.md (Nebula line)
- Intake asks a non-author about contract limits. The Nebula line now quotes the rule.

### C-20261106-1 · 2026-11-06 · Release 0.2.2: believing pass and two-sides flag
- because: user request (book distillation, Tannen, The Argument Culture)
- files: kb/nonfiction.md (Argument check)
Two argument steps added. Not yet run on a manuscript.

### C-20261105-1 · 2026-11-05 · Release 0.2.1: style flags name their ground
- because: user request (book distillation, Cameron, Verbal Hygiene)
- files: kb/line-copy-proof.md (Before a pervasive or laborious change), SKILL.md (metadata)
- A style flag now says whether it rests on reader harm, a house rule or taste. Not yet run on a manuscript.

### C-20261104-1 · 2026-11-04 · Release 0.2.0: Saller's copyediting practice; apply refuses a changed source
- because: R-20261104-1, user request
- files: kb/deliverables.md (queries, Handover), kb/line-copy-proof.md (Before a pervasive or laborious change, Repeated fixes), kb/long-manuscripts.md, kb/INDEX.md, SKILL.md (Step 4, Step 5, metadata), scripts/ew.py (VERSION, source_drift, cmd_apply, cleanup, cmd_intake, cmd_suggest), ../../tests/test_ew.py, ../../.claude-plugin/plugin.json, ../../plugin.json, evergreen.json
- `apply` refuses when the author's source changed since intake, says per ID whether its quote survives, takes `--against` for a fresh export and `--from-snapshot` on the author's plain words, which the changelog records. A byte-only change passes with a note. Cleanup already logged by type; it now also logs extra blank lines and every em dash it makes, and intake prints the types. The suggest skip key includes `occurrence`, so a repeated fix listed per location in one paragraph is no longer dropped. No word-changing rule was added.

### C-20261008-4 · 2026-10-08 · suggest keeps the valid items; eval cases get 30 turns
- because: L-002, T-20261008-4
- files: scripts/ew.py (cmd_suggest), SKILL.md (Step 3), references/suggestion-format.md, ../../tests/test_ew.py, ../../evals/build_cases.py (max_turns in prompt.md frontmatter)
- `suggest` saves every valid suggestion, lists refused ones by item number and skips items already saved, so a resubmitted file adds only the fixed ones. The Bash eval cases run with 30 turns and 600 seconds (prompt.md frontmatter) instead of the defaults of 10 and 300, and outcome-1's judge criterion says that showing a cut or typo fix made of the author's own words is fine.

### C-20261008-3 · 2026-10-08 · Release 0.1.1
- because: L-001, the wiki run of 2026-10-08 (../../ai-docs/notes/2026-10-08-wiki-run/2026-10-08-github-wiki.md)
- files: ../../.claude-plugin/plugin.json, ../../plugin.json, scripts/ew.py (VERSION), SKILL.md (metadata), evergreen.json, ../../README.md (Privacy), kb/delivery.md
- Version 0.1.1 in the five places AGENTS.md lists. README Privacy lists the full works-store lookup order. kb/delivery.md names suggestions.json as the source of truth.

### C-20261008-2 · 2026-10-08 · Real corrections stop counting as AI-written words; copied runs count; cleaner refusals
- because: L-001 corrections-of-own-words-counted-as-ai, the wiki run of 2026-10-08
- files: scripts/ew.py (IRREGULAR, CONFUSED, is_correction, nearby_words, provenance, echoed_words, cmd_apply changelog, remove_tree, cmd_intake), ../../tests/test_ew.py
- A change between forms of one irregular word (says to said, are to were) or between commonly confused words (road to rode, your to you're) is a correction of the author's word. A one-for-one swap to a content word the author wrote in the same or a neighbouring paragraph (blanks to planks) counts as the author's; a pure addition never does. Author text that copies a run of three or more words from the suggestion now counts the common words in that run as AI-written too. The apply changelog says "the author wrote N new words" for author text. A refused intake (for example a PDF without --text) writes nothing. On the first real story the ledger went from 3 AI-written words, all false, to 0.

### C-20261008-1 · 2026-10-08 · Created as an evergreen unit
- because: user request
- files: SKILL.md, RESEARCH.md, LEARNINGS.md, evergreen.json (skills: also TESTS.md and evals/evals.json)
- Initial version. Tier `moderate`, interval 30d. See R-20261008-1 for the research basis; the first test run, for a skill, is logged in TESTS.md.
