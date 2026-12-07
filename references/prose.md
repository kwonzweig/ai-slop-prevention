# Prose

Prose a person reads: a document, a message, a chat reply, a spec, a commit message, a release note, in-game text, a tooltip. The full catalogue of tells and the rewrite method live in the `humanizer` skill (Wikipedia's "Signs of AI writing", maintained by WikiProject AI Cleanup). When humanizer is installed, use it; this page is the short form for when it is not, and for what humanizer does not cover.

## The tells that justify a rewrite on one sighting

- Not X but Y, including the split form ("This does not mean X. It means Y.") and the clipped tail ("…, no guessing").
- A one-line closer that restates the paragraph ("That is the real win.").
- Staged run-ups ("Let's dive in", "Here's the thing").
- Arguing with nobody ("To be clear", "I'm not saying").
- Forced triads, dashes as the universal connector, bold labels on every bullet, title-case headings, emoji markers.
- Chatbot residue ("I hope this helps", "Would you like…").
- Writing about the document instead of its subject ("this section is organized by…").

## A result holds what was asked for

More detail looks helpful when the writer overlooks the time and effort each detail takes to read and judge. Unrequested updates and minor findings can tire readers and bury a conclusion or a request for action. One user asked for email only when they needed to intervene and kept getting routine review updates.

A list, table or summary that answers a question holds every entry that meets the question, and only those, however few or many that makes it. Before the reply is shown, go through the notes: each finding that meets the question goes in, and each that does not stays in the notes. An entry whose own text says it does not meet the question ("no source list here", "doesn't sell pasta") is this habit: the writer saw the mismatch and kept the entry. When nothing meets the question, say that in one sentence.

Research names it: DeepSearchQA (Google DeepMind, 2026) counts "extraneous answers", agents drifting into adjacent topics after they have the answer, and Padding to k (2026) shows models filling a list toward a count they were shown.

First caught: 2026-11-11. Asked which sources agent stack research uses and which repo holds them, a reply listed a catalog snapshot with the note "no source list here". Five of five fresh runs on the same notes did the same.

## A list goes in a table

When a reply or document lists things that share attributes (options, products, mods, tools, sources, findings, steps with an owner and a date), the default is a table: one row per thing, one column per attribute. A reader compares the things by running down a column and takes in one thing by reading across its row. Written instead as headings, bullets or paragraphs, each item comes with its own facts in its own order, so the reader reads every block and rebuilds the table in their head. The same happens inside a table when a catch-all column ("notes", "비고", "details") holds several facts in sentences: the row no longer reads at a glance, and the noise wears the reader out. The writer saves the work of choosing fields, and the reader pays for it on every row. The owner called this irresponsible and had asked for tables before.

- Each cell holds one short value. A fact worth keeping that does not fit a column gets its own column; one that only a few rows have goes in a short line under the table or stays out.
- The thing's name links to its page in its own cell, not in a source list at the end.
- A comparison, a recommendation, a coverage check and a trade-off are lists too when they have more than one entry.
- Prose around the table carries only what is not a row: the conclusion, and a fact about the whole set.
- The table has to reach the reader as a table. On a phone, the Claude mobile app showed a seven-column markdown table as a stack of cards, one per row, with every cell on its own label line: the field-by-field layout this section rules out. Which markdown tables the app keeps as tables is not known. So a comparison table in a chat reply also goes on an HTML page (an artifact) whose tables scroll sideways with the name column fixed. Check the page at 375 px wide before sending, and give the link and the conclusion in the reply.

First caught: 2026-12-07. Asked to compare Baldur's Gate 3 mods for four purposes, a reply gave tables whose notes column held four or five facts per cell in sentences, kept the links in a source list at the end, and put the coverage check, the trade-off and the recommended set in bullets and paragraphs. The owner called it a non-table that splits each row into fields. The redo put every list in a markdown table with one short value per cell, and his phone screenshot showed the app had turned the seven-column table into one card per mod. The comparison then went on an HTML page with real tables, checked at 375 px.

## What humanizer does not cover and this skill does

- **Interface copy** is not prose. A label, a button, a tooltip, an empty state follow [ui.md](ui.md): one fact, no coaching, no explanation of the control.
- **Templates, report formats, and records written for machines and people at once** (a task-board comment, a log line, a commit): the template opens with its field list, one row per field giving its name and type: an enum with its allowed values, a number, a date or time, a link, or text. The form below it puts one field per labeled line or table cell, in that order, so `Owner: Level Designer` is never folded into a sentence with three other facts. Free text goes only in a field typed text. First caught: 2026-11-11, code-review comment templates written without field types in 10 of 10 runs.
- **Korean**: keep technical names in English (repo, PR, issue, skill) and do not translate them into near-synonyms; the `humanize-korean` skill holds the Korean-specific tells when installed.

## Check before the text is shown

1. Every sentence adds a fact the reader did not have.
2. No tell from the list above survives.
3. Facts that belong in fields are in fields, not in a sentence.
4. Every entry in a list, table or summary meets the question it answers, and every finding that meets it is there.
5. Things listed that share attributes are in a table: one row each, one short value per cell, each name linked in its cell. A comparison table in a chat reply is also on an HTML page that was checked at 375 px.
