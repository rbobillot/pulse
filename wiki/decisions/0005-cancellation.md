---
kind: decision
description: What happens to queued messages and waiting callers when the task around an actor is cancelled.
paths: [lib.blood, lib_tests.blood]
checked: 52f8fba
---

# 5. A cancelled actor closes its own mailbox

**Context.** In a cancelled task, Blood's channels act as if they were closed. The first version had two bugs because of it, both found by a review and reproduced:

- The actor's loop ended while the mailbox was open. `send` still succeeded, and nobody handled the message.
- A cancelled caller got `Declined`, although the actor went on to handle its question.

**Decision.** After its loop, `drive` closes the mailbox and declines what is left. `Error` has a third case, `Cancelled`, chosen by `cancelled_or`.

**Consequences.**

- Nobody waits for an actor that is gone.
- `Cancelled` doesn't say whether the message was handled, because the caller can't know.
- A plain message that was queued is dropped, and its sender isn't told. [The docs](../../docs/failures.md#cancelled-tasks) say so.

**Evidence.** The three tests with `cancelled` in their name. Without either fix, the test for it fails.
