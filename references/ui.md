# Screens

Rules for anything a person operates or scans: a screen, a card, a caption, a list, a form, a prototype. Sources are given where a design system or usability study states the rule; the rest is the owner's standing decision for their products.

## Start from the user's requirements

- When the user asks for quality comparable to an example, treat its visual polish and usability as requirements.
- Inspect the example's rendered screens and main user flows; find reusable implementation, styles, and design patterns, then reuse, improve, or adapt them to the requested use.
- Reading source code or borrowing isolated features does not establish that the result meets the example's standard.
- Compare the rendered result and main task flows with the example, and fix gaps in polish or usability.
- The user's requirements take precedence over this document's defaults from the first request; do not make the user repeat them.

### The reference was opened, but its user experience is missing

An agent opens the supplied reference and then works on the part that is easy to
produce, often more records, copy, or assets. It leaves out the reference's
controls, destinations, and ways of showing information. The result looks fuller,
but a person still cannot do the tasks the reference was meant to demonstrate.

First caught in a game that put nearly everything on one play screen. Content
grew while players still had no working paths to upgrades, skills, or options.
Resource types and amounts appeared as undifferentiated text even though the
reference games showed how players could distinguish them at a glance.

Run the relevant task in the reference and in the result, starting where a
person starts. Compare the control, where it leads, what the person can do there,
and how they read the information or see the outcome. Record the corresponding
behavior, any deliberate differences authorized by the user, and gaps or parts
you could not verify. Borrow the pattern that serves the task. A different
layout or representation can meet the same need, and unrelated features or
assets do not belong in the work.

### Asked for a better screen, answered with text

Asked to improve how a screen looks or is organized, an agent adds plain text: a
labeled value per row, a line naming each level, links to other pages. Text is
the cheapest thing to produce, and each line can be checked off because the
value shows and the link opens. The agent then reports the UI as improved. The
person opens the screen and sees the page they complained about with more words
on it. They point at the problem again in more detail, and get more text and
the same report. What they asked for is carried by layout, grouping, size,
position, color and components, and none of those changed. After a few rounds
they cannot tell what the work was and stop believing reports about a screen.

First caught in an editor whose owner asked for a board like a named forum and
a screen hierarchy readable at a glance. Two days of changes came back as rows
of labeled values and text links, each reported as an improvement.

### Default web app references

When no example is supplied, use the references below as the baseline for web apps; for other UI, inspect comparable real products.

- [Paperclip](https://github.com/paperclipai/paperclip): the default reference for data-model organization, interface structure, and interaction flows. Reuse and adapt these to the app's purpose, and refine cosmetic choices with the user through iteration.

## Which screens there are

Agents get the set of screens wrong in two opposite ways: they pack different
tasks onto one screen, and they build the same task differently on each screen.
To tell the two apart, ask what the person is doing. A different task or state
gets a place of its own. The same task on another thing works the same way there.

### Different tasks or states packed onto one screen

Asked for several scenes, steps or modes, an agent draws one screen that holds a
bit of each. That costs less than building every state and the way from one to
the next, and a single capture seems to cover the whole request. A state that was
never built goes unnoticed because nothing opens it by itself. The person can't
open, review or change one state alone, and can't tell which state they are in or
what the next click will do.

First caught in a game whose opening comic and portrait dialogue were merged into
one screen, with no dialogue screen a person could open by itself.

Give tasks or states their own screen or view when the person's goal, the
controls or the way forward differs, or when the person comes back to one without
the other. Keep things together when the person reads one through the other,
compares them, or switches between them all day: a chart and its legend, a list
beside its detail on a wide screen, an expert's console. Splitting those costs the
person as much as packing does.

Name the tasks and states in the request, then open each one in the result the
way a person would reach it.

### Equivalent screens built apart

An agent adds an action to the screen it was shown and stops, or builds each
screen as its own job. Screens where a person does the same job then disagree.
The character list can send a request, while the character's detail page, the
quest list and the resource list can't, or they send it through another form to
another place. Each screen passes when reviewed alone, so nobody sees the gap. A
person who learned the action in one place can't tell whether it is missing,
hidden or not allowed in the next, and every later fix has to be repeated on each
screen.

When a request names an action or a screen, find its peers: the list and the
detail of the same thing, the other kinds of thing handled the same way, and
every other place the same record appears. Put the peers in rows and their
actions in columns, and fill each cell from the running product: whether the
action is there, what it is called, and where the request ends up. Peers share
one name, one control and one path for the same action. Fix the peers the request
covers and tell the user about the others.

A peer may differ when the person's task, their permission or the state of the
thing differs, as with a read-only archive or a list that leaves editing to the
detail. Name that reason. Looking alike isn't enough to make two screens peers,
and a shared component that needs a new option for every screen shows that they
aren't. [code.md](code.md) covers when to merge the code.

## One field, one label, one line

A record field is shown as a label followed by its value, on its own line or in its own cell. Fields of different kinds are never chained into one string with middle dots, pipes, slashes, or spaces.

```
Owner       Level Designer (7c1e0a42)
Requested   2026-10-28 14:02
Snapshot    Version 2
```

Not: `Owner · AI agent · Level Designer · 2026-10-28 14:02 · Snapshot`.

The test: cover the labels and ask whether a stranger can still tell which token is which field. If not, the line is a mash. A short run of same-kind items (three genre tags, two file names, `3 min read · 2 days ago`) may sit on one line, because the reader needs no label to tell them apart; that is the only use of the dot-joined meta line.

Why: Nielsen's heuristics 2 and 6 (words the user knows; information visible rather than recalled). The key/value form is the GOV.UK Design System "Summary list" and Shopify Polaris "Description list". Baymard's spec-sheet study found readers losing the link between a label and its value even when both were present; removing the label makes it worse. Anthropic's frontend-design skill lists "meta strings joined with middle dots" among the tells of generated chrome; Hallmark's floor rule 10 bans them outright; airtaxi/frontend-slop-guard rule 11 shows the Korean case (a list of roles such as design, development and operations joined with middle dots) and asks for layout instead of separators. No design system names this habit; the name used here, field mash, is this skill's own.

A field that holds a person or an agent shows its name: `Level Designer`, `Claude Code`. The kind of worker is not a separate token; it is already in the name. An id goes in parentheses after the name only when the owner asked to see it.

## Metadata nobody uses stays off the screen

A record id, an internal kind, a sequence number, a foreign key: the backend and the agents need them, the person never does. A Reddit reader never sees a post id. So `T-RG-003`, `R-007`, `worker-agent` do not appear on the screen, in a caption, or in a tooltip. Show the thing by its name (`Option 1: wider angle, added signpost`, `Version 2`, the request's own words). The one exception is a value the person will type or paste somewhere else, and then it gets its own labeled row with a copy icon.

Why: the Home Office design system allows "ID" only where users are shown to understand it; the implementation model (Cooper) leaking into the interface is the classic sign of a screen built from the table rather than from the task.

## Collapsed is truncated, expanded is whole

A list of things written by a person (requests, messages, comments) shows each item's text truncated to one line when collapsed and in full when expanded. A separate title line exists only when someone wrote a title; it is never the first sentence copied out of the body, and the body is never repeated under a title that equals it.

## Basic actions are icons

Edit, delete, save, cancel, add, duplicate, and close are icon buttons with the standard glyphs (pencil, trash, check, cross, plus, two overlapping squares, cross). Each carries an accessible name and a tooltip with the same word, so a screen reader and a hovering mouse both get it. Text buttons are for actions that have no standard glyph (Apply changes, Improve it) and for the primary action of a form such as sending a message. One action row is all icons or all text, never a mix; when one action in a row has no glyph, give the row text or move that action out.

A destructive icon asks once, in place, with a short question and the same check and cross icons. It never asks through a browser dialog.

What the design systems say, so the choice is made knowingly: Material 3 uses icon buttons for "common, easily understandable actions" and requires the tooltip to name the action; Atlassian requires a clear name on every icon button and keeps important actions as text; Apple's guidelines allow familiar icons and prefer text where a short label is clearer; NN/g found icon-only controls fail when the icon is not universal. Pencil, trash, and plus are universal. Check and cross for save and cancel are the owner's decision here, kept readable by the accessible name and tooltip.

## Form shows behaviour; words go behind an info icon

No sentence in the interface tells the reader how the interface works. A button's label says what it does; its result is visible when it happens. When an explanation is genuinely needed (an agent's procedure, a rule the person agreed to), it sits behind an info icon and appears on hover, on focus, and on tap, never as running text beside the control. A `title` attribute alone is not enough: touch screens have no hover, so the icon must also open the text as a small popover on tap and close it on the next tap or Escape.

Not: "Suggested prompts. Tap one to send it as a request, with what you have typed added to its fixed sentence." beside a chip. Instead: the chip, and an info icon whose tooltip holds that sentence.

## No permission theatre

A value the person cannot change is shown as text. No lock glyph, no greyed-out control, no helper sentence or tooltip saying who may change it. A control that looks editable must be editable; plain text is what "obviously not editable" looks like.

## Work notes stay in the workspace

Show the data and action results users need for their task. Downloads return the requested files. Use the product's own terms and short, factual copy, including messages generated by scripts. Keep the builder's progress, investigation notes, and implementation log in the workspace.

First caught in a preset dashboard that showed `Runtime 검증 미실행` and `미확인`, echoed `AGENTS.md에 Instruction 본문을 담았습니다.`, and added a JSON report download.

## Status is an icon and a word

A status shows as its glyph followed by its word (`✓ Done`, `○ Open`). Define the glyph for every value once; never leave a state without one for others to invent.

## Names for things, not codes

A proposal has a one-line name written for the person who will choose among proposals. A game has its title. A tab has the label the person chose. Codes (`RG`, `PZ`) exist inside ids and never appear as headings or options.

## Dates say what they are

A timestamp carries its field name (`Requested`, `Edited`, `Captured at`). A bare date on a card is a date of nothing.

## Empty states state the fact

"No requests yet." is complete. The composer below it is the instruction. Coaching sentences ("Write your first request below", "Tap the star in Explore to add one") repeat what the screen already shows.

## Template chrome

The looks that generated pages fall into when nothing was chosen: cream background with a serif display and terracotta accent; near-black with one acid accent; a purple-to-blue gradient hero; Inter or Space Grotesk as the safe face; emoji as section markers; numbered 01/02/03 markers on content that is not a sequence; a card with border, radius, and shadow around every block; everything centered. None of these is wrong when chosen for the subject. All of them are wrong as arrivals.

## Color carries meaning

A screen where every icon, status, and button is the same muted grey reads as unfinished and hides the one thing the person must find: which control does what. Confirm is green, destructive and cancel are red, the selected or primary thing is the accent, status words sit on a tinted pill. A grey check next to a grey cross in a delete confirmation is the failure case.

## Text does not float

Every block of text and every group of controls sits inside a visible container: a card, a panel, a boxed caption. A reader must be able to tell where one thing ends and the next begins without reading. Captions under an image, the action row for a proposal, the metadata of a post, the reply under a request: each gets its own border or surface. Floating lines of text between unrelated elements are the generated look at its most recognizable.

## Check before the screen is shown

Read it as a stranger who knows the domain but not this app.

1. Every value has a label or an unmistakable form. A count without names ("2 files") is a value and needs no list.
2. No line holds two fields of different kinds.
3. No id, kind, or sequence number is on the screen at all.
4. Edit, delete, save, cancel, add are icons with names and tooltips.
5. No sentence explains the interface; explanations live behind an info icon.
6. Nothing looks editable that is not, and nothing says "you cannot".
7. Every status value has its glyph and word.
8. Each empty state is one factual sentence.
9. No text appears twice on one card.
10. Confirm, destructive, selected, and status each have their color, checked against the reference.
11. No text or control group floats outside a visible container.
12. Name the user task that each field, status, and download supports.
13. For a request about how the screen looks or is organized, put each sentence of the request beside a capture of the screen after the change and name what on the screen answers it. Compare that capture with one from before the change. If a sentence has nothing on the screen that answers it, or only text and links differ between the two captures, the request is still open, and the report says so.
14. Open each requested task and state as a user would. Where users leave and return, verify which drafts and selections persist or reset for each user.
15. Compare each action across the screens that are peers. A missing or different one has a reason in the person's task, permission or the thing's state.
