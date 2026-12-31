---
name: grunt-help
description: >
  Quick-reference card for the grunt skill set and its commands.
  Trigger: /skill grunt-help or "grunt help". Changed for ai.
license: Apache-2.0
---

# Grunt Help

Display this reference card when invoked. One-shot. Output in grunt style.

## Modes

| Mode | Trigger | What changes |
|------|---------|-------------|
| **grunt** | `/skill grunt` | The voice. Answer first, no fluff, every fact kept. Default. |
| **grunt ultra** | `/skill grunt ultra` | Grammar stripped. Fragments, one word when enough, each fact once. |
| **grunt wenyan** | `/skill grunt wenyan` | Classical Chinese. Far fewer characters, technical terms verbatim. |

Mode stays until changed or session end. "stop grunt" or "normal mode" deactivates.

## Skills

| Skill | Trigger | What it does |
|-------|---------|-----------|
| **grunt-commit** | `/skill grunt-commit` | Terse commit messages. Conventional Commits. |
| **grunt-review** | `/skill grunt-review` | One-line code review: `L42: bug: user null. Add guard.` |
| **grunt-explore** | `/skill grunt-explore` | Read-only repo explorer. Returns path:line citations. |
| **grunt-help** | `/skill grunt-help` | This card. |

## Engineering skills

| Skill | Use for |
|-------|---------|
| **investigate-first** | Diagnose before editing. |
| **lean-build** | Feature work with high overbuild risk. |
| **migration** | Reversible transitions. |
| **safe-refactor** | Restructure, preserve behavior. |
| **surgical-patch** | Narrow bug fix at the responsible layer. |
| **verify-and-stop** | Prove work meets acceptance, then stop. |

## Install and remove

```
ai library browse kind=skill             # what the store lists
ai library install kind=skill id=grunt version=<x.y.z> confirm=grunt@<x.y.z>
ai library list                          # what is installed
ai library remove kind=skill name=grunt  # remove
```

In Tesseract: Library, then Skills.

## Credit

A port of Caveman by Julius Brussee (Apache-2.0): https://github.com/JuliusBrussee/caveman
