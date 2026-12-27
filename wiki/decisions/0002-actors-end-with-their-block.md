---
kind: decision
description: Why an actor can't outlive the spawn call that started it.
paths: [lib.blood]
checked: 52f8fba
---

# 2. An actor lives inside its `spawn` call

**Context.** Blood's tasks belong to a `scope`, which waits for all of them. An actor that runs freely in the background, as in Erlang, would need something outside that model.

**Decision.** `spawn` takes a block, runs the actor while the block runs, and joins it before returning.

**Consequences.**

- No actor is left behind, and all it was sent before the end is handled.
- The end of an inner `spawn` is a signal: `examples/pipeline.blood` relies on it.
- An actor for the life of a program has to wrap the main part of that program.

**Evidence.** Test `an actor finishes its queue and can message another`.
