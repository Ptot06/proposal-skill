# Feature mode

Companion to the main `SKILL.md`. Same discipline, smaller scope: the project's decisions are already made, so the interview asks only what is new or what the feature might change. Invoked as `/proposal feature <featureName>` or by saying "add a feature".

## Rules

1. No code or project files until the user approves the addendum.
2. Read `proposal.md` first (and `proposalChecklist.md` for state). If `proposal.md` is missing, stop: this is a new project, so run the starter questions in `SKILL.md` instead.
3. **Never edit** `proposal.md` or `proposalChecklist.md`. Everything goes in the addendum files below.
4. One question at a time. Do not accept vague answers; follow up until concrete.
5. Write answers into the addendum as you go, so state survives a lost chat.
6. Ask for `featureName` (short, kebab-case) before the first question. Files, both at the project root:
   - `feature-proposal-<featureName>.md`: the addendum.
   - `feature-proposalChecklist-<featureName>.md`: the tasks, written after approval.
7. If a feature with that name already exists, ask: resume it or pick a new name.
8. If an answer contradicts `proposal.md` (a non-negotiable, tier, hosting), do not quietly proceed. Name the conflict in one line and let the user choose: drop the feature, adjust it, or record an override in the addendum. The original stays untouched either way.
9. A new idea mid-build: "Park this for later?" Parked items go in the addendum's "Parked" list.

## Addendum header

Open the addendum by quoting what it draws on, one line each: project one-liner, current tier, hosting, playbooks and stack, and the last checklist milestone number. Refer to `proposal.md` rather than copying it wholesale.

## Questions

Skip any question the feature clearly does not touch, and say so in one line.

1. What does this feature do, and for whom? Does it fit the problem `proposal.md` states, or does it extend it?
2. **Tier:** "Will this affect the current tier (Tier N)?" Y or N. On Y, ask which direction and why, then apply the tier checklist for the new level to this feature only. If it moves to Tier 2, also ask the Tier 2.5 scale-up question.
3. **Tools and work:** "Same auth/hosting tools (<current>) and same kinds of work and stack (<tags, stack>)?" Y or N. On N, ask what differs. For new auth or hosting tools, ask free, cheap, or enterprise, as in the starter questions; for new work types, record the new playbook tags.
4. **Hosting:** "Does it run in the same place as the rest (<current host>)?" Y or N. On N, ask where, limited to options that fit question 3.
5. **Non-negotiables:** what must be true of this feature or it fails? Record only the new ones. Do not recite the project's list; mention an old one only if a new one negates it (then rule 8 applies).
6. **Touch points:** which existing parts of the project does this change or depend on (files, modules, data, milestones)? Name them. Flag any already-built milestone that must be reopened.
7. **Out of scope:** what is deliberately not part of this feature?

## Drafting the milestones

After the questions, draft milestones inside the addendum for approval.

- Number them `F1`, `F2`, ... so they never clash with the project's milestones.
- Order layer by layer, nothing before something it depends on; add a short WHY per milestone.
- Milestones only: a title and one or two lines each. No tasks.
- Check each against the project's non-negotiables and the feature's own.
- List "Changes to existing work" separately: anything in the original proposal or code the feature alters. This is the audit trail that replaces editing the original.

## After approval

1. Write `feature-proposalChecklist-<featureName>.md`: tasks under each F-milestone, tagged and estimated exactly as in "After approval: the checklist" and "Estimates and user markers" in `SKILL.md` (playbook tags, `🟠 [you]` / `🔵 [together]` markers, estimates that sum to the milestone total).
2. Do not touch the project's `CLAUDE.md` Playbooks block unless question 3 recorded new playbook tags. If so, add the new tags and ask first.
3. Build under the same rules as the main skill: tracker, stopping points, completion log, resume by step number (`F2.3`).
4. When resuming, read `proposal.md`, then the addendum and its checklist.

## Merging later

Never merge automatically. If the user asks to fold the addendum into `proposal.md`, show the proposed edit first and get confirmation.
