---
kind: module
description: How spawn, ask and the pool work inside, and the invariants a change must keep.
paths: [lib.blood, lib_tests.blood, pool.blood, pool_tests.blood, pool_with_tests.blood]
checked: 52f8fba
---

# Design

`lib.blood` holds `spawn`, `Ref`, `Reply` and `Error`. It arranges Blood's `Channel`, `scope` and `fork`; the one mechanism of its own is the slot an answer arrives in. `pool.blood` holds the pool, which is a scheduler.

## What happens in `spawn`

1. It makes two channels. The **mailbox** carries messages. The **seat** has room for one item and carries the state to the task, because `fork` can't take ownership of a value.
2. `scope` forks `drive`, then runs the block with a borrowed `Ref`.
3. `drive` takes the state from the seat and calls the handler until the mailbox is closed and empty.
4. When the block returns, `spawn` closes the mailbox and joins the task.
5. It frees both channels. A task that never ran would leave its messages there, so they are declined.

A `Ref` wraps a `Way` to its actor: a `Sink`, the sending end of a mailbox, or the `Door` of an actor in a pool.

## What happens in `ask`

1. It makes a `Slot`, shared by two owners: the asker and the `Reply`. Whoever lets go last frees it, so a late answer has somewhere to go.
2. The asker checks `state` up to `CHECKS` times. If there is still no answer, it changes `PENDING` to `ASLEEP` and sleeps on `wake`.
3. `fill_slot` stores the answer, then swaps `state` to `ANSWERED`. Only if it was `ASLEEP` does it call `wake`, which costs a system call.

The swap decides who came first. If the asker's change to `ASLEEP` fails, the answer is there. If it succeeds, the swap sees it and wakes the asker. `wake` stays set, so a wakeup just before the sleep isn't lost. [Decision 6](decisions/0006-answers-without-sleeping.md) has the reasons and the numbers.

## What happens in a pool

![A message goes into its actor's inbox. The actor joins the line. A free worker takes it, handles the whole inbox and puts the state back.](../docs/assets/pool.svg)

1. `Pool.start` puts the state in a **seat** and makes an **inbox**. Seats are on 64 shelves, each with its lock.
2. A message goes in the inbox. If the actor was idle, `enter` marks it `queued`, counts it in `busy`, and puts its **turn** in the **line**.
3. `call_worker` wakes a sleeping worker, unless one is already `searching`.
4. A worker takes the turn. `run` swaps out the whole inbox, takes the state from its seat, and calls the handler with no lock held.
5. If more messages came meanwhile, the actor goes back to the end of the line. If not, it's idle again and `busy` goes down.

**One worker searches at a time.** It looks up to `LOOKS` times, then sleeps on `bell`. When it finds a turn it stops searching, and rings for another worker only if there's more. So a light load keeps few workers awake.

**No lost wakeup.** Whoever adds a turn does so, then reads `asleep`. A worker adds itself to `asleep`, then looks at the line once more. Both sides have a fence in between, so at least one sees the other.

**The end.** `settle` waits until `busy` is 0. `close_all` closes the inboxes, which gives nothing new to do except what slipped in meanwhile, so `settle` runs once more. Then `bell` is closed and the workers leave. A cancelled worker closes every inbox and releases the idle states before it leaves.

**`pool_with`** is the same pool. Each worker lends its `Me` to the handler, with the current turn in it. `release` frees a state in two places: `vacate`, when an actor ends, and `empty_seats`, for those that are left. `pool` passes a `release` that does nothing.

## Invariants

| Must stay true | Because | Test |
|---|---|---|
| Whatever is queued before `stop` is handled | `Channel.recv` hands out queued items after a close | `an actor finishes its queue and can message another` |
| `drive` closes the mailbox itself, then declines the rest | Cancellation ends its loop while the mailbox is still open | `a cancelled actor closes its mailbox instead of losing messages` |
| The seat is read with `try_recv` | A cancelled task finds `recv` closed, even though the state is there. Inferred, not tested | none |
| A caller that was cancelled gets `Cancelled`, never `Stopped` or `Declined` | A cancelled task sees every channel as closed, which looks like the actor's doing. `cancelled_or` tells them apart | `a cancelled caller is told so, not that the actor declined`, `a cancelled caller never hears Declined`, `a cancelled ask says Cancelled, not TimedOut` |
| The answer is stored before `state` says `ANSWERED` | The asker takes it as soon as it sees that | `messages all arrive through a tiny mailbox` |
| A slot is used for one question | A late answer must not reach the next one | `a question can time out` |

For the pool:

| Must stay true | Because | Test |
|---|---|---|
| An actor has at most one turn, in the line or with a worker | Its state would be in two hands. `queued` changes only under the inbox's lock | `a pool runs many actors`, under `--tsan` |
| Joining the line never waits | Workers join it too, and could all wait for each other | `one actor can message more actors than the line holds` |
| While something is in the spill list, new turns go there | An actor that never rests would pass the others | `an actor that never rests doesn't hold up a full line` |
| `busy` goes up before the turn is in the line, and down only when the inbox was seen empty | The pool would end with work left | `a pool ends once its actors have nothing left to say` |
| A state is taken out of its seat before it's released | It would be released twice | `a cancelled tree is finished`, `an actor started too late is finished` |
| Only a turn ends an actor that has one | Its handler may still give out an address | `an actor can always give its own address` |
| An actor started while the pool ends refuses messages | Nobody may be left to handle them | `a closed pool starts closed actors` |
| Whoever stops waiting for room takes its flag back | Flags would pile up in the inbox of a stuck actor | `cancelled senders leave nothing in a full inbox` |
| A cancelled worker closes every inbox and releases the idle states | Askers would wait for an actor nobody runs | `a cancelled pool refuses and declines`, `a cancelled pool pays its debts`, `a worker that leaves late still pays the debts` |

Most tests exist twice, `fibers:` and `threads:`, on the same `check_` function. The fiber ones take a seed, and each seed is another order of the tasks. Cancellation is tested mostly on threads, because `scope_cancelled` doesn't see it under fibers ([blood-issues.md](blood-issues.md)).
