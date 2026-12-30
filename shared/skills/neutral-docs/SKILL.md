---
name: neutral-docs
description: >-
  Write self-contained project documentation in a neutral voice. Use whenever drafting or
  editing README files, AGENTS.md, CLAUDE.md, SKILL.md, technical guides, API references,
  architecture and decision records, specifications, implementation plans, backlog entries,
  or other project docs, including small updates during a coding task.
---

# Neutral project documentation

Write for a reader who has access to the project but has never seen the conversation.
Apply this skill to the documentation itself, including drafts in chat. Ordinary replies,
personal correspondence, commit messages, and code comments are outside its scope.

## Describe the project

- Make the relevant component, command, or role the subject. Avoid first-person narration
  about the author, team, or agent. Replacing "I decided" with "it was decided" still
  leaves the reader looking for the decision.
- State the requirement or decision directly. Omit who requested it, references to the
  conversation, and reports of what the agent did. Keep the technical reason and trade-offs
  when known. Never invent a reason to fill a gap.
- Give instructions as direct actions. Address the reader when useful. In agent instructions,
  make clear who must act, who can grant permission, and when the rule applies.
- Replace praise and personal judgments with observable behavior or supported comparisons.
  Drop claims that add no technical information.

## Preserve the meaning

- Distinguish current behavior, accepted plans, proposals, and open questions. A request
  alone does not establish that a feature exists or that a proposal was accepted.
- Preserve conditions, defaults, exceptions, warnings, and uncertainty. Keep the difference
  between a requirement and a recommendation.
- Replace session-relative cues such as "earlier today" with a known version, date, or
  condition when timing matters. Keep relevant history in changelogs and decision records.
- Keep names where attribution or responsibility matters, such as credits, licenses,
  ownership, and support contacts. Preserve literal quotations, commands, identifiers,
  and error messages even when they contain personal language.

## Examples

| Draft | Revision |
| --- | --- |
| I'm building a tool to manage agent skills. | A tool for managing agent skills is in development. |
| We chose symlinks so both agents can share one copy. | Symlinks let both agents use the same copy. |
| The user asked me to get their approval before pushing. | Get the user's approval before pushing. |
| As discussed, we might add CSV export. | CSV export is under consideration. |
| I added a much better preview that lists pending changes. | The preview lists pending changes. |

## Before finishing

Review the passages written or changed for this task. Leave unrelated prose alone unless
the user requested a broader rewrite. Keep the document's format and any requirements
from the skill responsible for the task.

Would a new contributor understand the result without the conversation? Check that removing
personal context left the same facts, obligations, and decision status intact.
