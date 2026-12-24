---
name: dev-agent-stack
description: Use when planning, building, debugging, testing, reviewing or shipping code with a coding agent. Routes to Karpathy guidelines, mattpocock/skills, pstack and gstack. Triggers - "grill me", "TDD", "debug", "code review", "spec", "tickety", "pstack", "gstack", "před mergem".
---

# Dev agent stack

Own summary of four third-party sources, read 2026-12-24. Read the upstream skill before relying on details.

| Source | Skills | Read at commit |
| --- | --- | --- |
| github.com/multica-ai/andrej-karpathy-skills (community, not by Karpathy) | 1 | 2c60614 |
| github.com/mattpocock/skills (MIT) | 39 | 688f28b |
| github.com/cursor/plugins, folder pstack (MIT) | see repo | 3f7f415 |
| github.com/garrytan/gstack (MIT) | 77 files incl. variants and test fixtures | 149f572 |

## Default loop
1. Frame: state assumptions and a success check. For a fuzzy plan, interview in rounds: ask every question whose prerequisites are settled, each with a recommended answer. Look facts up yourself; leave decisions to the human.
2. Slice: thin end-to-end tickets with blocking order, each sized for one context window. Wide renames: add new form, migrate, then delete old.
3. Build: smallest diff, only lines the request needs. Agree the public test points first, then one failing test, minimal code, repeat. Expected values come from an independent source, never recomputed by the code's own logic.
4. Debug: first get one command that reproduces the bug. No hypothesis without it. Fix the first place that went wrong, then every copy of that fault. Redact secrets from output.
5. Review: two separate passes, repo standards and spec match. A serious finding needs a run that proves it.
6. Prove: check the real output (run the feature, read the value). "It compiles" does not count.

## Where to go for more
- mattpocock: `grill-me`, `to-spec`, `to-tickets`, `implement`, `tdd`, `diagnosing-bugs`, `code-review`, `codebase-design`, `domain-modeling`, `handoff`, `triage`, `writing-for-agents`. Run `setup-matt-pocock-skills` once per repo.
  `claude plugin install mattpocock-skills@claude-plugins-official`
- pstack: `poteto-mode` (entry), `architect`, `arena`, `swarm`, `interrogate`, `how`, `why`, `blast-radius`, `unslop`, `principle-*`.
  `/plugin marketplace add cursor/plugins` then `/plugin install pstack@cursor-plugins`
- gstack: `office-hours`, `autoplan`, `spec`, `review`, `qa`, `qa-only`, `ship`, `design-review`, `careful`, `guard`, `retro`. Needs Git and Bun.
  `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup`
- Karpathy: already in this repo as `karpathy-coding-guidelines`.

## Pitfalls
- Do not run all packs at once: overlapping names and rules (two `tdd`, two `teach`) compete and fill context.
- pstack's "never block on the human" covers reversible work only. It never replaces approval for deletes, force-push, payments, messages or publishing.
- gstack setup writes hooks into `~/.claude/settings.json` without asking. Skip with `--no-destructive-guard`, `--no-timeline-stop-hook`, `--no-plan-tune-hooks`. Its second-model review sends code to another provider and is on by default.
- gstack's published success rates are the author's own measurements.

## Not read
Only names and short descriptions of most skills. Core skills were read in part (mostly openings). Nothing from these repos was run or installed.
