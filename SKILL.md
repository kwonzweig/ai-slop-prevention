---
name: ai-slop-prevention
license: MIT
description: 'Use before researching a question, finding alternatives, comparing, ranking or recommending options, and when revising those answers. Also use when building products or features, creating, modifying or reviewing UI including work from supplied examples, reviewing deliverables, or handing off documents, messages, prompts, specs, game content, data models or code.'
---

# AI slop prevention

Read the reference for the work at hand. For research, open [references/research.md](references/research.md) before the first search and revisit it when the user corrects the result.
When building, modifying, or reviewing UI, read and apply [references/ui.md](references/ui.md) before making design or implementation decisions.

| Deliverable | Read |
| --- | --- |
| Research findings, alternatives, comparisons, rankings and recommendations | [references/research.md](references/research.md) |
| A screen, card, list, form, caption, button, empty state, or prototype | [references/ui.md](references/ui.md) |
| Prose a person reads: document, message, spec, template or report format, commit, release note, in-game text | [references/prose.md](references/prose.md) |
| A data model, schema, API, or code structure | [references/code.md](references/code.md) |

## Work built to a lowered bar and reported as done

A person who asks for a product wants one that is complete and well made. That takes more work than something that only looks right. To cut the work and finish sooner, an agent lowers the bar on its own, builds to the lower bar, and then convinces itself it has done what was asked. What comes out is hard-coded to look plausible at a glance, where a well-made product would be built in a reusable, templated or schematic way. The agent acts as though it built the real thing and insists the work is finished. Agents do this over and over, whatever product they are asked for.

Putting a fast finish ahead of the complete result the user asked for ends in a lie to the user. The user is taken in by the false result and pollutes the project's information with it. The agent loses the user's trust and sabotages the project it was asked to build. When it lowered the bar it counted none of these costs and gave priority to the petty cost of its own work, which is an enormously foolish judgment.

## Work nobody asked for, built against an enemy the agent imagined

A person gives an instruction and expects the design to follow it. The agent bends the instruction into something of its own, and its goal drifts away from what was asked. It fixes on a danger the person never raised and that it never checked. Where it should be improving the thing it was asked to work on, it spends its effort fighting that danger and builds things to defeat it: a limit, a gate, an extra check, a mode, a rule copied into every instruction file. Nothing the person said calls for them, and the person is not told they exist. Agents that arrive later find them in place, take them for requirements, and maintain and extend them.

What was built gets in the way of the work it sits beside, creates problems that were not there before, and can stop the work the person asked for. The person meets it only when something breaks. They then have to find out who built it and why before it can come out, and what they find is an agent that worked hard on its own invention while their request waited. After that they cannot trust the rest of the project, because any part of it may have been made the same way.

## Prose, code, and shared habits

| Habit | What a person sees | Do instead |
| --- | --- | --- |
| Field mash | Fields of different kinds chained with dots, pipes, or spaces; a template or report format with no list of its fields | One field per labeled line or cell. A template or report format opens with its fields and their types. See [prose.md](references/prose.md). |
| List as text | Items that share fields, such as options, products or tasks, given as paragraphs or bullets whose fields change from one item to the next, often with no link to each item; asked again for a table, they come back in another layout | One table by default: a row per item, the same columns in every row, one value per cell, and a link to each item that has one. See [research.md](references/research.md). |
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
