# proposal-skill

A plan-first gate for Claude Code. Before any folder or file exists, the agent interviews you one question at a time until a written `proposal.md` is approved. Then it writes a checklist and builds from that, one milestone at a time.

It exists for a common failure: you say "here is an idea, run with it", steer with small corrections, and end up with a bolted-on mess. This skill makes the plan come first and keeps new ideas out of the build unless you decide where they fit.

## What it does
1. **Interview:** six starter questions (problem and audience, distribution tier, hosting and auth, non-negotiables, kinds of work and stack). Answers are written to `proposal.md` as you go, so a lost chat loses nothing.
2. **Milestones:** drafted for your approval, with a short reason for the order, and checked against your non-negotiables.
3. **Checklist:** after approval, `proposalChecklist.md` holds tasks with time estimates and tags. Steps that need you are marked `[you]` or `[together]`.
4. **Building:** it checks tasks off, stops on completed tasks, logs issues and implications, and asks "Park this for later?" when you add an idea mid-build.
5. **Resuming:** "back to step 3" reads the proposal and checklist and picks up from there.
6. **Adding a feature:** on a project that already has an approved proposal, `/proposal feature <name>` (or "add a feature") runs a shorter interview that only asks what is new, and writes `feature-proposal-<name>.md` plus its checklist. The original `proposal.md` is never edited. The rules live in `skills/proposal/feature-mode.md`.

It has been run through the full interview, approval, checklist and build handoff on two real projects.

## Install
Copy the skill folder into your Claude Code skills directory:

```
cp -r skills/proposal ~/.claude/skills/proposal
```

On Windows, copy `skills\proposal` to `%USERPROFILE%\.claude\skills\proposal`. It triggers on phrases like "I have a new idea" or `/proposal`.

## Companion: i-have-adhd
The handoff after approval follows the output rules of [i-have-adhd](https://github.com/ayghri/i-have-adhd) by Ayoub Ghriss (MIT): short steps, one question at a time, state restated in a checklist. The skill's rules refer to it by number. The interview and checklist work without it, but the two are designed as a pair: this one decides what to build, that one shapes how the build is reported. Install it from its own repository.

## Example playbook indexes (optional)
`examples/playbooks/` holds four sample `INDEX.md` files (`code`, `design`, `research`, `tokens`). They are examples, not required files.

The idea: each checklist task carries a tag, and each tag points to a folder of skills kept as plain files that are not auto-loaded. An `INDEX.md` has one line per skill saying when to use it, so the agent opens only the one or two it needs instead of loading everything. Copy the examples to `~/.claude/playbooks/<tag>/INDEX.md`, then add the skills you actually use. The skills named in them are other people's projects; they are not included here. See [SOURCES.md](SOURCES.md) for where to get them. If a tag's folder is missing, the skill says so in one line and carries on.

## Notes
- It asks about auth and hosting tooling fresh every project. A saved hosting default is only offered as confirm-or-switch, never assumed.
- Settings you reuse live in a `defaults.md` in your projects root.
- The distribution tiers (personal, small group, public store) set which checks the checklist includes.

## License
MIT. See [LICENSE](LICENSE).
