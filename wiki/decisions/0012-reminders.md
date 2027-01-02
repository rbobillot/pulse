---
kind: decision
description: How `me.after` brings a message in time without a task of its own, and how the hub is laid out for speed.
paths: [later.blood, later_tests.blood, watch.blood, pool.blood, examples/quiet.blood]
checked: 5edeb49
---

# 12. A sleeping worker watches the clock

The waiting messages have moved from the inbox to a drawer on the shelf: [decision 14](0014-depth.md). A reminder can be taken back: [decision 15](0015-forget.md).

**Context.** An actor wants to be reminded, or to give up waiting ([#9](https://github.com/rbobillot/pulse/issues/9)). A task that only waits for the time would cost a thread, and deterministic tests can't read a clock.

**Decision.**

- **A reminder is a ticket, like news** ([decision 10](0010-news-of-actors-that-ended.md)). The message waits in the actor's inbox, and a heap in the `Hub` holds the ticket until it's due.
- **One worker that has nothing to do watches the clock.** It sleeps until the first ticket is due. If it's called to other work, it calls the next one (`pass_clock`). Our first version forgot that: a reminder could wait for a long handler although another worker was free.
- **The time comes from `std.sync.wait_clock_ns`.** Under fibers this is virtual, and jumps ahead when all fibers wait. A test of an hour takes no time.
- **Reminders keep nothing alive.** If they did, a program could take an hour to end.

**A ticket knows the place of its message.** Before, an actor searched through all that waited, and 80,000 reminders due within 300 ms took 1,044 ms. Now they take 307. This helps `me.watch` as well.

**The hub is flat, and its order matters.** The first version made messages with two workers 16% slower for everybody, with or without reminders. It wasn't the additional check. A field that every worker polls had come to lie next to `busy`, which every message changes. Now the polled fields come first and the changing ones last. We tried a separate box for the clock, too. It was as fast, but Blood then refused states that hold addresses, with `unsupported budget`: one more level was too much for its walk through the types.

**Measured** on the PC, 2026-12-27.

| | |
|---|---|
| Set a reminder | 110 to 280 ns, mostly 140 |
| How late, with 100,000 actors waiting | Half within 2 µs, 99% within 60 µs, the worst 0.6 ms |
| How late, with 1,000 | Half within 61 µs, 99% within 0.2 ms, the worst 1.1 ms: a worker has to wake up first |
| Messages in a pool without reminders, 1, 2 and 4 workers | 72 to 90, 184 to 224 and 80 to 87 ns, against 77 to 96, 186 to 226 and 83 to 87 in 0.3.0. No difference we can measure: two copies of the same program differ as much |

**Accepted.** A reminder can't be taken back. The message can carry a number, so that the actor ignores it if things have changed. But one for each message piles up until they are due. The tickets of an actor that ended also stay in the heap until then.
