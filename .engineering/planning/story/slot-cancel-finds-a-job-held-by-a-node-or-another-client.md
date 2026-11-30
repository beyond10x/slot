---
format: aep.planning-md/3
id: story:slot-cancel-finds-a-job-held-by-a-node-or-another-client
kind: story
status: draft
title: slot cancel stops a queued job by its id whichever client or node holds it
relations:
- serves: vision:O2
scope:
- confidence: inferred
  path: crates/slot/src/client.rs
- confidence: inferred
  path: crates/slot/src/server/mod.rs
- confidence: inferred
  path: crates/slot/src/server/nodes.rs
revision: 2
---
## Outcome

`slot cancel <id>` stops a queued or running job named by the id that `slot status` shows, from
any shell of the same user on the host, whichever client submitted it and whichever node holds
it. When it cannot, the refusal says why and what to run instead.

## Source

On an adopter's host, `slot cancel <id>` run from one session's shell answered `slot: job N is not
queued or running`, while `slot status` listed that job as queued on the build node. The job had
been submitted by another session's client.

Not covered by an existing story: `story:cancelled-job-leaves-no-process` (draft) is about the
processes a cancelled job leaves; `story:a-queued-job-is-told-its-place` skips cancelled jobs in
the order. Neither speaks of the command or the id lookup.

Reading of the code, not verified by a run: `Server::cancel` (`crates/slot/src/server/mod.rs`)
looks the id up in the daemon's own `active` map and answers `is not queued or running` when it is
absent. A job the host handed to a node is queued in the node's daemon, and `slot status` lists it
from the node's report, so the host finds no such id. A job of another user answers `belongs to
another user`, so a same-user job of another client is not the refused case; the node job is the
likely one.

## Scope

- `crates/slot/src/server/mod.rs` (`cancel`), `crates/slot/src/client.rs` (`cancel`): the lookup
  and the forwarding to the node that holds the job.
- `crates/slot/src/server/nodes.rs`: the node's id mapping, if the node's id differs from the one
  `slot status` prints.
- `website/docs/reference/cli.md` (generated; `task generate`).
- Not in this story: what survives a cancel (`story:cancelled-job-leaves-no-process`).

## Acceptance

1. Test, red today: with a job queued on a stand-in node and listed by the host's status, `slot
   cancel <id>` from a second client of the same user ends it (status shows it cancelled within
   10 s, the node's queue no longer holds it) and exits 0. Today it exits 1 with `is not queued or
   running`.
2. Test: the same from the submitting client still works.
3. Test, red today: an id no daemon or node holds answers `slot: job N is not known here or on any
   node`, naming the nodes asked, not `is not queued or running`.
4. Test: a job of another user still answers `belongs to another user`, now also for a job held by
   a node.
5. When a node is unreachable, the refusal names it and says the job may still be queued there
   (test with a node that does not answer).
6. Tests: no network, each under 60 s.
