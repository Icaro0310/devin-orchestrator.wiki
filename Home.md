# devin-orchestrator

Background-worker fan-out policy for Devin Desktop: a skill/rule plus a deterministic planner. Devin executes the approved worker plan — caps enforced.

## Why it exists

Fan-out without a plan burns quota and collides on files. The planner produces a deterministic worker plan with limits; Devin executes only what was approved.

## Install

```bash
pipx install devin-orchestrator
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-orchestrator plan` | produce the deterministic worker plan |

## What it touches

**Reads:** task decomposition inputs.
**Writes:** plan output for Devin to execute.

## Limitations

- The planner proposes; Devin executes. Worker caps are enforced deterministically.
- Free-model quota awareness is a design constraint, not optional.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
