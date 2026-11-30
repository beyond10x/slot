---
format: aep.planning-md/3
id: story:a-node-job-sees-the-callers-environment-with-or-without-the-route
kind: story
status: draft
title: A node job sees the caller's environment the same way with and without the route eval
summary: after eval of slot nodes route a node job gets none of the caller's variables; slot says nothing
relations:
- serves: vision:O2
revision: 1
---
## Outcome

A job that runs on a build node sees the caller's environment variables the same way whether or
not the caller ran `eval "$(slot nodes route)"` first. When a variable cannot be passed, slot
says so on the caller's terminal instead of running the job without it.

## Context

Observed by an adopter's sessions: after `eval "$(slot nodes route)"` a job on the node gets
none of the caller's variables, and the job still succeeds. Every env-driven test (a write mode,
an update mode switched by a variable) then ran as a plain compare. That is a silent wrong
result, not a failure.

Reproduced once, read-only, with slot 0.45.0 on a node-routed host, from a worktree of
`origin/main` at 85adcccdf (a trivial job, no slot configuration changed):

```
$ FOO_PLAIN=1 slot sh -c 'echo "FOO_PLAIN=[$FOO_PLAIN]"'
slot: synced to the node in 0.9 s, 115776 bytes sent, ...
FOO_PLAIN=[1]
$ eval "$(slot nodes route)"      # sets SLOT_NODE, SLOT_HOST, SLOT_SSH, SLOT_REMOTE, SLOT_NODE_END
$ FOO_PLAIN=1 slot sh -c 'echo "FOO_PLAIN=[$FOO_PLAIN]"'
slot: synced to the node in 0.8 s, 68502 bytes sent, ...
FOO_PLAIN=[]
```

The second run printed no warning that `FOO_PLAIN` was dropped. A third difference to read in
the same run: the second job's sync printed `--copy-dest arg does not exist: …` once, and went on.

Read in the source, not yet tied to the cause: a remote job takes only the variables its
toolchain's `client_env` admits and the names in `SLOT_ENV` (`crates/slot/src/toolchain.rs`,
`remote_env`; `crates/slot/src/client.rs`, `node_vars`); `contrib/slot-wrapper` execs the real
`slot` directly when `SLOT_JOB` or `SLOT_HOST` is set, which is what the eval sets. Why the plain
run passed `FOO_PLAIN` through is the first thing to find out: the two runs differ in the
route that carries the job, and the story's cause belongs to the one that dropped it.

## Acceptance

1. Red first: a test with a stub node runs a job with a variable set, once without the route's
   variables in the environment and once with them. Before the change the two jobs differ; after
   it they see the same value.
2. Where a variable cannot be passed (it looks like a credential, or the toolchain does not
   admit it), slot prints the variable's name, never its value, on the caller's terminal in
   both paths, or refuses the job with a non-zero exit. Silent loss does not occur in either
   path; a test covers both.
3. `website/docs/reference/environment.md` and `website/docs/remote-builds.md` say which
   variables a node job gets and how to name more (`SLOT_ENV`).
4. Tests: no network; each under 60 s.

## Out of Scope

- Sending a credential-shaped variable: the rule of `toolchain::credential` stays.

## Ambiguities

- `inferable`: whether the dropped variable is lost in the wrapper or in the daemon's handover to
  the node; a read of both settles it (the plain run and the eval run take different routes).
