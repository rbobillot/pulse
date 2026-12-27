---
kind: module
description: How spawn, the mailbox and the seat fit together in lib.blood, and the invariants a change must keep.
paths: [lib.blood, lib_tests.blood]
checked: 58cb141
---

# Design

All of pulse is `lib.blood`. It arranges Blood's `Channel`, `scope` and `fork`. The one mechanism of its own is the slot an answer arrives in.

## What happens in `spawn`

1. It makes two channels. The **mailbox** carries messages. The **seat** has room for one item and carries the state to the task, because `fork` can't take ownership of a value.
2. `scope` forks `drive`, then runs the block with a borrowed `Ref`.
3. `drive` takes the state from the seat and calls the handler until the mailbox is closed and empty.
4. When the block returns, `spawn` closes the mailbox and joins the task.
5. It frees both channels. A task that never ran would leave its messages there, so they are declined.

`Ref` wraps a `Sink`, the sending end of the mailbox.

## What happens in `ask`

1. It makes a `Slot`, shared by two owners: the asker and the `Reply`. Whoever lets go last frees it, so a late answer has somewhere to go.
2. The asker checks `state` up to `CHECKS` times. If there is still no answer, it changes `PENDING` to `ASLEEP` and sleeps on `wake`.
3. `fill_slot` stores the answer, then swaps `state` to `ANSWERED`. Only if it was `ASLEEP` does it call `wake`, which costs a system call.

The swap decides who came first. If the asker's change to `ASLEEP` fails, the answer is there. If it succeeds, the swap sees it and wakes the asker. `wake` stays set, so a wakeup just before the sleep isn't lost. [Decision 6](decisions/0006-answers-without-sleeping.md) has the reasons and the numbers.

## Invariants

| Must stay true | Because | Test |
|---|---|---|
| Whatever is queued before `stop` is handled | `Channel.recv` hands out queued items after a close | `an actor finishes its queue and can message another` |
| `drive` closes the mailbox itself, then declines the rest | Cancellation ends its loop while the mailbox is still open | `a cancelled actor closes its mailbox instead of losing messages` |
| The seat is read with `try_recv` | A cancelled task finds `recv` closed, even though the state is there. Inferred, not tested | none |
| A caller that was cancelled gets `Cancelled`, never `Stopped` or `Declined` | A cancelled task sees every channel as closed, which looks like the actor's doing. `cancelled_or` tells them apart | `a cancelled caller is told so, not that the actor declined`, `a cancelled caller never hears Declined`, `a cancelled ask says Cancelled, not TimedOut` |
| The answer is stored before `state` says `ANSWERED` | The asker takes it as soon as it sees that | `messages all arrive through a tiny mailbox` |
| A slot is used for one question | A late answer must not reach the next one | `a question can time out` |

Most tests exist twice, `fibers:` and `threads:`, on the same `check_` function. The fiber ones take a seed, and each seed is another order of the tasks. Cancellation is tested mostly on threads, because `scope_cancelled` doesn't see it under fibers ([blood-issues.md](blood-issues.md)).
