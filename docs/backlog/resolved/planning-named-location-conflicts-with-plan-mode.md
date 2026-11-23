---
priority: low
created: 2026-11-23
where: [shared/skills/planning/SKILL.md]
---

# planning: "write it at the named location" conflicts with plan mode

## Description

`shared/skills/planning/SKILL.md:17` says to apply the same workflow in every interaction mode,
including an agent's plan mode. Step 2 (`SKILL.md:49`) says that when the user named a location, the
plan is written there. In plan mode both agents restrict writes: Codex Plan Mode forbids file edits
(its upstream template allows Markdown inside one proposed plan block), and Claude Code plan mode
allows edits only to its own plan file. A request such as "plan X and save it to docs/plans/x.md"
made in plan mode gets two instructions that cannot both be followed.

Found by Codex while reviewing the Overview / Execution details change to the skill (2026-11-23).
Not observed in a live session; based on the skill text and the Codex template.

## Reasoning

Low: the agent's mode restriction wins anyway, so nothing breaks. The cost is an unclear instruction
that may make the agent improvise, for example by asking or by silently skipping the save.

## Possible fix

- In Step 2, add one line: when the current mode forbids writing to the named location, render the
  plan in the conversation and write it to that location once writes are allowed.
- Add an eval for a named path in plan mode.
