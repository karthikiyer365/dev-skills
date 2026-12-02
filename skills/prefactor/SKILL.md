---
name: prefactor
description: Decompose a system 1:n, one layer per turn: the whole unit at the root, its smallest reusable components at the leaves. Each layer shows a title, the states visible at that layer, a tree, a Keep/NVM node table, a file split, and the merges spotted for the next layer. Trigger on "prefactor", "layer tree", "1:n tree", "break this down layer by layer", "smallest components", "split X into files/modules", "what's reusable across states", or "/prefactor". Works for any repo type (frontend, backend, AI, data, security, mobile).
---

# prefactor

Map one unit (a page, a service, a pipeline, a feature, a whole repo) as a **1:n tree**. 1 = the unit. n = its smallest replicable components, each a 10-20 line function or one visual or config piece. Go down **one layer per turn**. The human approves each layer before you go deeper.

Prose follows caveman rules (terse fragments, arrows for cause). Code refs are always `path:line`.

## Before layer 1: read the whole unit

Read every file in scope, end to end. Then work out:

- **Regions**: every file or line range in scope gets a responsibility label. Done = no line range is left unlabelled.
- **State machine**: the real states the unit moves through (lifecycle, UI mode, request phase, pipeline stage), and the events that move between them. Flags that ride on a state (for example, a tooltip that's showing) are sub-flags, not states.
- **Repeats**: the same build, call or config pattern appearing in 2 or more places, each with its line refs.

For what states and nodes mean in a given repo type, see [Repo types](#repo-types-what-states-and-nodes-mean) at the end.

## Each layer: the output, in this exact order

### 1. Title
`<Unit> Chief Tech Layer <N> - <OneWord>`

The unit is `Page`, `Service`, `Pipeline`, `App` or similar. OneWord is one word that unifies this layer's root. Mark it *proposed*. The human picks the title at every layer, so ask.

### 2. State Machine
An ASCII graph showing only the states that the nodes at **this** layer switch between. States inside a child stay hidden until that child's layer.

### 3. Tree
An ASCII tree: the root plus this layer's children, each labelled in 1-2 words. Draw children only, not grandchildren.

### 4. Node Description
| Decision | Node | Filename | SubFunctions | Consideration |
|---|---|---|---|---|

- **Decision**: `Keep` (becomes a node) or `NVM` (a split you considered and ruled out).
- **Node**: an UPPERCASE name, 1-2 words.
- **Filename**: the target file or module. Use `–` for NVM rows.
- **SubFunctions**: at most 5. Names only. Prefer existing function names; a proposed new name is fine where nothing exists yet.
- **Consideration**: a 2-4 word reason.
- **Sort**: all Keep rows first, then NVM rows. Within each group, sort by weight, heaviest first. Weight = lines of code × how central the node is to the unit's main purpose.
- **NVM rows are mandatory.** Include the real alternatives you ruled out: split by screen or region, split by state, a node too small for this layer, merging with a sibling, a `utils` junk drawer, and keeping everything as one monolith. Add others that fit.

### 5. File Split
A code block mapping each file to the node it holds, plus the origin `path:line` ranges. Add one line naming a lighter option (fewer files) when one exists.

### 6. Merges Spotted for Next Layer
A numbered list only, no table:
`N. **Two-word title**: three-word why`

Include only repeats you can back with line refs: patterns that fold into one 10-20 line function, component or config spread at the next layer.

## After each layer

End the turn with the title question, plus any naming or file-split choice the human must make. Wait for the answer.

## Next layer

The human picks which Keep node or nodes to open. Each one becomes the root and you repeat the 6 sections for it. Apply the merges from the previous layer here.

A node is a **leaf** when any of these holds:
- it is 10-20 lines with a single purpose;
- splitting it further would copy code;
- it is pure config with no repeats.

Mark leaves with `(leaf)` in the tree. The tree is done when every branch ends in a leaf.

## Moving code

Analysis comes first. Move code only after the human approves that layer's file split and names. After each move the unit must still run: check it the way the repo checks things (run the tests, load the page, call the endpoint). Moves happen on the session branch. Commits happen only on the human's trigger.

## Repo types: what states and nodes mean

Pick the row that matches the unit. A repo can mix rows (for example, a full-stack app is frontend + backend). In that case, layer 1 splits along the rows and each later layer uses one row.

| Repo type | Unit word | States are… | Typical layer-1 nodes | Repeats to hunt |
|---|---|---|---|---|
| Frontend / web | Page, App | UI modes, routes, loading/error/empty, animation phases | DATA, VIEW/UI, CONTROLLER, RENDER/ENGINE, MOTION | DOM/JSX builders, style tokens, fetch calls, handlers |
| Mobile | App, Screen | navigation stack, foreground/background, auth, offline | SCREENS, NAV, STORE, API, PLATFORM | list cells, permission flows, theme values |
| Backend / API | Service | request lifecycle (auth → validate → handle → respond), job status | ROUTER, SERVICE, REPO, MODELS, WORKERS | validation, error mapping, query builders, retries |
| AI / LLM dev | Pipeline, Agent | ingest → retrieve → prompt → call → parse → eval, plus retry/fallback | INGEST, CONTEXT, PROMPT, MODEL, EVAL | prompt fragments, schema parsing, token trimming, client setup |
| Data / analytics | Pipeline, Report | extract → stage → transform → model → serve, plus freshness | SOURCES, STAGING, TRANSFORM, METRICS, OUTPUT | joins, date filters, metric formulas, chart config |
| Cybersecurity | Toolkit, Detection | recon → scan → triage → report, or event → rule → alert → response | COLLECT, DETECT, ENRICH, RESPOND, REPORT | parsers, IOC matching, rate limits, output formatters |
| Infra / DevOps | Stack | plan → apply → healthy/degraded, deploy stages | NETWORK, COMPUTE, DATA, CI, OBSERVE | env blocks, IAM snippets, step templates |
| Creative / tools | Tool, Scene | edit modes, playback, export | INPUT, MODEL, RENDER, TIMELINE, EXPORT | easing curves, transforms, asset loaders |

- Aim for 5 Keep nodes per layer. Fewer than 3 → missed a split. More than 7 → some belong to the next layer.
- Weight in data repos can come from query cost or row volume, not only lines of code. In AI repos, from token or latency share.
