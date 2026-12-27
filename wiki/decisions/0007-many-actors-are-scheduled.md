---
kind: decision
description: Thousands of actors will share a few workers, and any free worker takes the next actor that has messages. Two designs measured.
paths: []
checked: 52f8fba
---

# 7. Many actors are scheduled, not pinned

Built, with answers to the open questions, in [decision 8](0008-the-pool.md).

**Context.** An actor made by `spawn` holds a thread, so thousands of them need something else. Two designs:

- **Pinned.** Each actor belongs to one worker, which has one mailbox and keeps the states of its actors.
- **Scheduled.** Each actor has its own inbox. When it gets a message it joins a line, and any free worker handles what is in its inbox.

**Measured.** 10,000 actors, one sender, two runs each. The PC is a Ryzen 5 6600H with Linux, load average about 3. The Mac is a Mac mini M4 with macOS 26.6.2. Blood 0.0.25 on both.

Nanoseconds per message, even load:

| Workers | PC, no work: pinned | scheduled | PC, 2 µs of work: pinned | scheduled | Mac, no work: pinned | scheduled | Mac, 2 µs of work: pinned | scheduled |
|---|---|---|---|---|---|---|---|---|
| 1 | 18-19 | 57-67 | 2,145-2,149 | 2,198-2,210 | 12-31 | 23-32 | 2,043-2,049 | 2,052-2,061 |
| 4 | 45-46 | 95-96 | 527-532 | 542 | 157-198 | 66-72 | 537-538 | 561-563 |
| 8 | 57-58 | 80-82 | 267-269 | 274-276 | 1,161-1,176 | 71-72 | 265-267 | 287-298 |

Time to get an answer while another actor gets a message that takes 1 ms, now and then. The slowest 1%, in µs:

| Workers | PC, pinned | PC, scheduled | Mac, pinned | Mac, scheduled |
|---|---|---|---|---|
| 1 | 1,006 | 1,006-1,008 | 1,007-1,008 | 1,007-1,009 |
| 4 | 975-977 | 1.4-4.4 | 987-989 | 0.4 |
| 8 | 907-909 | 0.7-4.5 | 949-951 | 0.4 |

When one actor gets half of the messages, both take about as long: an actor handles one message at a time, whoever runs it.

**Decision.** Scheduled. It costs up to 50 ns more for an empty message on the PC, nearly nothing once there is real work, and a slow actor delays only itself. Pinned has a second fault: an actor that asks another one on the same worker waits forever, and the user can't see who shares a worker.

**What made it fast.** The first prototype took 303 to 1,731 ns for an empty message. Then:

- One lock holds an actor's inbox and its state. A worker takes both, handles everything without the lock, and puts the state back.
- Buffers are swapped, so a turn allocates nothing.
- One worker at a time looks for work. It wakes another only if it found some and there is more. Most runs woke nobody, or a few workers.
- The line is a channel of 4,096. Above that, Blood's channels take a lock for each operation, and waiting workers fight the sender for it. This alone was a factor of six or more.
- A worker never waits for room in the line: it handles the same actor again.

**Still open.**

- A handler that waits for another actor of the pool holds a worker. When all of them wait, nothing moves. Only `ask_timeout` ends that.
- How a sender waits for room in a full inbox. The prototype naps.
- Starting, stopping and freeing one actor, and cancellation. The prototype has a fixed set.
- Several senders, and the memory of one idle actor: not measured.

**Evidence.** The prototype is on the branch `prototype/many-actors`: `blood build pulse.main -o /tmp/many && /tmp/many`. No message was lost: in the 48 runs of even and hot loads, the actors' totals matched what was sent. It wasn't run under the race checker.
