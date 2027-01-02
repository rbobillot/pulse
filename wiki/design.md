---
kind: module
description: How spawn, ask and the pool work inside, and the invariants a change must keep.
paths: [lib.blood, lib_tests.blood, ref_reply_tests.blood, pool.blood, pool_tests.blood, pool_with_tests.blood, watch.blood, watch_tests.blood, later.blood, later_tests.blood, depth_tests.blood, forget_tests.blood]
checked: 38cfe56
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

`ask_ref` does the same for an address. `drop_slot` gets a function that frees an answer nobody took: nothing to do for `ask`, `release` for `ask_ref`.

## What happens in a pool

![A message goes into its actor's inbox. The actor joins the line. A free worker takes it, handles the whole inbox and puts the state back.](../docs/assets/pool.svg)

1. `Pool.start` puts the state in a **seat** and makes an **inbox**. Seats are on 64 shelves, each with its lock.
2. A message goes in the inbox. If the actor was idle, `enter` marks it `queued`, counts it in `busy`, and puts the number of its seat in the **line**.
3. `call_worker` wakes a sleeping worker, unless one is already `searching`.
4. A worker takes the number, and with it the state and a share of the inbox: that's the actor's **turn**. `run` swaps out the whole inbox and calls the handler with no lock held.
5. If more messages came meanwhile, the actor goes back to the end of the line. If not, it's idle again and `busy` goes down.

Each place in the line fills a cache line, or two on a PC, so that workers next to each other don't slow each other down ([decision 14](decisions/0014-depth.md)).

**One worker searches at a time.** It looks up to `LOOKS` times, then sleeps on `bell`. When it finds an actor it stops searching, and rings for another worker only if there's more. So a light load keeps few workers awake.

**No lost wakeup.** Whoever adds an actor does so, then reads `asleep`. A worker adds itself to `asleep`, then looks at the line once more. Both sides have a fence in between, so at least one sees the other.

**The end.** `settle` waits until `busy` is 0. `close_all` closes the inboxes, which gives nothing new to do except what slipped in meanwhile, so `settle` runs once more. Then `bell` is closed and the workers leave. A cancelled worker closes every inbox and releases the idle states before it leaves.

**`pool_with`** is the same pool. Each worker lends its `Me` to the handler, with the current turn in it. `release` frees a state in two places: `vacate`, when an actor ends, and `empty_seats`, for those that are left. `pool` passes a `release` that does nothing.

## What happens in `me.watch`

1. The message goes in the watcher's **drawer**, as a `Watch` with a number that this pool never used before. The drawer is on the same shelf as the seat, and made when first needed.
2. The other actor gets a `Notice`: the watcher's `Hub` and a `Ticket`, which says where the message is. If it had already ended, step 4 happens right here, and the rest doesn't.
3. When an actor ends, `end_actor` releases its state, then `tell_watcher` leaves a `Ticket` in each hub and calls a worker.
4. `next_turn` looks for tickets first. `deliver` finds the message in its drawer and leaves it there. It only notes in the drawer that it arrived, and after how many messages of the inbox (`Arrival`). If the drawer has another owner by then, the number at that place is another one.
5. In the actor's turn, `handle_all` takes the message out when its place comes. If `me.forget` was there first, there's none ([decision 15](decisions/0015-forget.md)).

The order of 1 and 2 matters: the other way round, the ticket could arrive before the message is there. No two inboxes are ever locked together, so actors that watch each other can't block each other. `keep_message`, `deliver_one` and `run` lock a shelf inside an inbox, and nobody does the reverse.

The inbox of every actor is kept small, because its size costs speed ([decision 10](decisions/0010-news-of-actors-that-ended.md)). What few of them need is in `Aside`. The waiting messages can't be there, or the type of an address would be too deep for Blood ([decision 14](decisions/0014-depth.md)).

## What happens in `me.after`

1. The message goes in the actor's drawer, as for a watch. Its ticket goes in `dues`, a heap sorted by time, and `next` says when the first is due.
2. A worker without work goes to `sleep`. If nobody watches the clock until `next`, it does, and writes that time in `watched`. The others sleep without a limit.
3. A worker that sets an earlier time calls one that sleeps, so that it watches until then.
4. A worker that slept or searched, and then got work, calls another one if nobody watches (`pass_clock`).
5. Whoever sees that `next` has passed, in `next_turn`, turns what is due into tickets for `deliver`.
6. `me.forget` notes the number in `dead`. Once those are about half of the heap, `sweep` takes them out.

[Decision 12](decisions/0012-reminders.md) has the reasons and the numbers.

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
| An actor is at most once in the line or with a worker | Its state would be in two hands. `queued` changes only under the inbox's lock | `a pool runs many actors`, under `--tsan` |
| Joining the line never waits | Workers join it too, and could all wait for each other | `one actor can message more actors than the line holds` |
| While something is in the spill list, new turns go there | An actor that never rests would pass the others | `an actor that never rests doesn't hold up a full line` |
| `busy` goes up before the turn is in the line, and down only when the inbox was seen empty | The pool would end with work left | `a pool ends once its actors have nothing left to say` |
| A state is taken out of its seat before it's released | It would be released twice | `a cancelled tree is finished`, `an actor started too late is finished` |
| Only a turn ends an actor that has one | Its handler may still give out an address | `an actor can always give its own address` |
| An actor started while the pool ends refuses messages | Nobody may be left to handle them | `a closed pool starts closed actors` |
| A watch is delivered or declined, once | Someone may wait for the `Reply` in it | `a watcher that ends declines what it waited to say`, `news always finds room` |
| An actor closes its inbox under the lock where it decides to end | News could revive it, and its seat would be freed twice | `news doesn't revive an actor that is ending` |
| Old news needs no ticket | The watcher could end before the ticket arrives | `old news reaches a watcher whose last address is gone` |
| An actor started in a closed pool has ended | Its watcher would wait for ever | `an actor started in a cancelled pool counts as ended` |
| While a worker sleeps and a ticket is due later, one watches the clock | A reminder would wait for a busy worker | `a reminder comes while a worker is free` |
| A pool never waits for the clock | A program could take an hour to end | `a pool doesn't wait for reminders` |
| The number of a watch is never used again | The next owner of the drawer would get its news | `news is only for the one who watched` |
| A drawer is emptied no later than its actor's seat is freed, under the same lock | A late ticket would find the message, and give it to the next actor there | `news is only for the one who watched` |
| The number of a drawer is taken out of the inbox under its lock, by whoever ends the actor | In a cancelled pool, two workers could free the drawer. Found by reading, not tested | none |
| A message that is due stays in its drawer until its actor handles it | `me.forget` promises that it never comes | `a reminder can be forgotten when it's due already` |
| `news` in the inbox is set and cleared under the inbox's lock, together with `arrived` | An actor could go idle with something to handle | `every reminder comes once` |
| Forgotten reminders leave the heap | A timeout that starts again with every message would fill the memory | `a timeout that starts again and again leaves nothing behind` |
| An actor that ends gives back its drawer | A pool that runs for long would collect them | `an actor that ends leaves its drawer to the next` |
| An address leads to no type it doesn't need | Blood refuses types that nest too deep, and only when it builds | `three types of actors can know each other`, `four types of actors can stand in a row` |
| Whoever stops waiting for room takes its flag back | Flags would pile up in the inbox of a stuck actor | `cancelled senders leave nothing in a full inbox` |
| A cancelled worker closes every inbox and releases the idle states | Askers would wait for an actor nobody runs | `a cancelled pool refuses and declines`, `a cancelled pool pays its debts`, `a worker that leaves late still pays the debts` |

Most tests exist twice, `fibers:` and `threads:`, on the same `check_` function. The fiber ones take a seed, and each seed is another order of the tasks. Cancellation is tested mostly on threads, because `scope_cancelled` doesn't see it under fibers ([blood-issues.md](blood-issues.md)).
