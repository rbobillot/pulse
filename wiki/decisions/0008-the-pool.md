---
kind: decision
description: The public shape of the pool, how long its actors live, and what a full line, a full inbox and cancellation do.
paths: [pool.blood, pool_tests.blood, bench/crowd.blood, bench/memory.blood]
checked: 52f8fba
---

# 8. A pool gives out ordinary addresses

**Context.** [Decision 7](0007-many-actors-are-scheduled.md) chose how many actors share a few workers, and left open what a user sees and how an actor starts, stops and is freed.

**Decision.**

- **`pool(workers, capacity, handle) { pool => ... }`, then `pool.start(state)`.** The address is the same `Ref` as from `spawn`. So a handler moves from one to the other unchanged, and `send`, `ask`, `ask_timeout` and `stop` exist once.
- **The user owns the addresses.** `Pool.start` returns one to release, while `spawn` lends one. An actor ends when its last address is gone, and its place serves again. Otherwise a program that starts an actor per connection would grow forever.
- **The pool ends when nothing is left to do, not when its block returns.** `busy` counts the actors that have messages. Actors may still message each other after the block, and those messages count.
- **A full inbox makes its sender wait**, as with `spawn`. The waiting sender leaves a flag in the inbox, and the next turn wakes it.
- **A handler that waits holds its worker.** We document it. Detecting it, or adding workers, would cost every message something, for a design that is better avoided.
- **At most 32 workers**, because each `fork` is written out ([blood-issues.md](../blood-issues.md)).

**What a review changed.** The first version passed its 17 tests and the race checker, with these faults:

- **Actors could starve.** When the line of 4,096 is full, turns go to a spill list. Workers served that list first, so one actor that kept messaging itself ran 10,000 times before any of the 4,096 others. Now workers empty the line first, and new turns queue behind the spill while there's one.
- **Cancelled senders left their flags behind** in a full inbox: 10,000 cancelled sends, 10,000 flags.
- **A cancelled `send` said `Stopped`** under fibers.
- **A cancelled pool kept its line** for as long as somebody held an address.

Two reviewers found the first two independently.

**Accepted.**

- A task outside the pool that never stops sending keeps the pool open. A `spawn` refuses messages as soon as its block returns, but a pool can't: it doesn't know whether a sender is one of its own actors.
- An actor keeps the buffer of its busiest moment, up to `capacity` messages, until it ends.

**Measured.** `blood build bench.crowd.main -o /tmp/crowd && /tmp/crowd`, 10,000 actors, three rounds on a PC (Ryzen 5 6600H, 6 cores and 12 threads, Linux, load average 8) and a Mac mini M4 (4 fast and 6 efficient cores, macOS 26.6.2). Blood 0.0.25, commit `52f8fba`.

Nanoseconds per message, and the time to get an answer while another actor is kept busy 1 ms at a time:

| Workers | PC, no work | PC, 2 µs of work | PC, slowest 1% of answers | Mac, no work | Mac, 2 µs of work | Mac, slowest 1% of answers |
|---|---|---|---|---|---|---|
| 1 | 92-263 | 2,135-2,156 | 1 ms | 150-231 | 2,020-2,021 | 1 ms |
| 2 | 130-206 | 1,054-1,063 | 0.7-5.4 µs | 220-275 | 1,010-1,011 | 0.5 µs |
| 4 | 87-116 | 522-524 | 1.1-4.5 µs | 120-140 | 508-509 | 0.5-1.2 µs |
| 8 | 122-198 | 261-264 | 0.6-4.5 µs | 187-192 | 278-334 | 0.5 µs |

Empty messages gain nothing from more workers: the one sender is the limit. With 2 µs of work, eight workers do about 8 times the work of one on the PC, and 6 to 7.3 times on the Mac, which has four fast cores. The middle answer takes 0.3 to 1 µs everywhere.

**Memory.** `bench/memory.blood` starts a million actors with a `u64` as their state. Growth of the program's peak memory for each: 177 bytes on the PC and 205 on the Mac if they are never used, 243 to 246 and 268 after one message. Starting one takes 169 to 214 ns on the PC, 24 to 48 on the Mac.

**Evidence.** `pool_tests.blood`.
