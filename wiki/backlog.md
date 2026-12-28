---
kind: state
description: Work not started, with what is known about each item.
paths: []
checked: 52f8fba
---

# Backlog

- **A workflow engine** on top of pulse ([#11](https://github.com/rbobillot/pulse/issues/11)). Only an idea.
- **More than 32 workers**, and no forks written out by hand, once Blood compiles a `fork` in a loop ([blood-issues.md](blood-issues.md#a-fork-in-a-loop)). Try again when blood#723 is released.
- **Notice a pool where every worker waits.** It hangs today, as [documented](../docs/failures.md#deadlocks). The likeliest way there is many children answering one parent: with 4 workers and a mailbox of 8, eleven children were fine and twelve hung nearly every time.
- **Find out why the speed of `send` varies** from 13 to 50 ns between programs with the same source, and got slower with decision 6 ([decision 6](decisions/0006-answers-without-sleeping.md)).
- **Supervision.** Blocked until Blood can contain a trap ([blood-issues.md](blood-issues.md)).
- **Pass on failures from the `spawn` block**, so that `r.send(..)?` works there. Blocked by Blood: see [blood-issues.md](blood-issues.md).
- **Clean up after a forgotten watch.** The other actor keeps 32 bytes until it ends, also for watchers that ended themselves ([decision 15](decisions/0015-forget.md)). It matters for an actor that lives long and is watched by very many.
- **More types that know each other.** Three in a ring and four in a row build, one more doesn't ([decision 14](decisions/0014-depth.md)). An address costs the inbox, its lock and its list, and there isn't much left to take away. Blood could count further: [blood#10050](https://github.com/anomalyco/blood/issues/10050).
- **The tickets of an actor that ended** stay in the heap of reminders until they are due.
- **In a cancelled pool, a watcher can hear that an actor ended just before the messages in its drawer are declined.** `empty_seats` takes the state while the actor's last worker is between putting it back and `vacate`. Nothing is lost or freed twice. Found by reading, never seen.
