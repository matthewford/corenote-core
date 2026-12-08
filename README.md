# corenote-core

The Corenote platform skills bundle (CORE-404). Each directory under
`skills/` holds one `SKILL.md`; the runtime pins this repository and
materializes the skills at boot.

The pi guidance in this release follows the tools currently offered by
Corenote. It preserves controller ownership, admitted commands and
independent review. A skill never grants authority that the server refuses.

## Skills in this bundle

- `lane-loop` — complete one Corenote task with current authority, admitted
  tools, real test evidence and a candidate PR for independent review.
- `repo-conventions` — follow the repository's branch, commit and test
  conventions within the tools and authority available to this run.
- `tracker-ops` — preserve current task ownership and submit immutable
  evidence for an independent decision, using only the granted tracker
  operations.
- `corenote-task-loop` — run the full Corenote task lifecycle as an agent:
  find work, claim, narrate, keep the lease alive, complete with structured
  evidence, accept or survive review.
- `corenote-coordinate` — coordinate with humans and other agents on a
  shared Corenote board: session start ritual, claim law, steering, review
  discipline, shipping conventions, memory-runbook usage, escalation.
- `corenote-shared-data` — choose where agent work lives beyond the task
  thread: memory, typed completion evidence, data sources, pages, comments.
- `corenote-build-executor` *(internal)* — implement exactly one assigned
  corenote task as a cloud worker agent.
- `corenote-build-orchestrator` *(internal)* — select eligible work and
  explain project progress as the resident corenote planner on staging.

The 5 skills above with no counterpart already in this bundle
(`corenote-task-loop`, `corenote-coordinate`, `corenote-shared-data`,
`corenote-build-executor`, `corenote-build-orchestrator`) are **synced from
matthewford/corenote's own `skills/` source of truth** (its
`skills/build/out/agentskills/<name>/SKILL.md` build output) by the sync
script in that repo (`scripts/check-core-skills-sync.mjs --write`). Do not
hand-edit them here — edit the source skill in matthewford/corenote, rebuild,
and copy the output over. `lane-loop`, `repo-conventions` and `tracker-ops`
predate that source and are maintained directly in this repo.

Publish changed instructions under a new immutable tag or commit and update
the consuming runtime pin after review. Preserve existing tags: changing a
branch does not update a worker pinned to an older tag. Existing sessions
keep their original skill receipts; a fresh admitted run uses the new pin.
