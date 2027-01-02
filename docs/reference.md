# Reference

`spawn`, `Ref`, `Reply` and `Error` are in [`lib.blood`](../lib.blood), the pool in [`pool.blood`](../pool.blood), `me.watch` in [`watch.blood`](../watch.blood), and `me.after` in [`later.blood`](../later.blood). For the exact signatures of the version you have, run `blood map pulse --docs`.

## Start an actor

**`pulse.spawn(state, capacity, handle) { r => ... }`** runs an actor while the block runs, then stops it, waits for it, and returns the block's result.

| Argument | |
|---|---|
| `state` | The starting state, moved into the actor |
| `capacity` | How many messages can wait. Must be more than 0: Blood refuses a 0 it can see, and traps on one it can't |
| `handle` | `(mut state, move msg)`: called for one message at a time |
| the block | Gets the address, a `pulse.Ref` |

It needs `std.tasks.Tasks`.

**`pulse.pool(workers, capacity, handle) { pool => ... }`** runs many actors on `workers` tasks, 32 at most even if you ask for more. `std.tasks.Tasks.width()` is a good number. `capacity` and `handle` are as in `spawn`. When the block returns, the pool waits until every actor has handled its messages, ends them all, and returns the block's result.

**`pool.start(state)`** starts one actor and returns its address, a `pulse.Ref`. This one is yours: release it. The actor ends when you call `stop`, when its last address is released, or with the pool. In each case, it first handles what is queued.

**`pulse.pool_with(workers, capacity, handle, release) { pool => ... }`** is a pool whose states can hold a `Ref` or a `Reply`, and whose actors can start others.

| Argument | |
|---|---|
| `handle` | `(mut state, move msg, me)`: called for one message at a time |
| `release` | `(move state)`: called once for each actor, when it ends. Only release and decline there |

`me` is a `pulse.Me`, lent for one message:

| Call | What it does |
|---|---|
| `me.start(state)` | Starts another actor and returns its address. Release it |
| `me.address()` | The address of this actor. Release it |
| `me.stop()` | The same as `r.stop()`, for this actor |
| `me.watch(other, msg)` | Sends `msg` to this actor when `other`'s ends, or at once if it already did. `other` is any `pulse.Ref`. Returns a `pulse.Pending` |
| `me.after(delay, msg)` | Sends `msg` to this actor when `delay`, a `std.time.Duration`, has passed. Returns a `pulse.Pending` |
| `me.forget(pending)` | Declines that `msg` if it hasn't been handled yet. After this it never comes |

## Messages

**`pulse.Message`** is the trait each message type implements. Its one function, `decline(move msg)`, gives up on a message that no actor will handle.

## `pulse.Ref<M>`: an address

| Call | What it does | Fails with |
|---|---|---|
| `r.send(msg)` | Queues `msg`, and waits while the mailbox is full. Declines `msg` if it can't be queued | `Stopped`, `Cancelled` |
| `r.try_send(msg)` | Queues `msg` if there is room now | Returns `.Err(.Full { item })` or `.Err(.Closed { item })` with the message |
| `r.ask({ move reply => ... })` | Queues the question the block builds, and waits for the answer | `Stopped`, `Declined`, `Cancelled` |
| `r.ask_timeout(timeout, { move reply => ... })` | The same, but gives up after about `timeout`, a `std.time.Duration` | The same, and `TimedOut` |
| `r.ask_ref({ move reply => ... })` | The same as `ask`, for an answer that is an address. `reply` is a `pulse.RefReply`. Release what you get | `Stopped`, `Declined`, `Cancelled` |
| `r.stop()` | No new messages. The actor handles the queued ones, then ends | |
| `r.share()` | Another address for the same actor | |
| `r.release()` | Gives up an address you got from `share`, `start` or `me.address()` | |

The address that `spawn` hands you is only lent: don't release it.

## `pulse.Reply<T>`: one answer

| Call | What it does |
|---|---|
| `reply.send(answer)` | Answers the question |
| `reply.decline()` | Refuses: the one who asked gets `Declined` |

A `Reply` must be used exactly once. The compiler checks it.

**`pulse.RefReply<M>`** is the same for an answer that is a `pulse.Ref<M>`, from `ask_ref`. What you `send` belongs to the one who asked.

## `pulse.Error`

`Stopped`, `Declined`, `Cancelled` or `TimedOut`. [When things fail](failures.md#the-four-errors) explains each one.
