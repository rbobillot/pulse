---
kind: decision
description: How `me.watch` reaches a watcher of any type, what it promises, and why the inbox of every actor became smaller.
paths: [watch.blood, watch_tests.blood, pool.blood, examples/desk.blood]
checked: f43d78e
---

# 10. The watched actor knows a number, not an address

The waiting messages have moved from the inbox to a drawer on the shelf: [decision 14](0014-depth.md). A watch can be taken back: [decision 15](0015-forget.md).

**Context.** A room wants to know when a member leaves ([#7](https://github.com/rbobillot/pulse/issues/7)). The two have different message types, and Blood has no `dyn` and can't store a closure. So an actor can't keep a list of watchers of any type.

**Decision.**

- **The watcher writes the message in advance**, and it waits in the watcher's own inbox. The watched actor keeps a `Notice`: the watcher's `Hub`, its seat and the number of the watch. A `Hub` is the part of a pool that doesn't depend on a type.
- **When an actor ends, it leaves a `Ticket` in each of those hubs.** A worker of that pool, which knows the type, moves the message to the inbox. So it works between pools, and nothing is cast.
- **A ticket counts in `busy`.** Otherwise the watcher's pool could end between the two steps.
- **News gets in even when the mailbox is full.** The one that brings it is a worker, and it must not wait. There is at most one for each `watch`.
- **Watching keeps nobody alive**, as in Erlang and Akka. If it did, a lobby that watches the rooms it keeps would never end.

**What we tried first.** The new fields were in every inbox, 56 bytes more. With 10,000 actors, that alone made one worker about 20% slower: adding 56 unused bytes to 0.2.0 did the same. So what few actors need is now in `Aside`, made on first use, and `capacity` is kept once per pool. Moving the counters apart in memory changed nothing.

**Accepted.**

- There is no `unwatch`. Entries of watchers that ended stay with a long-lived actor until it ends, 24 bytes each.
- An actor that watched very many others looked through all its watches for each one that ended. [Decision 12](0012-reminders.md) fixed that.
- News of two actors can come in either order, as two workers can each bring one.
- A sleeping worker can't miss a ticket, because it checks `ticketed` once more after it says it's `asleep`. No test shows it: the gap is a few nanoseconds.

**Measured** on 2026-12-27 against 0.2.0, with a million actors and with empty messages between 10,000.

| | 0.2.0 | Now |
|---|---|---|
| Unused actor, PC and Mac | 184 and 205 bytes | 168 and 189 bytes |
| Actor after one message, PC and Mac | 250 and 268 bytes | 234 and 252 bytes |
| A message on the PC, with 1, 2 and 4 workers | 79, 233 and 87 ns | 91, 195 and 89 ns |
| A message on the Mac, with 2 and 4 workers | 271 and 131 ns | 258 and 119 ns |

These are medians. One worker got slower on the PC, in its best runs too: 63 → 75 ns. The Mac was too noisy to tell. We accept that, as a pool with one worker is rare, and two workers gained more.

**What the reviews found.** Two reviews of the finished code, by another model and by the `safety` role, found three faults that our tests missed. Each has a test now, which failed first.

- News could revive an actor that had just decided to end. Its seat was then freed twice, and the program aborted, in 2 of 8 runs of 5,000 rounds. Until now nobody could reach an actor without addresses, so its inbox stayed open for that moment. Now it closes under the same lock.

- News of an actor that had already ended was lost if the watcher had no address left. It went through a ticket, and the watcher ended before that arrived. Now `me.watch` puts it in the inbox itself.
- An actor started in a pool that was already cancelled never counted as ended, so whoever watched it could wait for ever.
