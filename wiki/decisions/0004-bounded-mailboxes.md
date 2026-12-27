---
kind: decision
description: Why every mailbox has a size that the caller chooses.
paths: [lib.blood]
checked: 52f8fba
---

# 4. Every mailbox has a fixed size

**Context.** Blood's `Channel` can also grow without end, with a capacity of 0. A sender faster than its actor would then fill the memory, slowly and out of sight.

**Decision.** `spawn` requires `capacity > 0`. `send` waits when the mailbox is full, `try_send` hands the message back.

**Consequences.**

- A fast sender slows down to the pace of the actor.
- An actor that sends to itself can block on its own full mailbox. [The docs](../../docs/failures.md#deadlocks) say so.
- There is no default size: we have measured nothing that would justify one.

**Evidence.** Test `messages all arrive through a tiny mailbox`: a hundred messages, room for two.
