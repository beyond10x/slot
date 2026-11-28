---
format: aep.planning-md/3
id: story:a-queued-job-is-told-its-place
kind: story
status: implemented
title: A queued job is told its place in the queue from time to time
relations:
- serves: vision:O2
revision: 4
transitions:
- {from: "draft", to: "proposed", at: "2026-11-28T18:58:31Z", actor: "agent:slot", revision: 2, decided_on: {"recorded":{"test_result":1},"asserted":{"test_result":1}}}
- {from: "proposed", to: "active", at: "2026-11-28T18:58:31Z", actor: "agent:slot", revision: 3, decided_on: {"recorded":{"test_result":1},"asserted":{"test_result":1}}}
- {from: "active", to: "implemented", at: "2026-11-28T18:58:32Z", actor: "agent:slot", revision: 4, decided_on: {"recorded":{"test_result":1},"asserted":{"test_result":1}}}
---
## Outcome

A job that waits for its slots tells its client its place in the queue from time to time, so a
shell that waits does not look hung.

## Evidence

AGENTS.md § Open work (w): after `slot: job N queued` the client printed nothing until the job
started; a shell that waited 30 minutes looked hung. On 2026-11-22 one sample had 59 jobs queued
with a longest wait of 31 minutes.

## Acceptance

A job queued behind a job that holds the only slot gets `slot: job 2 still queued after 0m 00s:
place 1 of 1, 0 slot(s) free` after the first gap (`queue_note`, 60 s outside tests), a second
note after twice that gap, and no note after its start
(`server::tests::a_queued_job_is_told_its_place_now_and_then`). The pool reads a request's place
in the order it serves requests, without cancelled ones
(`jobserver::tests::a_waiter_reads_its_place_in_the_served_order`).
