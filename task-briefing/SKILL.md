---
name: task-briefing
description: Turns a rough request into a task brief for an AI agent (goal, definition of done, inputs, stop rules, verification). Use when asked to delegate a long or multi-step task, write a prompt or brief, or when the user says "zadej úkol", "sepiš zadání", "udělej z toho prompt".
---

# Task briefing

## Setup
None. Works in any Claude surface.

## Workflow
1. Restate the outcome in one sentence.
2. Fill the brief. Infer what you safely can; ask only what changes the result.

```
Goal: <outcome and why it matters>
Done means: <checkable criteria>
Inputs / constraints: <files, links, budget, deadline, limits>
Autonomy: proceed on reversible steps; stop before anything destructive,
irreversible, paid, or sent to other people.
Report: result first, then what was verified, what was not, what is needed from me.
```

3. For high-stakes work, have a fresh agent check the output against "Done means", requirement by requirement, with evidence. Fix and re-check.
4. For recurring work, keep a notes file: one lesson per entry, delete wrong ones.

## Where context belongs
- Always true for one domain: Project instructions (keep them short, no contradictions).
- Repeated procedure: a skill.
- Changing external data: a connector.

## Rules / pitfalls
- Give the reason behind a request, not only the request.
- Say what to do; do not over-script the steps.
- Ask for a summary of what was done, not for hidden reasoning.
- Skip gimmicks such as promising the model a tip.

## Output format
The filled brief in one code block, in the user's language, followed by at most one open question.

## Source and limits
Paraphrased from the public "Claude Mastery Guide" (God of Prompt), read 2026-12-24. Its model comparisons and prices are dated and were left out. Claims were not independently tested.
Not read: mini-course subpages, glossary, general mega-prompts, free resources, the Opus 4.8 prompt list.
