---
kind: decision
description: Why ask waits on a small shared slot, watched for about a microsecond before sleeping, and not on a channel.
paths: [lib.blood, bench]
checked: 52f8fba
---

# 6. An asker watches for its answer before it sleeps

**Context.** `ask` made a channel for each answer and took about 1.5 µs. The same round trip through two channels that already exist takes about 0.2.

**What we tried.** Each row is a small program that differs in one thing: who waits, and how. Nanoseconds per round trip, two runs.

| Where the answer arrives | ns |
|---|---|
| A channel that is reused | 219-228 |
| A new shared slot: one atomic store, the asker keeps checking | 152-175 |
| The same, but `WaitFlag.notify_all` each time, which is always a system call | 440-442 |
| The same, and the asker sleeps at once in `WaitFlag.wait_cancel` | 3,877-4,008 |

Making the slot is cheap, even when the other thread frees it. Sleeping is what costs.

**Decision.** A `Slot` per question. The asker checks it up to 2,000 times, then sleeps. The one who answers makes the system call only if the asker sleeps. With 500 checks `ask` took 243-279 ns, with 2,000 213-249, with 10,000 198-217. We took 2,000: most of the gain, and a fifth of the wasted work when the answer is slow.

**Consequences.**

- `ask` is about five times faster on the PC, three on the Mac.
- `send` is 5 to 15 ns slower in our benchmark, although its code is the same. Not explained: see the note under the table.
- An asker keeps a core busy for about a microsecond when the answer is slow.
- The type of an answer must be `std.Storable`, so it can't borrow.
- `ask_timeout` came almost for free, since a slot outlives an asker who gave up. While the mailbox is full it naps and tries again, because Blood's channels have no send with a time limit. It adds up its naps, as deterministic tests can't read a clock, and each nap runs over: 1.3 ms for a limit of 1 ms, 1,058 for 1,000. It also loses to tasks waiting in `send`: with four of them on a mailbox of 1, a limit of 5 ms failed about half the time, and 50 ms at most 2 times in 100.

**Before and after.** `bench/speed.blood` on commit `a9c4487` and on this change, in turns, nine runs each, in ns:

| | Before | After |
|---|---|---|
| `ask` | 1,248-1,439 | 235-291 |
| `send`, mailbox of 8 | 37-45 | 47-53 |
| `send`, mailbox of 1,024 | 36-47 | 52-61 |
| `spawn` and stop | 2,475-2,621 | 2,516-2,807 |

The same benchmark on a Mac mini (M4, 4 fast and 6 efficient cores, macOS 26.6.2, Blood 0.0.25, commit `be36740`), nine runs each. The first run of each program had slower `send`s, up to 65, and is left out of those two rows:

| | Before | After |
|---|---|---|
| `ask` | 589-624 | 200-221 |
| `send`, mailbox of 8 | 26-28 | 31-34 |
| `send`, mailbox of 1,024 | 14-15 | 13-15 |
| `spawn` and stop | 1,134-1,226 | 1,129-1,223 |

So `ask` gains less there, about three times. `send` with a small mailbox is slower on both machines, so that isn't noise.

`send` depends on the program around it. The same function took 13 ns in one program and 50 in another, always the same in each. We didn't find out why; it isn't which cores the threads run on. So compare two versions only with the same benchmark.

**More askers than cores.** With 12 askers on 2 cores and one actor, an outside review measured 1,619-1,921 ns with checks and 3,569-4,349 without. On a single core the two were about equal: 13,099-18,244 and 12,927-16,394.

**Evidence.** `blood build bench.speed.main -o /tmp/speed && /tmp/speed`. All of this ran on a Ryzen 5 6600H (12 threads), Linux, Blood 0.0.25, load average about 4 for the small programs and 3 for the table, on top of commit `a9c4487`. The tests are `a question can time out` and everything that uses `ask`.
