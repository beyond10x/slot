---
format: aep.planning-md/3
id: story:a-job-handed-to-a-node-syncs-what-the-wrapper-would
kind: story
status: implemented
title: A job the daemon hands to a node is synced with the mode the node route uses
relations:
- serves: vision:O2
revision: 4
transitions:
- {from: "draft", to: "proposed", at: "2026-11-28T15:39:03Z", actor: "human:operator", revision: 2, decided_on: {"recorded":{"test_result":1}}}
- {from: "proposed", to: "active", at: "2026-11-28T15:39:03Z", actor: "human:operator", revision: 3, decided_on: {"recorded":{"test_result":1}}}
- {from: "active", to: "implemented", at: "2026-11-28T15:39:03Z", actor: "human:operator", revision: 4, decided_on: {"recorded":{"test_result":1}}}
---
## Outcome

A job that reaches a node runs on the content its caller has, git-ignored files included,
whichever way it got there: the wrapper's node route or the local daemon handing a queued job to
a node (spill).

## Context

2026-11-28, a consumer's job on build-1d: `ess verify conform run` read
`.check/synth-<domain>/ess/ess-inputs.yaml` from before the caller rebuilt it (it required the
old ess release). `.check/` is git-ignored. Job log: the synthesis job before it ran here
(`slots free here first`) and wrote a 14.7 MB `suite.json` (520 KB gzipped); the run job was
handed to build-1d and its sync sent 52,399 bytes, so the ignored files were not sent (inferred
from the byte count; the sync compares by checksum, so a file it sends is not stale). No other
job of that worktree ran on the node then.

The sync sends ignored files only when the client's environment has `SLOT_SYNC_IGNORED=1`
(`crates/slot/src/sync.rs`, module comment). `contrib/slot-wrapper` sets it only on its node
route; it execs the real `slot` without it when `SLOT_JOB` or `SLOT_HOST` is set, for `--here`,
`--local`, the `~/.cache` rule and the deny lists. The daemon hands any queued job without a
`local_reason` to a node, and the handed client inherits the request's environment
(`server/spill.rs`, `child_env`), so its sync mode is whatever the caller's environment carried.
A mirror that got ignored files from an earlier sync keeps them, stale, when a later sync leaves
them out.

## Acceptance

1. Red first: a test with a stub node, a tree with a git-ignored file synced once with ignored
   files, the file changed here, and a job handed by the daemon from a client without
   `SLOT_SYNC_IGNORED`: before the change the node reads the old content; after it the new.
2. The daemon decides the sync mode of a job it hands to a node from one setting of the host
   (default: send ignored files, as the node route does); the caller's `SLOT_SYNC_IGNORED=0`
   still keeps `.gitignore` applied.
3. The job record names the sync mode (`ignored` sent or not), so a stale-tree report can be
   answered from the job log.
4. `website/docs/remote-builds.md` says which mode a handed job uses.

## Out of Scope

- Whether a loaded host should hold local starts while a node has room (open items (i), (aa)).
- The wrapper's routing rules themselves.

## Ambiguities

- `inferable`: the default mode is the node route's (`contrib/slot-wrapper`, `SLOT_SYNC_IGNORED`
  default 1, shipped in 0.44.0).
