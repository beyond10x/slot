---
format: aep.planning-md/3
id: story:eviction-keeps-a-target-built-outside-the-job-log
kind: story
status: implemented
title: Eviction keeps a target directory built on disk within the idle keep
relations:
- serves: vision:O2
revision: 5
transitions:
- {from: "draft", to: "proposed", at: "2026-11-28T20:28:16Z", actor: "agent:slot", revision: 3, decided_on: {"recorded":{"test_result":1}}}
- {from: "proposed", to: "active", at: "2026-11-28T20:28:16Z", actor: "agent:slot", revision: 4, decided_on: {"recorded":{"test_result":1}}}
- {from: "active", to: "implemented", at: "2026-11-28T20:28:16Z", actor: "agent:slot", revision: 5, decided_on: {"recorded":{"test_result":1}}}
---
## Outcome

Eviction does not delete a target directory that was built on disk within the idle keep, even when
the job log does not know that build. Before a candidate is deleted, eviction reads when the
directory was last built on disk: the newest modification time among its profile directories
(each direct subdirectory, or subdirectory of a target triple, that holds `.fingerprint` or
`deps`), their `deps`, `build`, `.fingerprint` and `incremental` directories, and the regular
files directly in each profile directory. Stat calls only, no walk of `deps`. A directory built
on disk within the idle keep (never less than the tree keep of one hour) is kept, and the journal
says why: `slot: disk: kept <path>: built on disk 1m00s ago`, in a dry run too. The candidate's age
for ordering and for "last built" in the journal line is the later of the job log's time and the
disk time. The removal checks the disk time once more just before it deletes.

## Evidence

- Daemon journal of a workstation: `under 100.0 GB free: deleted …/a-checkout/target (last
  built 1h51m ago)`, while a running `slot --here --timeout 30m task acceptance …` job had built
  into that target directory a minute earlier, through a cargo run inside its script.
- The acceptance run then failed: its tool binary was gone.
- Cause: `evict::candidates` takes "last built" only from the job log (`seen`: path to repository
  and last time). A script job records no target directory for the cargo it runs inside (open
  item (s) of AGENTS.md), and the job's own tree was a different checkout, so the tree keep did
  not cover the directory either.

## Acceptance

- `evict::tests::a_target_the_log_saw_3h_ago_built_on_disk_1m_ago_is_kept_and_says_why`: a target
  directory the job log last saw 3 h ago whose `debug/deps` changed 1 min ago is kept, with the
  reason `built on disk 1m00s ago`, also under an idle keep below one hour.
- `evict::tests::a_target_whose_newest_disk_change_is_3h_ago_goes_as_before`: one whose newest
  change on disk is 3 h ago stays a candidate and is not kept.
- `evict::tests::a_nested_triple_profile_counts_as_built_on_disk`: a `<triple>/debug` profile
  counts.
- `evict::tests::candidates_order_by_the_later_of_log_and_disk_time`: ordering uses the later of
  the two times.
- `evict::tests::the_disk_time_reads_profile_dirs_their_build_dirs_and_files_only`: the disk time
  reads the profile directories, their build directories and the files directly in them, not a
  file deeper in `deps` nor a directory that is no profile.
- `server::tests::eviction_keeps_a_target_dir_built_on_disk_within_the_idle_keep`: an eviction
  pass plans only the directory last built on disk 3 h ago, not the one built on disk a minute
  ago, both last seen by the job log 3 h ago.
- `task check` green.
