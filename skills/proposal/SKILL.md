---
name: proposal
description: 'Gate for any new project or idea: interview the user one question at a time until a written, approved proposal exists, then hand off to build (i-have-adhd style). Use when the user says "I have a new idea", "I want to start a new project", "let us create a new root directory", or anything to that effect, or says /proposal. Also use to add a feature to a project that already has an approved proposal.md (user says "add a feature", or /proposal feature <name>). Do not use for quick one-off tasks.'
---

# Proposal

Fire before any folder or file is created. The wording need not match; the intent does. If unsure whether it is a new project, ask one short question.

Why: the user starts with "here is an idea, run with it", then steers with small corrections, and ends up with a bolted-on behemoth. Force a detailed plan first; after approval, build under i-have-adhd.

## Rules

1. No code, scaffolding, or project files until the user approves the proposal.
2. Interview one question at a time (matches i-have-adhd rule 4).
3. Do not accept vague answers. Follow up until each section is concrete.
4. Write answers into `proposal.md` at the project root as you go, so state survives a lost chat.
5. If the user pushes a new idea mid-build, never bolt it in. Ask: "Park this for later?"
   - **Yes:** add it to the proposal's "Parked" list and keep working. Revisit only at a checkpoint.
   - **Unsure or no:** reopen `proposal.md`, work out where it fits, get approval again, update `proposalChecklist.md`, then build.
   - **A whole new feature** on a project that already has an approved proposal: do not reopen `proposal.md`; use feature mode (last section).
6. Handoff: when the user says the proposal is approved, write the checklist and the CLAUDE.md Playbooks block (see "Playbooks"), activate i-have-adhd rules, and start at build step 1.

## Starter questions

1. What problem does this solve, and for whom?
2. Is this for distribution? Pick a tier (see "Distribution tiers"). If tier 2, also ask the tier 2.5 question.
3. Free, cheap, or enterprise-level tools for hosting and auth? Suggest the likely answer from the tier; the user confirms or switches. Ask fresh every project; never save it as a default.
4. Where will this be hosted? Use the saved default as confirm-or-switch, offering only options that fit question 3 (say so if the default does not fit). No default: ask openly and save the answer.
5. What are the non-negotiables, things that must be true or the project fails? Record each in `proposal.md`; every milestone is checked against them.
6. Which kinds of work does this project involve (code, design, research, tokens)? If code, which stack (language and framework)? Suggest from the answers so far; the user confirms. Record under "Playbooks" in `proposal.md` (see "Playbooks").

## Drafting the milestones

After the six questions, draft milestones inside `proposal.md` for approval.

- Use the user's order. If none, order layer by layer with nothing before something it depends on.
- Add an order section with a short WHY per milestone (for example "Backend first because the UI needs its data"). If the user gave the order, record their reason, or say none was given.
- Milestones only: a short title and one or two lines each. No tasks or steps.
- Check each milestone against the non-negotiables.

## After approval: the checklist

Write `proposalChecklist.md` at the project root: actual tasks under each milestone.

1. Split milestones into small tasks and steps.
2. Finish each layer as far as it can go before the next (backend to the maximum before frontend or GUI). Do not hop between layers.
3. Check each task's dependencies; a task never comes before something it needs.
4. If a later layer exposes a gap in an earlier one, note it and fix it at a checkpoint, not mid-task.
5. Tag every task with one tag from the list in "Playbooks", in brackets at the end of the line (for example `1.2 Scaffold repo - 10 min [code]`). Put each milestone's tags (the union of its tasks' tags) in its header. Show the tags at approval; a wrong tag sends the model to the wrong playbook.
6. Write the project's `CLAUDE.md` router block (see "Playbooks").

## Playbooks

Playbooks are skill sets kept as plain files in `~/.claude/playbooks/<tag>/`. They are not auto-loaded; each has an `INDEX.md` with one line per skill saying when to use it. Always-on skills (ponytail, mattpocock-skills, karpathy-guidelines, this one) are never listed in a playbook.

Tag to folder:
- `code`, `test`, `ops` -> `~/.claude/playbooks/code/` (optional)
- `design`, `ui` -> `~/.claude/playbooks/design/` (optional; web pages and apps)
- `research` -> `~/.claude/playbooks/research/` (optional; its INDEX opens with a terms-of-service rule that always applies)
- `tokens` -> `~/.claude/playbooks/tokens/` (optional; opt-in cost and context tools, plus small scope-discipline skills)

If a tag's folder does not exist, say so in one line and carry on with the always-on skills. Never invent a playbook.

Stacks: for `code`, the project's stack skills sit in `~/.claude/playbooks/code/stacks/`. Record the chosen ones in `proposal.md` under "Playbooks" and in the CLAUDE.md block.

At approval, write this block into the project's `CLAUDE.md` (create it if missing; do not overwrite other content):

```
## Playbooks
Project type: <web UI / CLI / mobile / research / ...>
Stack skills: <e.g. rust-patterns, typescript-patterns, or none>
Before each step in proposalChecklist.md: read ~/.claude/playbooks/<its tag>/INDEX.md,
open only the 1-2 skills that step needs, and follow them.
Before marking any step done: run verification-before-completion (code playbook).
When a step finishes, add `Playbook: <skill>` to its completion-log line if one was used.
```

While working: at a milestone start, read its tags once to know which playbooks are involved; open them per step, not all at once.

## Resuming a project

When a project is opened or the user says "pick up where we left off" or "back to step 3":

1. Read `proposal.md` (what and why), then `proposalChecklist.md` (where the work stands).
2. Step numbers are `milestone.task`. "Step 3" means the first unchecked task in milestone 3, or the one named.
3. A range ("do 3.4 through 3.9") means work it in order, then stop.
4. If the step disagrees with the checklist (user says 3.4 but 3.2 is unchecked), say so in one line and ask which to follow.

## Tracker and stopping points

- Check off each task silently as it finishes. The checklist restates state (i-have-adhd rule 5), so do not also narrate the plan.
- Stop on a completed task or milestone, never mid-task.
- Given a session limit, compare the tasks left in the milestone, with estimates, to the time left:
  - Fits: say so and keep going.
  - A few tasks short: say how many and recommend finishing, even if slightly over.
  - Will not fit: recommend stopping at the last completed task, or ending up to about 30 minutes early at a clean point.
- Report the stopping point plainly: done, next, and the first step to resume. Include open implications. The user decides.

## Completion log

Under a checked-off task, log short indented lines. Skip when there is nothing to say.

- `Issue:` what went wrong or was harder than expected.
- `Worked:` a fix or workaround worth reusing.
- `Implication:` what this means for other decisions, past or future.
- `Playbook:` the playbook skill used, if any (lets us prune unused ones later).

```
- [x] 5.2 Worker + D1 database - 20 min
  - Issue: Worker hit the memory limit on large notes.
  - Worked: moved to the AWS account.
  - Implication: revisit hosting choice in `proposal.md`; consider updating the hosting default.
```

- Log silently.
- An Implication touching a past decision or later task is a fork: surface it once in one line at the next natural pause and ask whether to update `proposal.md`, the affected tasks, or both. Never change the plan quietly.
- If the lesson applies beyond this project, offer to update `defaults.md`. Confirm first.

## Estimates and user markers

At a new milestone, put the estimate on the same line as the first action, never as an opener (i-have-adhd rules 1, 6, 10):

> Milestone 5 (auth) starts: open `src/auth.ts` and add the token check. Estimated time to complete: 45 min with current model, 6 tasks.

- Name the current model so the user can switch to a faster one.
- A milestone header total (for example `~50 min, 6 tasks`) must equal the sum of its task estimates. Recheck whenever a task changes.
- Estimates are for whoever does the work; a step the user does by hand gets the user's time.
- Mark steps that need the user, first on the line after the checkbox:
  - `🟠 [you]`: only the user can do it. Example: `- [ ] 🟠 [you] 1.1 Pick framework - at least 5 min`.
  - `🔵 [together]`: model and user side by side. Example: `- [ ] 🔵 [together] 5.7 Two-device sync test - at least 10 min`.
  - No marker: the model does it alone.
- User time is a floor: write "at least X min".
- Prefer `[together]` over splitting a mixed step. Use `[you]` only when the model has nothing to do.
- Always needs the user: logging in or credentials, two-factor codes, creating accounts, payments, decisions between real options (framework, provider, name), testing on the user's devices, anything needing their hardware (restarting the PC), signing off on legal text, approvals or submissions on their accounts. Mark any step touching these.

## Distribution tiers

Each tier includes everything above it.

1. **Personal:** under 10 users.
   - README saying how to run it.
   - Secrets in a git-ignored `.env`.
   - Manual deploy and manual testing are fine.
   - Backup of any data the user would hate to lose.
2. **Small group:** 10 to about 100 users.
   - Real login through a hosted provider, not custom-built.
   - Input validation on everything users send.
   - Tests for core logic.
   - Secrets in the host's secret store.
   - Error logging plus crash and error monitoring.
   - General legal and safety check, privacy policy, terms (not a store-rules check; the stores run their own review).
   - Automatic daily backups.
   - Simple deploy script or CI deploy.
3. **Public store:** App Store or Google Play.
   - Alerts on crashes and errors.
   - In-app account deletion.
   - Full test suite passing before every deploy.
   - Rate limiting.
   - Database and hosting plan that can grow.
   - Store submission forms and listing (Apple privacy details, Google data safety form, screenshots, description).
   - Staged rollout with a way to roll back.

**Tier 2.5 (addendum to tier 2, not its own tier):** build exactly like tier 2, then run a full backend review that writes `SCALE-UP.md` in the project folder: every change needed to reach tier 3, ranked, with time estimates. Nothing in it is built until the user decides to scale.

- On choosing tier 2, always ask: "Do you want the option to scale this to the app stores later?"
- Yes, or not sure and they accept the offer (it runs in the background and costs nothing): when the build is complete, run the scan and write `SCALE-UP.md`.
- No: no scan.
- If the user later wants tier 3, run the scan automatically even if they opted out, then continue into tier 3 work from `SCALE-UP.md`.

## Remembered defaults

- `defaults.md` lives in the user's projects root, not in any project or the skill. Its path is the one line kept in memory; check memory first so the user is not asked twice. No path known: ask once, "Where do your projects live?", and save it. If memory is unavailable, ask again.
- One line per setting (for example `hosting: Cloudflare`). Worth remembering: hosting, language, framework, scope (tier), deployment location, auth providers, APIs or webhooks.
- Use a saved value before asking. Always ask as confirm-or-switch, never silently assume. Update `defaults.md` when the user answers or switches.

## Adding a feature (feature mode)

Use when the project already has an approved `proposal.md` and the user wants a new feature: "add a feature", "I want to add X to this project", or `/proposal feature <featureName>`. Read `feature-mode.md` in this skill's folder and follow it. If `proposal.md` is missing, it is a new project: use the starter questions instead.
