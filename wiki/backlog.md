---
kind: state
description: Work not started, with what is known about each item.
paths: []
checked: 52f8fba
---

# Backlog

- **State that holds addresses.** An actor's state can't own a `Ref` or a `Reply`, because Blood wants each one released and a state is simply dropped. Today addresses travel in messages, or the handler uses one from around it. A function that frees the state would allow it.
- **More than 32 workers**, and no forks written out by hand, once Blood compiles a `fork` in a loop ([blood-issues.md](blood-issues.md#a-fork-in-a-loop)). Try again when blood#723 is released.
- **Notice a pool where every worker waits.** It hangs today, as [documented](../docs/failures.md#deadlocks).
- **Find out why the speed of `send` varies** from 13 to 50 ns between programs with the same source, and got slower with decision 6 ([decision 6](decisions/0006-answers-without-sleeping.md)).
- **Supervision.** Blocked until Blood can contain a trap ([blood-issues.md](blood-issues.md)).
- **Pass on failures from the `spawn` block**, so that `r.send(..)?` works there. Blocked by Blood: see [blood-issues.md](blood-issues.md).
