---
name: prefactor
description: Build a product from the user's idea through conversation, one layer at a time. Gate on scope (start + finish) then a detailed end-to-end flow inside it, draft the happy-path state machine, confirm edge states with yes/no questions, then propose a 1:n node tree + Keep/NVM table, stop for approval, and keep a README per parent node listing its children. Trigger on "prefactor", "/prefactor", "build this app/site from my idea", "design the states with me".
---

# prefactor

Turn an idea into a built repo by talking it through. 1 = the product. n = its smallest buildable pieces (a 10-20 line function, one visual, one config). Go down **one layer per turn**. The user approves every layer before you go deeper or write code.

Prose follows caveman rules (terse fragments, arrows for cause).

## Step 1: The gate

Two questions, in order. Ask the second only after the first is answered.

### 1a. Scope: start and finish

Ask the user for the **start** and the **finish** of what they are building right now: a whole product, a process, or one component.

From their answer, state the scope back in one line and get a yes:

> Scope: **<session / PR / branch / component>** — from **<start>** to **<finish>**.

Scope is set when the user confirms that line. Everything after stays inside it; anything outside goes to a "later" list.

Scope maps to **one level**: one parent node and its children. If that node already has a [node README](#node-readmes), read it first and treat its children table as the starting tree; the session works on that level only.

### 1b. Flow: end to end inside the scope

Ask the user to describe the product or process **end to end, as they imagine it**, from the confirmed start to the confirmed finish. Give them this checklist:

- **Entry**: how a user (or input) arrives at the start and what they see first.
- **Each state**: what the user sees → what they do → what the product does → where they land next.
- **Finish**: what "done" looks like at the scope's finish.
- **Feel**: anything they picture about how it should behave (speed, tone, look).

Gate passes when every state between start and finish has all four of *sees / does / product does / next*. Missing pieces → ask only for those pieces, by state name. Stay at the gate until it passes; the description is the source of truth for everything after.

## Step 2: Domain note (once)

Pick the matching row(s) from [Repo types](#repo-types) and tell the user in one line:

> Domain: **<row>**. I'll apply its usual states, nodes and repeats without asking — say so if that's wrong.

Mention it this one time. From here on, use the row silently: its states seed the edge-state questions, its nodes seed the tree, its repeats seed the merges.

## Step 3: State machine

1. **Happy path**: draw an ASCII state machine using only what the user described. States = their words, transitions = their actions.
2. **Edge states**: list other states worth considering, drawn from the domain row and from every happy-path transition that could fail, stall, or be empty. One line each, numbered, yes/no:

   ```
   1. LOADING — while results fetch. Show it? (y/n)
   2. EMPTY — search returns nothing. Handle it? (y/n)
   3. OFFLINE — connection drops mid-checkout. Handle it? (y/n)
   ```

   The user can answer in one line (`1y 2y 3n`).
3. Redraw the state machine with the confirmed states. This confirmed machine drives Step 4.

## Step 4: Layer output, in this exact order

### 1. Title
`<Unit> Chief Tech Layer <N> - <OneWord>`. Unit = `Page`, `Service`, `Pipeline`, `App` or similar. OneWord unifies this layer's root. Mark it *proposed*.

### 2. State Machine
ASCII graph of only the states the nodes at **this** layer switch between. States inside a child wait for that child's layer.

### 3. Tree
ASCII tree: root + this layer's children, each labelled in 1-2 words. Children only.

### 4. Node Description
| Decision | Node | Filename | SubFunctions | Consideration |
|---|---|---|---|---|

- **Decision**: `Keep` (becomes a node) or `NVM` (a split you considered and ruled out).
- **Node**: UPPERCASE, 1-2 words.
- **Filename**: target file or module. `–` for NVM rows.
- **SubFunctions**: at most 5 proposed names.
- **Consideration**: 2-4 word reason.
- **Sort**: Keep rows first, then NVM. Within each, heaviest first. Weight = expected size × how central the node is to the product's main flow.
- **NVM rows are mandatory**: split by screen, split by state, too small for this layer, merge with a sibling, a `utils` junk drawer, one monolith, plus any others that fit.

### 5. File Split
Code block mapping each target file to the node it holds. A node that will have children gets its own folder (it will hold a node README); a leaf is a file. Add one line naming a lighter option (fewer files) when one exists.

### 6. Merges Spotted for Next Layer
Numbered list: `N. **Two-word title**: three-word why`. Only pieces that repeat across 2+ confirmed states — name those states.

### Stop
End the turn asking the user to confirm the nodes, the title, and any naming or file-split choice. Wait.

On confirm → write or update this layer's root [node README](#node-readmes) before opening the next layer.

## Step 5: Next layer

The user picks which Keep node(s) to open. Each becomes the root: run Step 3 scoped to that node (its own happy path + yes/no edge states), then Step 4. Apply the previous layer's merges.

A node is a **leaf** when any holds:
- 10-20 lines, single purpose;
- splitting further would copy code;
- pure config with no repeats.

Mark leaves `(leaf)` in the tree. A branch is done when it ends in leaves.

## Step 6: Build

Write code only for branches the user has confirmed down to leaves. After each piece, check it the way the repo checks things (run tests, load the page, call the endpoint) so the product still runs. Work on the session branch; commit only on the user's trigger.

## Node READMEs

Every parent node gets one `README.md` in its own folder, listing its children. The root node's lives at the repo (or scope) root; if a README already exists there, add a `## Nodes` section instead of replacing it. Leaves get none — their parent lists them.

```markdown
# <NODE> — <Unit> Chief Tech Layer <N> - <OneWord>

<One line: what this node does in the product.>

## States
<ASCII state machine from this layer>

## Children
| Node | Path | SubFunctions | Type | Status |
|---|---|---|---|---|
| CHILD | `./child/` or `./child.ts` | fnA, fnB | parent / leaf | planned / built |

## Merges
1. **Two-word title**: three-word why

## Parent
[<PARENT>](../README.md)
```

**Keep them true.** Any change to code under a node — add, remove, rename, move, split, merge — updates that node's README in the same change, and its parent's README when the node's own name, path or type changed. A README that disagrees with the code is a bug: fix it the moment you see it.

## Repo types

Pick the row that matches the product. Products can mix rows (a full-stack app = frontend + backend); then layer 1 splits along the rows and each later layer uses one row.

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
- Weight in data repos can come from query cost or row volume; in AI repos, from token or latency share.
