---
format: aep.planning-md/3
id: story:slot-nodes-names-a-node-that-lacks-a-step
kind: story
status: draft
title: A node older than a step the host sends is named by slot nodes list and refused with its version
relations:
- serves: vision:O2
scope:
- confidence: inferred
  path: crates/slot-cli/src/main.rs
- confidence: inferred
  path: crates/slot/src/cli.rs
- confidence: inferred
  path: crates/slot/src/hostconfig.rs
- confidence: inferred
  path: crates/slot/src/shell.rs
- confidence: inferred
  path: crates/slot/src/status.rs
revision: 2
---
## Outcome

A version gap between the host's slot and a node's slot is named where an operator looks, and a
step the node cannot run is refused by the host with the node's version, not by the node with a
line about its own parser.

## Source

An adopter's host ran a current slot while its default build node ran 0.40.0. The host could not
remove mirrored trees from the node: `slot nodes forget <node> <path>` sends the remote step
`forget <path>` of `slot shell`, and the node answered "`slot forget <path>` is not a remote step".
`slot nodes list` showed the node as ready. The step exists since 0.42.0 (CHANGELOG, 0.42.0:
`slot nodes forget`), added by `story:a-tree-reaches-a-node-only-with-an-allowed-remote` (active).

Not covered by an existing story: `story:node-health-poll` (draft) refuses a node of another
version at join, but only for the expected version of one release; a node that is admitted and
older than a step the host sends has no named state. `story:tool-differences-between-the-host-and-a-node-show-in-status`
(draft) is about tool versions (tsc, prettier, esbuild), not slot's own.

## Scope

- `crates/slot/src/hostconfig.rs` (`forget_command`) and the `nodes forget` handler in
  `crates/slot-cli/src/main.rs`: the check before the step is sent.
- `crates/slot/src/shell.rs`: the refusal text of an unknown step, and the `state` step's version.
- `crates/slot/src/cli.rs`, `crates/slot/src/status.rs`: `slot nodes list` columns.
- `website/docs/remote-builds.md`, `docs/design.md`.
- Not in this story: upgrading the node (provisioning pins a version in `contrib/node/provision.sh`).

## Acceptance

1. Test, red today: given a node whose `state` reports slot 0.40.0, `slot nodes forget <node>
   <path>` exits non-zero without sending the step, and its line names the node, its version
   (0.40.0) and the first version that has the step (0.42.0). Today it sends the step and prints
   the node's `is not a remote step`.
2. Test, red today: `slot nodes list` prints each node's slot version, and a node whose version is
   below the host's is marked `older: steps from <version> unavailable` with the command that
   names them.
3. A node that reports no version (older than the `state` step's version field) prints
   `version unknown` and is treated as older (test).
4. A node at the host's version prints no mark (test, guards against a mark that is always on).
5. The first-version table has one source in the code, and a test fails when a step in
   `shell.rs` is not in it.
6. Tests: no network, each under 60 s.
