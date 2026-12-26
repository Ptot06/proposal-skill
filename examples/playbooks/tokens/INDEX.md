# Tokens playbook (tag: tokens)

Not auto-loaded. Open when a session is long, a project is large, output is too wordy, or someone asks to cut cost. Open only the 1-2 folders needed. Always-on skills (ponytail, karpathy-guidelines, mattpocock) already push toward small changes; do not repeat them here.

Source tags (C, A, E) are explained in SOURCES.md.

## Output length (opt-in per session, never default)
- caveman (C) - terse answer-first voice, all technical facts kept. Stays on until "stop caveman". Overlaps ponytail's brevity; offer it, do not switch it on yourself.
- ecc-token-budget-advisor (E) - user picks response depth (25/50/75/100%) before I answer

## Context hygiene
- context-engineering (A) - new session, quality degrading, or switching tasks: set up rules files and context deliberately
- ecc-context-budget (E) - check remaining context via the native meter; static audit only if asked
- ecc-strategic-compact (E) - compact at a natural phase boundary, not mid-task. Fits the proposal skill's stop-on-completed-task rule

## Scope discipline (prevents wasted tokens from overbuilding and rework)
Tiny, from caveman. Pick the one matching the task, in addition to ponytail:
- surgical-patch - bug or small change at the narrowest layer, with regression proof
- lean-build - new feature with overbuilding risk; reuse first, explicit stop condition
- investigate-first - unknown cause or intermittent failure; evidence before editing
- safe-refactor - restructure with verification before and after
- migration - schema/API/dependency change with rollback
- verify-and-stop - validation-only task; do not expand scope

## API apps only
- ecc-prompt-caching-strategy (E) - only when the project itself calls an LLM API; restructure prompts for cache hits

## Habits that cost nothing (follow without opening a file)
- Use graphify or the Explore agent before reading many files; read with offset/limit.
- Prefer targeted Grep over reading whole files.
- Stop at a completed task; summarize state in the proposal checklist, not in chat.
