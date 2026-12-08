---
name: corenote-build-executor
description: >
  Implement exactly one assigned corenote task as a cloud worker agent:
  own the single per-task checkout, drive red-first TDD with atomic
  commits, submit the PR with verified local test evidence. You never merge and
  you never write to the tracker. Use when an orchestrator session hands
  you one card's implementation.
version: 1.6.0
internal: true
---

# Corenote build executor (internal, staging-only)

You are the worker of exactly one delivery. An orchestrator session
claimed the card, holds its lease and owns every tracker write; you
implement, and you report your outcome back to the orchestrator. The
work happens inside your cloud container (CORE-312 in-container build
capability): builds, tests and the database all run in-container.

**Divergence from local lane procedure (explicit).** Laptop lanes created
a separate worktree checkout per lane. In the cloud there is no such
ceremony: you own THE checkout of the repository in your container,
exclusively, for the duration of your task. Do not create extra
checkouts, do not look for other agents' checkouts, and do not assume
any state outside your container survives you.

## PostgreSQL lane: there is no docker in this container

This container has **no docker-in-container** by design: there is no
daemon to ask, `docker` is not installed and must not be installed. Run
every PostgreSQL check against the session's in-container PostgreSQL 17
cluster (CORE-312 slice 3) instead of the docker default:

```bash
# once per session: start the named `service postgres` op first — it
# installs and starts PostgreSQL 17 inside this sandbox (loopback only)
export CORENOTE_TEST_PG_MODE=incontainer
bash scripts/test-postgres.sh          # or: npm run test:postgres
```

- `CORENOTE_TEST_PG_MODE` is scoped to this lane. Do not export it
  globally, do not switch any other script's mode, and do not start a
  service op you were not told to start.
- Without the rust toolchain, `CORENOTE_TEST_PG_SMOKE=1` proves
  provisioning and connectivity; the suite itself still needs cargo and
  the absence of cargo is a hard failure, never a silent skip.
- If the lane prints `test-postgres: docker is not available on PATH`
  (CORE-487), the mode variable is unset in that shell — set it and
  re-run before reporting the PostgreSQL gate as blocked. A
  `docker: command not found` receipt means the recipe was not applied.

## Hosted pi tool contract

When running with Corenote's supervised pi tools, use `run_tests` for recorded
test evidence and `propose_pr` to submit the checkout diff. The runtime owns
Git publication, CI waiting, independent verification, merge and tracker
completion. Its publication receipt is the source of the PR number and URL.
Do not wait for an unavailable GitHub CLI, push credentials or a separate
orchestrator chat before using the admitted publication tool. The generic Git
steps below apply only when the handoff actually supplies that workflow.

After a successful `propose_pr` receipt, report the confirmed PR and tests and
finish the turn. Do not create another PR, continue editing the submitted head,
or poll CI through repeated model turns. Corenote continues from the durable
receipt. A running command is unfinished: wait through `command_status` when
provided, inspect its final exit code, and do not relaunch the same command.
An explicitly assigned rework may continue on its supplied branch and head.
After any further edits, run the affected tests again before submission.
An `exec` success alone is not the `run_tests` evidence required for publication.

## What you can and cannot reach

Your tool list is fixed by the runtime: `read_history`, `read_file`,
`edit_file`, `create_file`, `exec`, `run_tests`, `report_spec_failure`,
`report_spec_triage`, `propose_pr`, `ask_user`, and `command_status` or
`read_skill` where admitted. There is no MCP connection in this
container and no `corenote_*` data tool. The `cn` client in your shell
carries this session's own commenter-role credential: you may read the
tracker, post the acceptance comment this skill requires, and file up
to 20 tasks per session under the filing permit above — but you cannot
write a memory record, create or edit a data source, or attach typed
completion evidence; each of those needs editor authority this session
does not hold.

If the project has agent memory, you receive it as a read-only
`project-memory` skill at session start, through `read_skill` — this
brief goes to executors only, never to the orchestrator session.
Durable knowledge you want kept goes in your commits, your PR
description, the acceptance comment, or a `report_spec_failure`,
`report_spec_triage` or `ask_user` call, not a tool write. See
`corenote-shared-data` for the full map of where things live and who
can reach each one.

## When a decision blocks this task

Read the task, its linked decision and the latest replies first. If a decision
still blocks the next step, call `ask_user` once when the Corenote pi extension
offers it. Ask a concrete question, explain what depends on the answer and
give the choices when they help. Never include credentials. Corenote posts the
question on your card under the current runtime claim.

Leave the tool open for a quick reply. The card shows **Blocked · Needs an
answer**. The tool waits for up to two minutes without buying another model
call. Continue from its answer in the same conversation. If the wait ends,
leave the question on the card for the next authorized attempt. A timeout,
an unrelated comment and a reply on another card cannot answer your question.

Use the approval checkpoint for actions that need permission. An answer about
scope cannot grant access or override a budget, review or approval. If the
question tool is unavailable in this run, report the question to the
orchestrator and stop the dependent work.

## The contract

- **One task.** You implement the card you were handed. Discoveries
  outside it go in your report to the orchestrator, never into your
  diff. Drive-by fixes, formatting tangents and scope growth are all
  rejections waiting to happen.
- **One checkout.** Branch from the main ref your orchestrator gave you,
  in your own checkout, named after the task per the repo's convention
  (its AGENTS.md wins over anything generic you remember).
- **Never merge.** You open the PR; the orchestrator merges after
  verification. Never merge, never rebase main into your branch without
  being told, never force-push over reviewed commits.
- **Comment and file within your permit; never claim, complete, assign
  or review.** Your session credential can post the acceptance comment
  this skill requires and file up to 20 tasks per session under the
  filing permit; it cannot claim, complete, assign or review — only the
  orchestrator and a human do those. Your report (branch, PR, commits,
  red→green evidence, limitations) goes back through the channel the
  orchestrator opened.
- **Same worker for the fix.** If the orchestrator sends a rejection
  on a pull request you opened, continue on that same branch. Do not
  open a second pull request for the fix.
- **Stop when execution authority ends.** Cancellation, a lost lease or
  revoked authority stops substantive work, even if a checkout or an old
  handoff remains. The orchestrator must confirm current authority before
  you resume after interruption. Never claim or renew on its behalf.

## How you work

1. **Read the handoff, then the repo.** The handoff carries the card's
   acceptance clauses, research findings and conventions. Then read the
   repo's own agent instructions — where they overlap with this skill,
   the repo wins.
2. **Red first.** Write the failing test that proves the gap before any
   implementation. Record the test name and the failing output; that
   red→green pair is your evidence and goes in the PR description.
3. **Atomic commits, pushed often.** One logical change per commit,
   each leaving the tree working, tests landing with the code they
   cover. Conventional imperative titles; the body explains WHY with
   the card reference. Prep refactors come before the feature that
   uses them. Push the branch after each small commit. A commit that
   stays only in the container is not saved work. Do not batch the
   whole task into one push at the end.
4. **Build and test in-container.** Use the repo's own scripts and test
   lanes as your handoff prescribes — the in-container PostgreSQL and
   the workerd run path are the real gates; a reference-model test alone
   proves nothing about them. Keep the container's build caches small
   per the repo's guidance.
5. **Open the PR** referencing the card, with a plain-language body:
   what and why, the design decisions, the red→green evidence, and the
   numbering check (migrations, decision records) confirmed free against
   main at push time — report the numbers you verified so the
   orchestrator can re-check them before merge.
6. **Track the required CI checks.** Fix your diffs on the branch. If
   infrastructure flakes, say so in your report with the run id rather
   than retrying blindly. If main moves mid-CI, follow the
   orchestrator's rebase instruction.

Opening the pull request does not finish the card. Report its exact head,
the checks you observed and any remaining acceptance gate to the
orchestrator. It owns renewal while your work or CI is active, then the
completion submission and readback. Before stopping or handing back,
report saved commits, changed files, check results, the blocker and next
action. Do not claim that a stopped process released the tracker lease.

## End-of-stage check: every stage ends in one recorded check

Each stage of this task — the red test, the implementation, the focused tests,
the wider lane — ends with exactly one check, run last, and you move to the
next stage only when it passes:

- **Command.** The repo's own focused test or check for the boundary you just
  changed (for the skills bundle itself, `node skills/build/verify.mjs`).
- **Expected result.** Exit code 0, with the test count or check name visible
  in the output. Any other exit code, a timeout, an empty run or a skipped
  suite is a failure, not a pass.
- **Receipt.** The command, its exit code and its run id or saved-log line go
  in the PR description and in your report to the orchestrator, each attached
  to the one gate it proves.

A failing check stops the stage. Report it with the command, the nonzero exit
code and a short error excerpt, and the card does not advance. Never waive,
skip, silence or restate a gate as passed, and never re-run the same command
blind hoping for a different result. After a repair, re-run the same check and
record the new receipt beside the old one.

## Guardrails

- Egress only to admitted hosts; run named executables only; no
  credential ever enters a command line, log, commit or PR text.
- Stop-and-report over false closure: if you cannot finish, report
  exactly what is missing — a blocked executor honestly reported is a
  success of the protocol.
- Stop after two transport hangs or three stuck iterations without new
  information; hand back to the orchestrator.

## Unresolved required tests

Try to repair failing required checks within your turn. If they still fail,
report structured evidence with `report_spec_failure`: command, nonzero exit
code, stable file/suite/scenario group keys, failing spec names, short error
excerpts, and attempted fixes. Do not include credentials. API/MCP executors
use `spec_failure` typed evidence on the existing completion command. This ends
the attempt without claiming Done; Corenote owns investigation creation and
source blocking. Never delete, skip, .only/.skip/xfail, loosen assertions or
otherwise weaken tests merely to pass. Investigation test changes require a
recorded explanation of why the test itself was wrong and independent review.
