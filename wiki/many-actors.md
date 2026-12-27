---
kind: state
description: How pulse could run thousands of actors on a few threads. Two designs measured, nothing built, the choice still open.
paths: []
checked: a9c4487
---

# Many actors on few threads

Each actor made by `spawn` is a task, and a waiting task holds a thread ([blood-issues.md](blood-issues.md)). So thousands need something else, next to `spawn`.

## Two designs

- **Pinned.** Each actor belongs to one of a few workers. A worker has one mailbox of (actor, message) and keeps the states in a `Vec`.
- **Scheduled.** Each actor has its own locked queue. An actor with messages waits in one shared line, and any free worker takes its turn.

## Measured

Prototypes, not in the repository. 10,000 actors, one sender, nanoseconds per message, two runs each. Ryzen 5 6600H (12 threads), Linux, Blood 0.0.25, load average about 4.

| Workers | Pinned, empty message | Scheduled, empty message | Pinned, 2 µs of work | Scheduled, 2 µs of work |
|---|---|---|---|---|
| 1 | 16-17 | 303-316 | 2,117-2,126 | 2,131-2,196 |
| 4 | 76-78 | 1,165-1,219 | 528 | 602-635 |
| 8 | 75-79 | 1,697-1,731 | 267 | 953-1,713 |

The same programs on a Mac mini (M4, 4 fast and 6 efficient cores, macOS 26.6.2):

| Workers | Pinned, empty message | Scheduled, empty message | Pinned, 2 µs of work | Scheduled, 2 µs of work |
|---|---|---|---|---|
| 1 | 20-35 | 154-206 | 2,043 | 2,029 |
| 4 | 192-201 | 1,078-1,090 | 536-537 | 628-631 |
| 8 | 1,155-1,168 | 2,045-2,065 | 264-265 | 876-877 |

On both machines, more workers make empty messages slower and real work faster. One sender can't keep many workers busy with empty messages, so they probably keep falling asleep and being woken; that is inferred. A good design should wake no more workers than the load needs.

The scheduled prototype is naive: it allocates for each turn and takes three locks. How much of the gap is the design isn't known. The load was even. One busy or slow actor among quick ones, where scheduling should win, was not measured.

## What decides

- **Pinned can hang where nobody expects it.** An actor that asks another one on the same worker waits forever, and which actors share a worker is invisible to the user. Reasoned, not tested.
- **Scheduled can hang too**, once every worker is busy waiting for an answer.
- Either way, a handler in a pool should not wait for another actor: `try_send`, and answers that come back as messages.
- A slow actor delays its neighbours when pinned, and only itself when scheduled.

An outside review prefers scheduled for general use, and pinned for plain keyed counters.

## Next

1. Measure uneven load, and a scheduled version that doesn't allocate for each turn and wakes few workers.
2. See whether the types can refuse a waiting `ask` inside a pooled handler. If they can, pinned loses its worst fault.
3. Choose, and write the decision.
