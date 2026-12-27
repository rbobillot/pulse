---
kind: state
description: Work not started, with what is known about each item.
paths: []
checked: 52f8fba
---

# Backlog

- **An answer that is an address.** "Give me the room called blood" can't be asked: a `Reply<Ref<M>>` doesn't compile, because an answer is dropped when the asker gave up. It would need a way to release it, as `Message.decline` does for messages.
- **What conventional actor systems have**: names ([#10](https://github.com/rbobillot/pulse/issues/10)). A workflow engine could come after ([#11](https://github.com/rbobillot/pulse/issues/11)).
- **More than 32 workers**, and no forks written out by hand, once Blood compiles a `fork` in a loop ([blood-issues.md](blood-issues.md#a-fork-in-a-loop)). Try again when blood#723 is released.
- **Notice a pool where every worker waits.** It hangs today, as [documented](../docs/failures.md#deadlocks). The likeliest way there is many children answering one parent: with 4 workers and a mailbox of 8, eleven children were fine and twelve hung nearly every time.
- **Find out why the speed of `send` varies** from 13 to 50 ns between programs with the same source, and got slower with decision 6 ([decision 6](decisions/0006-answers-without-sleeping.md)).
- **Supervision.** Blocked until Blood can contain a trap ([blood-issues.md](blood-issues.md)).
- **Pass on failures from the `spawn` block**, so that `r.send(..)?` works there. Blocked by Blood: see [blood-issues.md](blood-issues.md).
- **`unwatch`.** Without it, a long-lived actor collects entries of watchers that ended ([decision 10](decisions/0010-news-of-actors-that-ended.md)). It could also drop those by itself.
- **Two types of messages that hold each other's addresses.** Blood refuses them with `unsupported budget`, since `pool_with` exists. One type with many of its own is fine. The walk through our types may be shorter with fewer ways from a `Ref` to its message.
- **Taking back a reminder**, or a watch. An actor that sets a new one for each message collects them until they are due. The tickets of an actor that ended stay in the heap until then, too.
