---
kind: decision
description: Why there is no registry of names in pulse, how an answer can be an address, and why that is a type of its own.
paths: [lib.blood, ref_reply_tests.blood, examples/directory.blood]
checked: 3aa266b
---

# 13. An actor keeps the names

The limit under "Accepted" is mostly gone: [decision 14](0014-depth.md).

**Context.** "Give me the actor for room 42", starting it if there is none ([#10](https://github.com/rbobillot/pulse/issues/10)). The lobby example could already do it, but every message had to go through the lobby: it couldn't give you the address, because an answer nobody takes was simply dropped, and Blood refuses that for a `Ref`.

**Decision.**

- **No registry.** An actor with a table does it, and decides by itself what a name is, when to start an actor, and who may ask. `me.watch` tells it when to forget one.
- **`ask_ref` asks for an address.** If the asker was cancelled, the last one to let go of the slot releases it. There's no way to forget it: Blood checks that both sides do it.
- **Its reply is a `RefReply<M>`**, not a `Reply<Ref<M>>`. We tried that first. The reply would have to carry a function that frees the answer, and Blood lets no function cross to another thread.
- **Not a trait either.** A reviewer showed that one with a function to free an answer works too, also for an `Option<Ref<M>>` or a list. But it's one more thing to learn, and plain answers would still need the other reply. For "there is none", a directory can `decline`. If somebody needs a list of addresses, this is the way.
- **No `ask_ref_timeout`** until somebody needs it.

**A stopped actor can be handed out**, until its news reaches the directory. It can't be avoided, only made shorter: an actor can stop right after you got its address. Sending there says `Stopped`, and you ask again.

**Learned on the way.** In the first version of the example, a `Close` message ended the room. In 2 of 200 runs a post got in before it, and was handled. `r.stop()` refuses at once. The second version asked again whenever it heard `Stopped`. A review found that it would never end if the directory itself had stopped.

**Measured** on the PC, 2026-12-27: `ask` takes 268 ns, against 270 to 275 in two copies of 0.4.0. It uses the same slot, so it could have become slower.

**Accepted.** The messages of the actors you look up can't hold addresses themselves, because of [a limit in Blood](../backlog.md).
