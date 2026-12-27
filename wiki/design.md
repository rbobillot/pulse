---
kind: module
description: How spawn, the mailbox and the seat fit together in lib.blood, and the invariants a change must keep.
paths: [lib.blood, lib_tests.blood]
checked: 58cb141
---

# Design

All of pulse is `lib.blood`. It adds no thread, lock or queue of its own: it arranges Blood's `Channel`, `scope` and `fork`.

## What happens in `spawn`

1. It makes two channels. The **mailbox** carries messages. The **seat** has room for one item and carries the state to the task, because `fork` can't take ownership of a value.
2. `scope` forks `drive`, then runs the block with a borrowed `Ref`.
3. `drive` takes the state from the seat and calls the handler until the mailbox is closed and empty.
4. When the block returns, `spawn` closes the mailbox and joins the task.
5. It frees both channels. A task that never ran would leave its messages there, so they are declined.

`Ref` and `Reply` each wrap a `Sink`, the sending end of a channel. `ask` makes a channel for one answer, wraps its sink in a `Reply`, and waits.

## Invariants

| Must stay true | Because | Test |
|---|---|---|
| Whatever is queued before `stop` is handled | `Channel.recv` hands out queued items after a close | `an actor finishes its queue and can message another` |
| `drive` closes the mailbox itself, then declines the rest | Cancellation ends its loop while the mailbox is still open | `a cancelled actor closes its mailbox instead of losing messages` |
| The seat is read with `try_recv` | A cancelled task finds `recv` closed, even though the state is there. Inferred, not tested | none |
| A caller that was cancelled gets `Cancelled`, never `Stopped` or `Declined` | A cancelled task sees every channel as closed, which looks like the actor's doing. `cancelled_or` tells them apart | `a cancelled caller is told so, not that the actor declined` |
| A `Reply` that is released without an answer ends the wait | Releasing the last sink closes the answer channel | `a declined question says so` |

Most tests exist twice, `fibers:` and `threads:`, on the same `check_` function. Cancellation is tested on threads only.
