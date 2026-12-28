---
kind: decision
description: Why there are two pools, how a state that holds addresses is freed, when an actor without addresses ends, and what stays impossible.
paths: [pool.blood, pool_with_tests.blood, examples/lobby.blood, examples/split.blood]
checked: a9958c4
---

# 9. `pool_with` for actors that know others

**Context.** Actors usually keep the addresses of others and start new ones. In a `pool` they can't: Blood wants each `Ref` released, has no destructors, and a pool simply drops its states.

**Decision.**

- **The user gives a function that frees a state.** `pool_with(workers, capacity, handle, release)` calls it once for each actor, however it ended.
- **`pool` stays.** With one function, everybody would write `_me` and an empty `release`. Two reviewers proposed the name `pool_with` independently, after Blood's own `release` and `release_with`. The first name, `system`, promised actors of several types.
- **The handler gets `Me`, lent for one message.** It holds the pool and the current turn, and each worker reuses its own. Later abilities, such as watching another actor, belong there.
- **Losing its last address no longer closes an actor that has a turn coming or running.** That turn decides when it ends. Otherwise `me.address()` would give a live address or a dead one depending on timing.
- **A pool that is ending still accepts `start`.** The new actor refuses messages and its state is released with the others, so the caller has nothing special to handle.
- **Another type of actor is another pool**, captured by the handler. It's typed and needs nothing new.

**What a review changed.**

- **An idle actor could owe an answer when the pool was cancelled.** Its state was released only after the block, so the asker waited, forever if the block waited for them. Now a cancelled worker releases the idle states. The first fix missed a worker that leaves just after the pool closed `bell`, and a second review caught it.
- **Under fibers, a cancelled pool still accepted messages**, since 0.1.0: `scope_cancelled` is always false there. Now a worker also knows it was cancelled when it leaves while `bell` is open.
- `busy` went up just after the inbox's lock was released, so a pool could end in between. We saw no harm from it, but both now change under the lock.

**Accepted.**

- At the end of a pool, `release` can't reach the other actors: they are closed. When an actor ends earlier, it can. So we document it as a place to let go, not to talk.
- Actors that hold each other's address stay until `stop` or the end of the pool.
- A pool waits only for its own actors. With two pools, a message from the outer one back to the inner one can be refused at the end.
- An actor that asks another one, which keeps the `Reply` and never answers, keeps the pool open forever. `ask_timeout` ends it.
- An answer can't be a `Ref`: nobody would release it if the asker had given up. Since [decision 13](0013-names.md), `ask_ref` can.
- The list of 32 forks exists twice, because Blood refuses a captured handler in a function that forks. It goes away with [the loop](../blood-issues.md#a-fork-in-a-loop).

**Measured** on the machines of [decision 8](0008-the-pool.md), 0.1.0 and the new code in turns: a million empty messages to 10,000 actors, 5 times per run, 11 runs on the PC and 7 on the Mac. Median, in nanoseconds per message:

| Workers | PC, 0.1.0 | PC, new | Mac, 0.1.0 | Mac, new |
|---|---|---|---|---|
| 1 | 84 | 73 | 167 | 153 |
| 2 | 204 | 231 | 274 | 272 |
| 4 | 93 | 94 | 134 | 132 |

Two workers on the PC got slower on empty messages, by 7 to 13% in three comparisons. We don't know why. With 2 µs of work per message an earlier version of this change showed no difference, and memory per actor is the same.
