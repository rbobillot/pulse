---
kind: state
description: Work not started, with what is known about each item.
paths: []
checked: 58cb141
---

# Backlog

- **A timeout for `ask`.** The answer comes through a `Channel`, which has `recv_timeout`. Decide what happens to a late answer: today `Reply.send` ignores a closed channel.
- **Choosing among several actors by key**, for tables too busy for one actor. Today it's a line in [patterns](../docs/patterns.md#many-small-states).
- **Measure** messages per second and the cost of one actor, with command, machine and commit.
- **Supervision.** Blocked until Blood can contain a trap ([blood-issues.md](blood-issues.md)).
- **Thousands of actors.** Blocked while a waiting task holds a thread. A pool that runs many mailboxes on a few tasks could work without Blood's help. Not studied.
- **Pass on failures from the `spawn` block**, so that `r.send(..)?` works there. Blocked by Blood: see [blood-issues.md](blood-issues.md).
- **Run the gate in CI**, once there is a repository.
