---
title: Books for young readers
kind: kb
checked: 2027-01-02
summary: Read when the piece is a picture book, an easy reader, or a first chapter book.
---
# Books for young readers

After Kathleen T. Horning, *From Cover to Cover* (2nd ed.), ch. 5 and 6: book rules, unverified, unless a line gives our own count.

## First: which kind
| Kind | Who reads | Judge it by |
|---|---|---|
| Picture book | an adult, aloud | the ear, the page turn, what the picture tells |
| Easy reader | a child of about 5 to 8, alone | words, sentences, lines on the page |
| First chapter book | a child of about 7 to 9, alone | the episode in each chapter, the jumps between chapters |

Say the kind in the letter. Ask for the age when the author has not given it.

## Counts
`EW stats FILE --young` counts page by page. Run it on the author's own file (it only reads), or on a job taken in with `--keep-lines`: plain intake joins short lines. It knows lines such as `Page 3`, `Spread 2`, `[page turn]` or `---`, and leaves notes to the artist out: text in square brackets, and lines that begin with a label such as `Illustration:` or `Art note:`. It prints other labels it met (`Mood:`, `Word count:`); take such lines out of a copy before you trust the numbers. A spread counts as one page.

Middle values by the level the publisher gave:
| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| African Storybook, 2,354 books: words a page | 8 | 13 | 26 | 38 | 55 |
| the same: words a sentence | 6 | 8 | 10 | 10 | 11 |
| Pratham Books, 154 books: words a page | 14 | 31 | 70 | 141 | |
| the same: words a sentence | 6 | 7 | 11 | 9 | |

Both publishers begin at 6 words a sentence; what fits on a page is each one's own choice. So use the sentence count for "is this easy enough", and the market's own guideline for the page (R-20270102-2).

Commas are not a sign of their own. On 3,543 passages ranked by teachers, commas and clause words added nothing once sentence and word length were known; the share of words of eight letters or more did.

## Picture book: questions
- Read it aloud. Where does the voice trip, or run out of breath?
- Does every page move the story or the mood?
- Does something wait behind the page turn: an answer, a surprise, the other half of a sentence?
- Which page is so long that a child wants to turn early? Look at the fullest page in the counts.
- Do words and picture each tell a part? Ask the author what the picture shows before you call a gap a fault.

## Easy reader: questions
- Are place and people clear in the first two pages, in the easiest words of the book?
- A long or rare word: does the picture show it, or can the child skip it? A short word a child never says ("cusp") is hard too.
- Does something happen on every spread?
- Does each new sentence start on a new line, and does the line break fall where a voice pauses?

## First chapter book: questions
- Can each chapter be told in one short sentence? If not, it holds two episodes.
- Is every jump in time or place between chapters, and does the first line say so ("The next morning...")? A jump inside a chapter loses this reader.
- Two or three main characters. Who could go?

## Last step, after the notes are written: strike
Go through your notes again one by one, as a step of its own. Delete each note that calls a repeat a fault: it asks to vary, reword, replace or cut a line or frame that comes back, or offers another word for a repeated one. A child joins in on that line, and it makes the next new thing safe. Every other note stays.

Short sentences, plain words and "said" every time are the craft too. Where feeling or description seems to be missing, ask the author what the picture on that page shows.

`EW stats` without `--young` lists the repeats of such a book. They are not findings.

Related: [levels.md](levels.md), [fiction.md](fiction.md), [line-copy-proof.md](line-copy-proof.md)
