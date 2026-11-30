---
format: aep.planning-md/3
id: story:a-node-held-for-disk-with-nothing-to-evict-names-the-remedy
kind: story
status: draft
title: A job held for disk on a node with nothing to evict names why and the command that frees space
relations:
- serves: vision:O2
scope:
- confidence: inferred
  path: crates/slot/src/evict.rs
- confidence: inferred
  path: crates/slot/src/server/mod.rs
- confidence: inferred
  path: crates/slot/src/status.rs
revision: 2
---
## Outcome

A node whose jobs wait for disk, and whose eviction pass has nothing it may delete, says so and
names the command that frees space. `slot status` on the host and on the node never leaves a held
job at "waiting: N GB free ... builds need M GB" with no way out.

## Source

An adopter's default build node ran slot 0.40.0 with 45 GiB free of 1,769 GiB. The pool admits no
job to a node under its build floor of 50 GB (`waiting: 47.9 GB free on the filesystem of <tree>,
builds need 50.0 GB`). 34 queued jobs of 10 sessions waited, and nothing freed space: the node's
eviction pass found no target directory it may delete, and the space was held by trees mirrored to
the node, which eviction does not read. The operator read the eviction mark as 40 GB (the
`--evict-below` default), below the 50 GB floor.

Partly covered, so not filed again:

- `story:eviction-starts-where-the-disk-hold-starts` (implemented): the mark is the larger of
  `--evict-below` and the admission floor, and `slot status` says when it was raised. The
  requirement "the mark is never below the floor" is met there; this story does not repeat it. Its
  acceptance 1 is the test to keep green on a node daemon too (open point below).
- `story:eviction-keeps-the-floor-on-a-busy-pool` (draft): eviction may delete a target directory of
  a repository with queued jobs; its last acceptance line asks `slot status` to name the reason
  when eviction cannot reach the floor, as counts per rule. It names no command.
- `story:a-node-daemon-evicts-the-target-directories-of-its-jobs` (draft, shipped in 0.40.0): a
  node's eviction reads `node_target_dir`. Its Notes leave trees of finished worktrees on the node
  as "a separate question". This story is that question's first step.

What no story covers: the space held by mirrored source trees, and a remedy in the status line.

Open point, not verified: whether the node daemon applied the raised mark to the filesystem
admission measured (`crates/slot/src/server/mod.rs` `evict::mark(below, min_free_disk)`). The first
acceptance below settles it with a test.

## Scope

- `crates/slot/src/evict.rs`, `crates/slot/src/status.rs`: the line printed when jobs wait for disk
  and a pass deleted nothing.
- `crates/slot/src/server/mod.rs`: the node daemon's view of mirrored trees and the live jobs that
  use them.
- `website/docs/remote-builds.md`, `docs/design.md`: the rule and the remedy.
- Not in this story: deleting a mirrored tree without an operator's word, and the version gap
  between host and node (`story:slot-nodes-names-a-node-that-lacks-a-step`).

## Acceptance

1. Test, red today: a daemon with `--min-free-disk 50 --evict-below 40`, a filesystem at 45 GB free
   and a job held for disk gets an eviction pass whose mark is 50 GB, also when the daemon only
   runs jobs that arrived with a workspace. The test fails if the mark is below the admission floor.
2. Test, red today: with that job held and a pass that deleted nothing, the `slot status` text
   contains one line that names why nothing was freed (every known target directory kept, or none
   known) and the remedy: `slot nodes forget <node> <path>` for the largest mirrored trees no job
   uses, and `slot min-free-disk` for lowering the floor. Today the line ends at `deleted 0 target
   dir(s), 0.0 GB`.
3. The same line on the host's `slot status` for a node's held job names the node and its
   mirrored trees by size, largest first, at most 5, with the free bytes each would return.
4. A tree a queued or running job uses is never named as removable (test).
5. Tests: no network, each under 60 s.
