---
kind: decision
description: Why an actor is a starting state and a function, and not a type that implements a trait.
paths: [lib.blood]
checked: 58cb141
---

# 1. An actor is a state and a function

**Context.** The first version had `trait Actor<M>` with `handle` and `stopped`. Blood's trait methods can't declare `needs`, so no handler could print, read a file or use any service. A callback can: the function that passes it declares the services.

**Decision.** `spawn` takes the state and `handle: (mut S, move M) -> ()`. There is no `Actor` trait.

**Consequences.**

- Handlers use services, which must be `shareable`.
- Types are inferred at most calls, and an actor can be a function or a block.
- The state must be a type Blood can drop. The trait also allowed `linear` state, released in `stopped`. An actor that used it to own another actor's `Ref` now borrows it from the block around it.

**Evidence.** Test `a handler can use a service`, and `examples/pipeline.blood`.
