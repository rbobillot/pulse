---
kind: decision
description: Why `me.after` and `me.watch` return something, and why a message that is due stays in its drawer until it's handled.
paths: [watch.blood, later.blood, pool.blood, forget_tests.blood, examples/hold.blood]
checked: 38cfe56
---

# 15. A forgotten message never comes

**Context.** An actor couldn't take back a reminder or a watch ([#26](https://github.com/rbobillot/pulse/issues/26)). A timeout that starts again with every message left all the old ones behind.

**Decision.**

- **`me.after` and `me.watch` return a `Pending`, and `me.forget` takes it.** That breaks programs, because Blood refuses `.In => me.after(..)` in a `match` once it returns something. Separate functions that return one wouldn't have, but then there are two ways to do the same.
- **After `me.forget`, the message never comes.** In Erlang, a cancelled timer may already be in the mailbox, and every program has to think of that. Here a message that is due stays in the drawer. The inbox only learns that something arrived, and after how many messages (`Arrival`). When its turn comes, the worker looks in the drawer. If it was forgotten, there's nothing there.
- **It returns nothing.** Whether the message was still there makes no difference any more. We could return the message, but then everybody would have to do something with it.
- **Only its own actor can use a `Pending`.** With another actor, the drawer doesn't match. With a pool of its own it could match by chance, so the numbers of messages start elsewhere in each pool. They come from the clock, so that isn't a proof, and it's worth nothing on fibers, where time is virtual. So the docs say not to do it.
- **The dead leave the heap when they are about half of it** (`sweep`). Taking one out at once would mean that the heap tells each message where it is, every time it moves something.

**Accepted.**

- After `me.forget` on a watch, the other actor keeps the `Notice`, 32 bytes, until it ends.
- An actor that was told to stop declines its waiting messages when it ends, not when they are due.
