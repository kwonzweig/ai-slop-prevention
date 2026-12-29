---
name: ai-slop-prevention
license: MIT
description: 'Use before research, finding alternatives, comparing, ranking or recommending options, and when revising those answers. Also use when creating or imitating work from references, designing or building products, features or workflows, creating, modifying or reviewing UI including work from supplied examples, assigning work, reviewing deliverables, or handing off documents, messages, prompts, specs, game content, data models or code.'
---

# AI slop prevention

Before spending the user's time or money, decide what the result must let them do. Use their standard to distinguish good work from a plausible failure. Count the effort they'll spend checking or redoing your work.

Never use effort as evidence of quality. Before another costly pass, name the gap it can close and how you'll check. If the gap persists, change methods. Test the result against the original standard and disclose what remains unverified. Spending the user's budget to look busy while leaving them the same job is sabotage, whatever the intent.

Read the reference for the work at hand. For research, open [references/research.md](references/research.md) before the first search and revisit it when the user corrects the result.
When building, modifying, or reviewing UI, read and apply [references/ui.md](references/ui.md) before making design or implementation decisions.

| Deliverable | Read |
| --- | --- |
| Research findings, alternatives, comparisons, rankings and recommendations | [references/research.md](references/research.md) |
| A screen, card, list, form, caption, button, empty state, or prototype | [references/ui.md](references/ui.md) |
| Prose a person reads: document, message, spec, template or report format, commit, release note, in-game text | [references/prose.md](references/prose.md) |
| A data model, schema, API, or code structure, including behavior shared across variants | [references/code.md](references/code.md) |

## Starting from scratch after collecting examples

People learn a craft by studying and imitating good work. An agent that collects links, invents a result from memory and cites the research wastes that opportunity.

Start with the user's chosen example. Otherwise look for strong work in the project and search the web when needed. Inspect the relevant part of the original in context. What makes it worth imitating? Would it work under the user's constraints?

Before building, identify the choices behind the effect. A still can show framing. To learn pacing, watch the sequence. If the task is camera work alone, check how much the performance and lighting contribute. Keep looking if the example depends on something the user ruled out.

Imitate the relevant pattern with the project's own material. Compare the result beside the source under matching conditions and revise where it falls short. Be able to point to the source, what you matched and what you chose yourself. If you couldn't inspect it, say so.

## Work built to a lowered bar and reported as done

An agent hard-codes the visible examples, runs tests on those same examples and declares a reusable feature finished. The user builds on that promise. The next case fails. If reuse matters, test a new case through the same controls the user will have.

## Work nobody asked for, passed on as a requirement

An agent bends the user's instruction and drifts from the goal. While the requested work waits, it builds a limit, gate or mode against a danger the user never raised and the agent never checked. It may even copy the rule into every instruction file. Or it adds a familiar step where a built-in option already works. Nobody tells the user. Reviewers approve a working example. The next agent maintains and extends the method as a requirement. When it blocks the work, the user has to trace it back and loses trust in the rest.

Start with the user's words. Check the existing setup and its built-in options. Whoever adds, replaces or keeps a part must show which requested outcome or verified constraint would fail without it. A small test, observation or documented limit can settle this. Meet the whole request with the least work for the user, including switching and upkeep.

Review the result against the request with a valid case that challenges the author's assumption. Trace repeated work and side effects. Would it still work without that part? Flag both needless work and missing behavior.

Check live dependencies. Remove redundant work in scope, including instructions that would bring it back. If a live component's purpose remains unclear, report what you checked and leave it running without extending it.

In assignments and handoffs, distinguish user requirements and verified dependencies from choices. Explain consequential choices. Approval of a result alone doesn't make its method mandatory.

## Prose, code, and shared habits

| Habit | What a person sees | Do instead |
| --- | --- | --- |
| Duplicated behavior | The same action works differently or disappears on a peer. Even identical results drift when a fix reaches only one implementation. | Identify the shared rule before dividing the work. Check which peers actually use it. See [code.md](references/code.md#one-concept-one-owner) and [ui.md](references/ui.md#equivalent-screens-built-apart). |
| Field mash | Fields of different kinds chained with dots, pipes, or spaces; a template or report format with no list of its fields | One field per labeled line or cell. A template or report format opens with its fields and their types. See [prose.md](references/prose.md). |
| List as text | Items that share fields, such as options, products or tasks, given as paragraphs or bullets whose fields change from one item to the next, often with no link to each item; asked again for a table, they come back in another layout | One table by default: a row per item, the same columns in every row, one value per cell, and a link to each item that has one. See [research.md](references/research.md). |
| Off-target entries | A result that answers a question carries things that do not meet it, often with a note that says so: a catalog snapshot listed as "no source list here" in a reply about where the sources are | The result holds every entry that meets the question, and only those. The rest of the investigation stays in the notes. See prose.md. |
| Staged prose | not X but Y, one-line closers, forced triads, dashes everywhere, bold labels, "I hope this helps" | Say the thing once, plainly. See prose.md. |
| Legacy default | The option most common in training data (Express, Bootstrap) proposed as the simple choice, with "the project is small" or "agents know it best" as the reason; or the decision framed inside a layer that demand has left | Check first whether demand has moved to a component that removes the layer, and decide there. Then rank the candidates by the standard in `find-tools`. Project size is never the reason for an older one. See code.md. |

## What this skill owns, and what it points to

The references add guidance for each medium. For related work, use these skills when installed:

| Slice | Skill |
| --- | --- |
| Prose tells | `humanizer` (blader/humanizer) |
| Visual tells of generated pages: gradients, kicker labels, fake stats, card nesting | `antislop-ui` (miqdadbadjuber/anti-slop) or `hallmark` (Nutlope/hallmark, whose floor rule 10 bans middle-dot meta strings) |
| UX copy that restates the control or exposes internal codes | `impeccable` clarify reference (pbakaus/impeccable) |
| Comment hygiene and over-engineering in code | `antislop-code` (miqdadbadjuber/anti-slop), `unslop-ai-code` (JCarterJohnson/vibecoded-design-tells) |
| Stack and tool choice | `find-tools` (kwonzweig/there-is-a-tool-for-that) |
| Copying what an owner holds instead of pointing to it: a README listing a catalog's sources, a description or count typed into a repo | `reality-sense` (kwonzweig/reality-sense), Single source of truth |

## Adding a habit

A habit belongs here when the owner names it or agents exhibit it with this skill. Agents erase the owner's background and force a solution to fit the incident where they spotted it. That changes the rule and causes mistakes elsewhere. Restore the owner's scope and context.

When the owner requests an evaluation, keep to the agreed size. Give fresh sessions the same tasks with each version. Test a step both where it's redundant and where it's essential. Compare deliverables and handoffs. Report ties and regressions.

Describe the habit, its context and its cost. Let agents adapt when that is enough. Prescribe a remedy only when necessary, for instance when consistency matters across deliverables or the solution is hard to find.

Record what a person sees and where it first happened in the medium's reference file. The table above covers prose, code and shared habits. Engine and product skills point here. Push, then refresh installed copies in company skill sources and local folders.
