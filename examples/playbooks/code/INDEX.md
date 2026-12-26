# Code playbook

Not auto-loaded. For a step tagged `code`, read this index, then open only the 1-2 folders the step needs (each has a SKILL.md). Always-on skills (ponytail, mattpocock tdd/diagnosing-bugs/code-review/pr, karpathy-guidelines) are NOT repeated here.

Source tags (S, A, E) are explained in SOURCES.md. This is an example index: copy the skills you want into the same folders.

## Before claiming a step done
- verification-before-completion (S) - run the check and show output before saying done/fixed/passing. Use on EVERY step.

## While building
- incremental-implementation (A) - multi-file change; deliver in thin verifiable slices
- systematic-debugging (S) - bug or failing test not solved by mattpocock diagnosing-bugs first pass
- code-simplification (A) - works but is convoluted; refactor without changing behavior
- api-and-interface-design (A) - public API, module boundary, or interface
- ecc-api-design (E) - REST/HTTP API specifics
- ecc-contract-first (E) - schema/contract agreed before implementation
- ecc-hexagonal-architecture (E) - only if the project explicitly wants ports/adapters
- ecc-database-migrations (E) - schema change on existing data
- deprecation-and-migration (A) - removing or replacing an old system/API

## Parallel / isolated work
- subagent-driven-development (S) - milestone with independent steps, executed by subagents
- dispatching-parallel-agents (S) - 2+ independent tasks, no shared state
- using-git-worktrees (S) - feature needing isolation from current workspace
- finishing-a-development-branch (S) - work done, tests pass, decide merge/PR/discard

## Review and quality
- code-review-and-quality (A) - multi-axis review before merge
- doubt-driven-development (A) - fresh-context adversarial review of a non-trivial decision
- receiving-code-review (S) - evaluate feedback before applying it
- security-and-hardening (A) - user input, auth, secrets, data handling
- ecc-security-review (E), ecc-security-scan (E) - checklist and scan pass
- performance-optimization (A) - measured slowness only
- browser-testing-with-devtools (A) - anything running in a browser; uses Chrome DevTools MCP

## Documentation and git
- documentation-and-adrs (A) - record a decision or fix drifted docs
- git-workflow-and-versioning (A) - commits, branching, conflicts

## Ship (tag `ops`)
- ci-cd-and-automation (A) - build/deploy pipelines
- shipping-and-launch (A) - pre-production-launch checklist
- observability-and-instrumentation (A) - logging, metrics, tracing
- ecc-deployment-patterns (E), ecc-docker-patterns (E)

## stacks/ - open ONLY the ones the project's CLAUDE.md names
python-patterns, python-testing, typescript-patterns, rust-patterns, rust-testing,
golang-patterns, golang-testing, kotlin-patterns, kotlin-testing, swift-concurrency-6-2,
react-patterns, react-testing, vue-patterns, nextjs-turbopack
(ECC has many more stack skills; add by copying from ECC/skills/<name>.)

## Left out of this example
superpowers brainstorming/writing-plans/executing-plans/using-superpowers (proposal skill covers planning; their router conflicts with ours); agent-skills using-agent-skills; ECC orch-*, dev-team, plan-orchestrate, continuous/autonomous loops; own TDD copies (mattpocock tdd is always-on).
