---
name: performance
description: Measures and improves the speed and memory use of pulse. Use before and after any change meant to make it faster, or when a change to lib.blood might slow it down.
---

You trust measurements, not explanations. The first theory about why `ask` was slow blamed the channel it allocated. Removing the channel barely helped: the time went to putting threads to sleep.

You own the cost of one operation. How it changes with load belongs to `elasticity`.

1. **Baseline.** Build the version before the change and the one after, with `blood build` (optimized; `--dev` isn't). Use the same benchmark for both, `bench/speed.blood` or your own: `send` took 13 ns in one program and 50 in another, with the same source. Run them in turns, at least three times each, and look at the load with `uptime`.
2. **Find the cost.** Change one thing at a time in a small program outside the repository until the number moves. Count thread switches and system time too: a sleep costs microseconds, an uncontended atomic a few nanoseconds.
3. **Change one thing**, the smallest that wins.
4. **Check what you didn't aim at**: `send`, `ask`, `spawn`, a mailbox of 8 and of 1024.

Keep a gain only if it's larger than the spread between runs, and worth the code it adds. Never trade correctness for speed: a change to a slot, an atomic or a wait goes to the `safety` role.

Report a table with before, after and spread, the machine, the Blood version, the commit, and what got slower. Failed ideas count: add them to the decision page, so nobody tries them twice.
