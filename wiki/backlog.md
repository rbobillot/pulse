---
kind: state
description: Work not started, with what is known about each item.
paths: []
checked: 58cb141
---

# Backlog

- **Thousands of actors on a few threads.** The design is chosen and measured, with its open questions, in [decision 7](decisions/0007-many-actors-are-scheduled.md). Not built.
- **Choosing among several actors by key**, for tables too busy for one actor. Today it's a line in [patterns](../docs/patterns.md#many-small-states).
- **Find out why the speed of `send` varies** from 13 to 50 ns between programs with the same source, and got slower with decision 6 ([decision 6](decisions/0006-answers-without-sleeping.md)).
- **Supervision.** Blocked until Blood can contain a trap ([blood-issues.md](blood-issues.md)).
- **Pass on failures from the `spawn` block**, so that `r.send(..)?` works there. Blocked by Blood: see [blood-issues.md](blood-issues.md).
- **Run the gate in CI**, once there is a repository.
