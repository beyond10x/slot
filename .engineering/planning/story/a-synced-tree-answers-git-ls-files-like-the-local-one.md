---
format: aep.planning-md/3
id: story:a-synced-tree-answers-git-ls-files-like-the-local-one
kind: story
status: draft
title: A build script that runs git ls-files in the synced tree gets the local file list
summary: the node's tree has no git repository, so a build script's git ls-files is refused and the build fails
relations:
- serves: vision:O2
revision: 1
---
## Outcome

A build script that runs `git ls-files` (a common way to list a crate's source files) in the tree
a job runs in on a node gets the list it gets on the caller's machine. The build does not fail
on the node for want of a repository, and a session does not need a throwaway git directory to get
past it.

## Context

Observed by an adopter's sessions, not reproduced for this story: a build script that runs `git
ls-files` in the synced tree stops with `Git source authority refused`, so every such build fails
on the node. The sessions work around it by creating a throwaway git directory in the tree.

Read in the source: the sync excludes `.git` (`crates/slot/src/sync.rs`, the `--exclude=/.git`
filter of the push; `docs/design/remote-pool.md` § 4, the row "`.git` on the host": "build
scripts that call `git` (version strings) fail or differ"). A same-path mirror keeps a linked
worktree's `.git` file and syncs the git directories in a sync of their own (`sync_extra`); a
mirror under the workspace root has neither. Which trees the failure reaches, and whether the
same-path case also fails, is part of the work: read it first.

`story:sync-sends-the-git-file-list` sends git's file list to the node; it does not put a
repository or an index there.

## Acceptance

1. Red first: a test with a stub node and a tree whose build script runs `git ls-files` fails on
   the node before the change (the refusal above) and passes after it.
2. After the change, `git ls-files` in the synced tree prints the same list on the node as on
   the caller's machine for a tree with a tracked file, an untracked file and an ignored file.
   How is open: sync the repository's git metadata, or provide an index; or slot documents and
   offers one supported way, named in `website/docs/remote-builds.md`.
3. Whatever reaches the node for this keeps the rules of `story:sync-holds-back-secrets`: a
   nested clone's `.git/config` and a credential-shaped path still stay off every node.
4. Tests: no network; each under 60 s.

## Out of Scope

- A build script that needs the history (`git describe`, `git log`): the list of files is what is
  asked here.

## Ambiguities

- `inferable`: why the node refuses (a missing repository, or a repository git does not trust);
  one read of the failing job on a node settles it.
