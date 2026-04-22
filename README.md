# Deterministic Reflection Agent — Submission

## Quick Start (Part B)

Open `agent/index.html` in any modern browser. No server, no dependencies, no API keys.

The agent loads the tree data embedded in the HTML file (identical to the JSON in `/tree/`). A production version would `fetch('/tree/reflection-tree.json')` at runtime.

---

## Repository Structure

```
/tree/
  reflection-tree.json     ← Part A: full tree data (40 nodes)
  tree-diagram.md          ← Part A: Mermaid diagram + node count table

/agent/
  index.html               ← Part B: standalone web agent (pure HTML/JS)

/transcripts/
  persona-1-transcript.md  ← Priya: Stormy/Waited/Recognition/Own head
  persona-2-transcript.md  ← Marcus: Unpredictable/Kept moving/Helped/Colleague

write-up.md                ← Part A: design rationale (2 pages)
README.md                  ← This file
```

---

## How to Read the Tree

The tree is in `tree/reflection-tree.json`. Each node has:

| Field | Description |
|-------|-------------|
| `id` | Unique identifier |
| `parentId` | Structural parent (builds tree hierarchy) |
| `type` | `start` `question` `decision` `reflection` `bridge` `summary` `end` |
| `text` | What the employee sees. `{A1_OPEN.answer}` interpolates earlier answers |
| `options` | For questions: pipe-separated choices. For decisions: routing rules |
| `target` | Explicit jump target (used by bridges and reflections with cross-branch targets) |
| `signal` | State to record: `axis1:internal`, `axis2:entitlement`, etc. |

### Decision node routing syntax

```
answer=Option A text|Option B text:TARGET_NODE_ID;answer=Option C:OTHER_TARGET;answer=*:WILDCARD_TARGET
```

Rules are evaluated left-to-right. `answer=*` is a wildcard fallback.

### Signal accumulation

Each signal increments a tally:
```
axis1.internal, axis1.external
axis2.contribution, axis2.entitlement  
axis3.altrocentric, axis3.selfcentric
```

`dominant(axis)` returns whichever pole has the higher tally (ties go to the first key). The summary node uses `{axis1.dominant}` etc. to interpolate the appropriate template.

---

## Node Count

| Type | Count |
|------|-------|
| start | 1 |
| question | 10 |
| decision | 13 |
| reflection | 12 |
| bridge | 2 |
| summary | 1 |
| end | 1 |
| **Total** | **40** |

---

## No LLM at Runtime

The agent makes zero external calls during a session. All branching is table lookups. All reflection text is pre-authored. The only "intelligence" is the structure — which was designed with LLM assistance during the authoring phase, not the execution phase.
