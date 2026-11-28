---
format: aep.planning-md/3
id: story:the-disk-floor-changes-without-a-restart
kind: story
status: implemented
title: The disk floor changes on the running daemon, without a restart
relations:
- serves: vision:O2
revision: 4
transitions:
- {from: "draft", to: "proposed", at: "2026-11-28T19:38:39Z", actor: "agent:slot", revision: 2, decided_on: {"recorded":{"test_result":1}}}
- {from: "proposed", to: "active", at: "2026-11-28T19:38:39Z", actor: "agent:slot", revision: 3, decided_on: {"recorded":{"test_result":1}}}
- {from: "active", to: "implemented", at: "2026-11-28T19:38:39Z", actor: "agent:slot", revision: 4, decided_on: {"recorded":{"test_result":1}}}
---
## Outcome

The disk floors of the hold (`--min-free-disk` and `--min-free-disk-light`) change on the running
daemon with `slot min-free-disk [GB|default] [--light GB|default]` (`GET` and `PUT
/api/min-free-disk`), like the eviction mark with `slot evict-below`. A changed floor applies to
the next admission decision and the next eviction look, without a reload or a restart, and is kept
in `limits.json` across reloads and restarts.

## Evidence

- The floors are options of `slot serve`. A reload re-executes the daemon with its old arguments,
  so a changed `ExecStart` option takes effect only at a full restart, and a restart drains the
  pool: new calls find no socket while the old daemon runs every queued job to its end.
- The eviction mark already moved out of the options this way (`slot evict-below`, kept in
  `limits.json`); the disk floor is the other half of the same decision and stayed behind.

## Acceptance

- Without arguments `slot min-free-disk` prints the build floor and the light floor in force and
  where each comes from (set at run time, the serve option, or the build floor).
- `PUT /api/min-free-disk` takes `min_free_disk_gb` and `min_free_disk_light_gb` (a field left
  out keeps its floor, `null` forgets it); an empty body, a value under 0 or over 100000 GB is
  refused by name; a request from another origin is refused.
- The light floor in force is at most the build floor; with no light floor set anywhere it
  follows the build floor.
- `limits.json` carries `min_free_disk_gb` and `min_free_disk_light_gb`, absent when unset; a file
  from before has neither; a bad value in the file is dropped.
- Tests: `server::tests::a_job_held_for_disk_starts_after_the_floor_is_lowered_without_a_reload`,
  `server::limits::tests::the_disk_floors_are_kept_beside_the_headroom_and_bad_ones_dropped`,
  `cli::tests::min_free_disk_takes_gb_or_default_and_a_light_floor`,
  `min_free_disk::tests::the_floors_in_force_follow_the_settings_and_light_stays_at_most_the_build_floor`,
  `min_free_disk::tests::the_argument_is_gb_or_default`,
  `min_free_disk::tests::the_request_names_a_floor_and_refuses_out_of_range_ones`,
  `min_free_disk::tests::the_view_says_what_is_in_force_and_where_it_comes_from`.
