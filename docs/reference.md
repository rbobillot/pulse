# Reference

Everything is in [`lib.blood`](../lib.blood). For the exact signatures of the version you have, run `blood map pulse --docs`.

## Start an actor

**`pulse.spawn(state, capacity, handle) { r => ... }`** runs an actor while the block runs, then stops it, waits for it, and returns the block's result.

| Argument | |
|---|---|
| `state` | The starting state, moved into the actor |
| `capacity` | How many messages can wait. Must be more than 0: Blood refuses a 0 it can see, and traps on one it can't |
| `handle` | `(mut state, move msg)`: called for one message at a time |
| the block | Gets the address, a `pulse.Ref` |

It needs `std.tasks.Tasks`.

## Messages

**`pulse.Message`** is the trait each message type implements. Its one function, `decline(move msg)`, gives up on a message that no actor will handle.

## `pulse.Ref<M>`: an address

| Call | What it does | Fails with |
|---|---|---|
| `r.send(msg)` | Queues `msg`, and waits while the mailbox is full. Declines `msg` if it can't be queued | `Stopped`, `Cancelled` |
| `r.try_send(msg)` | Queues `msg` if there is room now | Returns `.Err(.Full { item })` or `.Err(.Closed { item })` with the message |
| `r.ask({ move reply => ... })` | Queues the question the block builds, and waits for the answer | `Stopped`, `Declined`, `Cancelled` |
| `r.ask_timeout(timeout, { move reply => ... })` | The same, but gives up after about `timeout`, a `std.time.Duration` | The same, and `TimedOut` |
| `r.stop()` | No new messages. The actor handles the queued ones, then ends | |
| `r.share()` | Another address for the same actor | |
| `r.release()` | Gives up an address you got from `share` | |

The address that `spawn` hands you is only lent: don't release it.

## `pulse.Reply<T>`: one answer

| Call | What it does |
|---|---|
| `reply.send(answer)` | Answers the question |
| `reply.decline()` | Refuses: the one who asked gets `Declined` |

A `Reply` must be used exactly once. The compiler checks it.

## `pulse.Error`

`Stopped`, `Declined`, `Cancelled` or `TimedOut`. [When things fail](failures.md#the-four-errors) explains each one.
