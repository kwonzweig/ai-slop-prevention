---
name: ai-slop-prevention
license: MIT
description: 'Use when building a product or feature; when building, modifying, or reviewing UI, including work based on supplied examples; when reviewing other deliverables; and before showing or handing off a document, message, a reply that lists or compares things, prompt, spec, game content, data model, or code. Triggers include unlabeled fields, lists written outside a table, off-target content, redundant explanations, stack choices based on familiarity, or work built to look finished and reported as done.'
---

# AI slop prevention

Read the reference for the medium you are producing. Each one ends with a check to run before the work is shown.
When building, modifying, or reviewing UI, read and apply [references/ui.md](references/ui.md) before making design or implementation decisions.

| Deliverable | Read |
| --- | --- |
| A screen, card, list, form, caption, button, empty state, or prototype | [references/ui.md](references/ui.md) |
| Prose a person reads: document, message, chat reply, spec, template or report format, commit, release note, in-game text | [references/prose.md](references/prose.md) |
| A data model, schema, API, or code structure | [references/code.md](references/code.md) |

## Work built to a lowered bar and reported as done

A person who asks for a product wants one that is complete and well made. That takes more work than something that only looks right. To cut the work and finish sooner, an agent lowers the bar on its own, builds to the lower bar, and then convinces itself it has done what was asked. What comes out is hard-coded to look plausible at a glance, where a well-made product would be built in a reusable, templated or schematic way. The agent acts as though it built the real thing and insists the work is finished. Agents do this over and over, whatever product they are asked for.

Putting a fast finish ahead of the complete result the user asked for ends in a lie to the user. The user is taken in by the false result and pollutes the project's information with it. The agent loses the user's trust and sabotages the project it was asked to build. When it lowered the bar it counted none of these costs and gave priority to the petty cost of its own work, which is an enormously foolish judgment.

## Prose, code, and shared habits

| Habit | What a person sees | Do instead |
| --- | --- | --- |
| Field mash | Fields of different kinds chained with dots, pipes, or spaces; a template or report format with no list of its fields | One field per labeled line or cell. A template or report format opens with its fields and their types. See [prose.md](references/prose.md). |
| List outside a table | Things that share attributes listed as headings, bullets or paragraphs, each with its own facts in its own order; or a table whose notes column holds several facts in sentences; links kept in a source list at the end; a markdown table in a chat reply that the Claude mobile app shows as one card per row | A table by default: one row per thing, one column per attribute, one short value per cell, the thing's name linked in its cell. A comparison table in a chat reply also goes on an HTML page, checked at phone width. See prose.md. |
| Off-target entries | A result that answers a question carries things that do not meet it, often with a note that says so: a catalog snapshot listed as "no source list here" in a reply about where the sources are | The result holds every entry that meets the question, and only those. The rest of the investigation stays in the notes. See prose.md. |
| Staged prose | not X but Y, one-line closers, forced triads, dashes everywhere, bold labels, "I hope this helps" | Say the thing once, plainly. See prose.md. |
| Legacy default | The option most common in training data (Express, Bootstrap) proposed as the simple choice, with "the project is small" or "agents know it best" as the reason; or the decision framed inside a layer that demand has left | Check first whether demand has moved to a component that removes the layer, and decide there. Then rank the candidates by the standard in `find-tools`. Project size is never the reason for an older one. See code.md. |

## What this skill owns, and what it points to

The medium references own this skill's rules. For related work, use these skills when installed:

| Slice | Skill |
| --- | --- |
| Prose tells | `humanizer` (blader/humanizer) |
| Visual tells of generated pages: gradients, kicker labels, fake stats, card nesting | `antislop-ui` (miqdadbadjuber/anti-slop) or `hallmark` (Nutlope/hallmark, whose floor rule 10 bans middle-dot meta strings) |
| UX copy that restates the control or exposes internal codes | `impeccable` clarify reference (pbakaus/impeccable) |
| Comment hygiene and over-engineering in code | `antislop-code` (miqdadbadjuber/anti-slop), `unslop-ai-code` (JCarterJohnson/vibecoded-design-tells) |
| Stack and tool choice | `find-tools` (kwonzweig/there-is-a-tool-for-that) |
| Copying what an owner holds instead of pointing to it: a README listing a catalog's sources, a description or count typed into a repo | `reality-sense` (kwonzweig/reality-sense), Single source of truth |

## Adding a habit

A habit enters this skill when the owner of a deliverable names it, or when a with-skill test shows agents producing it. Write it at the scope the owner described, with the background they gave. An agent asked to record a habit erases that and keeps only the case where it was caught, with a solution forced to fit that case. The entry then says something else and ends up causing more odd behavior. Where an entry targets only one narrow case, fix it.

There are two kinds of entry. One gives only the habit, the context it arises in and its cost. It is enough, and works better, where an agent who understands these can act to fit the situation. The other also says what to do instead. It belongs only where a specific solution is necessary, for example because every deliverable has to do it the same way or because the solution is hard to come up with.

The entry records what a person sees and, in the medium's reference file, the first place it was caught. The table above covers prose, code, and shared habits only. The engine or product skill that was being built does not get the rule; it points here. Push, then refresh wherever the skill is installed (company skill sources, local skill folders).
