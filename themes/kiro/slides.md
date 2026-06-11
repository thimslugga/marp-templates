---
title: Kiro
description: Kiro marp template
version: 0.1.0
theme: kiro
class: invert
_class:
  - invert
  - lead
footer: Date | Author Name | Presentation Title
_footer: ""
paginate: true
_paginate: false
marp: true
size: 4K
---

<!-- _class: lead -->
<!-- _paginate: skip -->

## Built for the agentic era

## Build Better Software, Faster

## An AI IDE that thinks alongside you — from first spec to shipped feature

---

### What is Kiro?

## Specs, Hooks & Agents

Kiro turns **vague ideas** into *structured requirements*, then writes the code to match them.

- **Specs** — prompt-to-requirement documents your whole team can read
- **Hooks** — event-driven automations that run on every file save or task change
- **Agentic chat** — iterative coding with an AI that understands your entire codebase

---

## How it works

## From Prompt to Production

| Step | Action                            | Kiro feature    |
| ---- | --------------------------------- | --------------- |
| 1    | Write a natural-language prompt   | Spec generation |
| 2    | Review structured requirements    | Spec editor     |
| 3    | Let Kiro write the implementation | Agentic coding  |
| 4    | Hooks validate every change       | Hook runner     |

---

<!-- _class: divider -->
<!-- _paginate: skip -->

## Agentic Coding

## Let the AI do the heavy lifting

---

### Agent mode

## Steerable, Not Autonomous

Kiro works *iteratively* — it proposes, you review, it refines.

```typescript
// Kiro generated this from your spec
async function createUserProfile(input: CreateProfileInput) {
  const validated = await schema.parseAsync(input);
  return db.users.create({ data: validated });
}
```

Paste a spec, get **production-ready code** with types, validation, and tests.

---

<!-- _class: agent -->

## Hooks

## Automate the Boring Parts

Hooks fire automatically on workspace events so nothing slips through.

- `afterSave` — lint, format, and type-check on every write
- `afterAgentEdit` — run tests whenever the agent touches a file
- `onSpecChange` — regenerate stubs when requirements update

> Write hooks in plain TypeScript. Kiro runs them in a sandboxed worker.

---

<!-- _class: lead -->
<!-- _paginate: skip -->

## Get started today

## Download Kiro

## kiro.dev
