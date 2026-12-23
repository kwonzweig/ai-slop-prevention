# Data models and code

An agent builds the examples one at a time. Two share a template, a third gets its own code, and a fourth disappears from tests that start with the template's callers. Each example can pass alone. The user discovers the split when the same operation gives different results or a fix reaches only some of them.

## One concept, one owner

Find the peers in the requirements or source model. At each level, ask what must change together. Put that behavior in one place and pass in the differences as data. A shared name or wrapper can still hide a separate implementation per item.

First seen in a game where gathering wood and stone went through different controls and storage rules. Making planks consumes materials, so it needs a separate production rule. All three still share how a balance is displayed.

Use these defaults where the user and existing consumers leave the choice open. Before moving data or callers, show the benefit over using the existing representation.

| Habit | Do instead |
| --- | --- |
| A new type or table per variant (`CharacterRequest`, `SoundRequest`) | One record with a discriminator field (`tab`, `kind`). Single Table Inheritance (Fowler); one Canonical Data Model for every consumer (Hohpe and Woolf). |
| Variants that differ in shape, not only in value (minutes have attendees, call logs have a customer) | Still one record: the discriminator plus one nullable detail block per kind (a JSON column or an optional sub-object keyed by `kind`). Separate detail tables only when someone needs to query inside the block. |
| A second word for a thing that has one (request and ticket, snapshot and screenshot) | A glossary with one term per concept; the others listed under "avoid". |
| A per-variant route (`/sound/requests`) | One route with the discriminator as a filter. |
| An action written again for each screen or kind of thing, or present on only some of them | One definition of the action that every peer screen calls. [ui.md](ui.md#equivalent-screens-built-apart) says which screens are peers. |
| A result, event, or history table before anyone asked | Status and owner fields on the record. A log the owner asked for is not speculative; build it, as one table for every kind. |
| Speculative flexibility: options, plugins, abstractions for a single use | The minimum that solves the task (the `karpathy-guidelines` skill: no abstractions for single-use code, no configurability that was not requested). |
| Comments that narrate the code or the session | Comments that say why, where the code cannot. |

## The legacy default

The second habit is the choice of stack. Asked what to build on, generated work proposes the option that appears most often in its training data (Express for a server, Bootstrap for styling) and calls it the simple choice. The tell is the reason given: "the project is small", "a single user", "agents know it best", "what the CTO asked for". None of these describes the option.

The same habit frames the decision inside a layer the training data has the most examples of: which HTTP framework, Express, Fastify or Hono, when the installs sit on Supabase, Convex and Prisma and the frontend's server functions make a separate API server unnecessary. The tell is the sentence that sets the platforms aside as "a different layer" or "a later decision".

Do instead: check first whether demand has moved to a component that removes the layer, and decide there. Then rank the candidates by the selection standard that the `find-tools` skill (kwonzweig/there-is-a-tool-for-that) owns, and name its numbers for the pick and for the default it displaces. Project size is never the reason for an older one.

First caught: a shared web app template, 2026-11-09. Express (about 3K skill installs) and a 1,965-star personal skill repo were chosen over options with 131K to 478K installs, with "the project is small" as the reason.

## When the brief asks for the habit

Honor a design the user specified. State any material cost in one line. If a previous agent chose separate endpoints, check which consumers rely on them.

Values the brief leaves open (enum members, which id a field holds) are stated as assumptions in the reply, not asked as questions, when the owner is in a hurry.

## Reusing a definition

Reuse an existing definition where it fits. Extend it with a value or field if needed. Before merging similar definitions already in use, check their meanings, consumers and migration costs.

## Check before the change is shown

1. Trace the same operation across peers, including any outside the shared path. Try another valid variant through the model. Does it inherit the behavior without copying code? Check that a genuinely different rule still works.
2. Separate representations serve a verified need.
3. Nothing was added for a case nobody raised.
4. Trace a representative operation for redundant work, even when the output is correct.
5. A reader of the diff can name what each new line is for.
6. Every stack or library choice shows the numbers `find-tools` ranks by, for the pick and for the default it displaced.
7. No choice was made inside a layer that skill demand has left.
