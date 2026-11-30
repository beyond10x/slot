---
format: aep.planning-md/3
id: story:a-job-knows-the-tokens-it-holds
kind: story
status: draft
title: A job knows how many slots it holds
summary: the daemon sets SLOT_TOKENS in the job's environment so a test runner sizes its threads to what it holds
relations:
- serves: vision:O6
revision: 1
---
## Outcome

A job started by slot learns how many slots it holds: the daemon sets `SLOT_TOKENS=<n>` in the
job's environment, `n` being the slots the job holds after admission (the figure of the job's
`tokens` in the job log and the web view). A test runner inside the job sizes its thread count
from it, on the host and on a build node.

## Source

An adopter's request. A step wants 6 test threads for a job admitted with `--tokens 7`. Today
the job cannot tell what it was admitted with: slot sets `RUST_TEST_THREADS` and
`NEXTEST_TEST_THREADS` (1 under load), so such a step either oversubscribes a 1-token run or
cannot use the 7 slots it holds.

Searched in the planning store on `origin/main` (tokens, `NEXTEST_TEST_THREADS`, job environment,
jobserver width): no story covers it. Nearest, and what each leaves out:

- `story:a-jobs-width-follows-the-nodes-free-cores` exports `SLOT_WIDTH` (cores to use) to remote
  jobs only; it is a function of free cores, not the slots the job holds.
- `story:test-execution-bounded-by-pool` and `story:jobs-run-on-a-cpu-set-of-their-share` set the
  test-thread variables; neither exposes the held count.

## Context

- `SLOT_TOKENS` is an input today: `crates/slot/src/cli.rs` reads it as the client's
  `--tokens`, `website/docs/reference/environment.md` lists it under the variables the client
  reads. No code sets it in a job's environment: the daemon pushes `SLOT_JOB=<id>` and, for a
  remote job, `SLOT_WIDTH` (`server/mod.rs`, where the job's environment is built).
- Admission can grant fewer than asked. `job_tokens` in `server/mod.rs` caps `--tokens` at the
  slots in circulation (`limit`) and the daemon prints `slot: --tokens N capped at M, the slots
  in circulation`; by share (`slot admission shares`) the ask is capped at the budget and the
  job holds no slot (`SLOT_TOKENS` there is the share's CPUs).
- A call inside a job runs directly (`client::nested`, keyed on `SLOT_JOB`), so a
  `SLOT_TOKENS` left in a job's environment does not ask the daemon for slots again. A remote
  job's client is started by the daemon with the caller's variables forwarded; a value the
  daemon set for the local job must not reach the node as a new ask.

## Scope

- `crates/slot/src/server/mod.rs`: the place the job's environment is built (beside `JOB_ENV`),
  from the same count `job_tokens` returns and the job records.
- The path of a job handed to a node (`server/spill.rs`, `crates/slot/src/client.rs`): the node's
  daemon sets the value for the job it runs; the originating daemon's value is not forwarded as
  a request.
- `website/docs/reference/environment.md`, `website/docs/toolchains.md` (naming the slots): the
  variable is both read (client) and set (daemon); say which is which.
- `CHANGELOG.md`.
- Not in scope: changing how `RUST_TEST_THREADS` / `NEXTEST_TEST_THREADS` are computed, or
  deriving a thread count from the held slots in slot itself.

## Acceptance

- `slot --tokens 3 sh -c 'echo $SLOT_TOKENS'` prints `3`, run through the local daemon and
  through a build node.
- When admission grants fewer than asked (`--tokens 9` on a pool of 4 slots in circulation), the
  job's `SLOT_TOKENS` is the granted count (`4`) and equals the `tokens` of that job in
  `/api/state`.
- A job with no `--tokens` gets the toolchain's count (`cargo`'s, `go`'s), the same figure the
  web view shows for it.
- A `SLOT_TOKENS` in the caller's environment is not echoed back: with `SLOT_TOKENS=2` in the
  caller and `--tokens 5`, the job sees `5`; a job whose call is nested keeps the outer job's
  value and takes no new slots.
- By share, the value is the job's `tokens` figure and the page says what it counts (decision
  recorded in the story's body before it moves to `active`).
- Red first: a test in `crates/slot-cli/tests/job_tokens.rs` (the file that already runs
  `--tokens` against a daemon) and one in `server/tests.rs` for the capped case, both failing on
  the current tree because the variable is unset in the job.

## Open Questions

- By share, which number (the share's CPUs, or the slots held, which is 0)? Default: the job's
  recorded `tokens`.
