---
kind: decision
description: Why the pool's line holds numbers with gaps, and why waiting messages are in drawers on the shelves. It keeps the type of an address shallow enough for Blood, and it's faster.
paths: [pool.blood, watch.blood, later.blood, depth_tests.blood]
checked: f496aef
---

# 14. An address holds no more types than it needs

**Context.** Blood refused messages with the address of an actor whose messages hold addresses too, with `unsupported budget` ([#23](https://github.com/rbobillot/pulse/issues/23)). It follows a type through 64 levels and no further (`MAX_TYPE_DEPTH`, [blood#10050](https://github.com/anomalyco/blood/issues/10050)). A `Vec` alone is three. A pool took about 30, and each address on the way 22, so there was room for one.

**Decision.** An address leads to an inbox. Whatever else depends on the type of the message moves out of its way.

- **The line holds the numbers of seats**, not inboxes. A worker finds the inbox and the state with the number, under one lock. The number can't lead to a new actor: a seat is freed by its own turn, which closes the inbox, and an actor with a closed inbox and nothing queued never joins the line again.
- **Messages that wait for news or for the clock are in a `Drawer`**, on the shelf of their actor. They were in the `Aside` of the inbox, which was the deepest way from an address back to a message. The worker that delivers one knows the shelves anyway.
- **A drawer is emptied under the lock that frees the seat.** Otherwise a late ticket could bring a message to the next actor there. The drawer then goes to whoever needs one next on that shelf.
- **The inbox knows the number of its drawer.** It fits in 4 bytes that the flags left free. We first kept it in the `Aside`, and setting a reminder took 230 ns instead of 135: one more allocation, and two more locks.

**What builds now**, with states that hold the same addresses as the messages:

| Who holds whose address | Before | Now |
|---|---|---|
| One type its own, or that of types that hold none | Yes | Yes |
| Two types each other's | No | Yes, also with `RefReply` |
| Three in a ring, or four in a row | No | Yes |
| Four in a ring, or five in a row | No | No |

**The first change alone wasn't enough.** With it, two types that know each other did build, as long as their states were numbers. With addresses in the states, they were refused again.

**Each place in the line has a gap.** With only numbers in it, four workers on the Mac took 120 ns for a message instead of 110. The places had shrunk from 24 to 16 bytes, so more of them shared a cache line, and whoever used one slowed down the others. They had done so in 0.5.0 as well. Now each place is 128 bytes, a whole line on Apple's processors. We tried 24, 64 and 128 bytes. With a line of 1,024 or 2,048 places instead of 4,096, two workers were often slow again. An array as the gap was, too, and we don't know why. So the gap is 14 fields.

**Measured** on 2026-12-28 against 0.5.0, two builds of each, with `bench/crowd.blood` and `bench/memory.blood`.

| | 0.5.0 | Now |
|---|---|---|
| A message on the Mac, 2 workers | 204 to 265 ns | 72 to 78 ns |
| The same, 4 workers | 82 to 118 ns | 74 to 75 ns |
| Unused actor, and one after its first message, PC | 169 and 235 bytes | The same |

These are the best and the worst of 14 runs. With one worker, a message takes 76 to 215 ns in either version, too much to tell them apart. On the PC there's no difference beyond that between two copies of one program. Actors from `spawn` don't use the line. Setting a reminder takes as long as before.

**Accepted.**

- The line of a pool can take 512 KB, as its places get used, instead of 96. Opening a pool still takes 60 µs.
- `me.watch` and `me.after` lock a shelf while they hold the inbox. Nobody may do it the other way round.
- In a cancelled pool, one worker can tell the watchers of an actor while another is about to decline what is in its drawer. Usually the declines come first. Each still happens once. A review found this.
