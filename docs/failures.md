# When things fail

## The four errors

| `pulse.Error` | Meaning | Was the message handled? |
|---|---|---|
| `Stopped` | The actor had already stopped | No |
| `Declined` | The actor said no, or it was cancelled before it got to the question | The handler may have seen it |
| `Cancelled` | Your own task was cancelled | Unknown: the actor may still handle it |
| `TimedOut` | `ask_timeout` gave up waiting | Unknown: the actor may still handle it, and its answer is dropped |

`send` fails with `Stopped` or `Cancelled`. `ask` can also fail with `Declined`, and `ask_timeout` with any of them:

```blood
fn ask_secret(r: pulse.Ref<Msg>) -> str {
    match try r.ask<Msg, u64>({ move reply => Msg.Secret(reply) }) {
        .Ok(n) => "the answer is $n",
        .Err(.Declined) => "it said no",
        .Err(.Stopped) => "it had stopped",
        .Err(.TimedOut) => "no answer in time",
        .Err(.Cancelled) => "we were cancelled",
    }
}
```

This is from [`examples/busy.blood`](../examples/busy.blood).

## A busy actor

`send` waits while the mailbox is full. `try_send` never waits: it hands the message back, so you can retry or decline it.

```blood
fn offer(r: pulse.Ref<Msg>) -> str {
    match r.try_send(Msg.Work) {
        .Ok(_) => "queued",
        .Err(.Full { item }) => {
            pulse.Message.decline(move item)
            "busy, try later"
        },
        .Err(.Closed { item }) => {
            pulse.Message.decline(move item)
            "stopped"
        },
    }
}
```

## A fresh start

An actor whose state may be broken can go on with a new one. Put the work in a function that `fails`, and replace the state when it does. The actor keeps its address and its queue:

```blood
fn handle(mut link: Link, move msg: Msg, me: pulse.Me<Msg, Link>) {
    // Messages that were queued before the stop still come.
    if link.failures == LIMIT { return pulse.Message.decline(move msg) }
    if (try send(mut link, move msg)) is .Err(_) {
        link = Link { sent: 0, failures: link.failures + 1 }
        if link.failures == LIMIT { me.stop() }
    }
}
```

- `send` has to answer or decline before it fails. If it forgets the `Reply`, the program doesn't compile.
- Count the failures in the state, and give up at some point. `me.stop()` is for a `pool_with` actor, and whoever [watches](patterns.md#know-when-an-actor-ends) it hears that it ended. This count never goes down: set it back to 0 after a success if only failures in a row matter.
- Don't sleep before the fresh start. A handler that waits holds a worker, and other actors may need it.
- A state that holds addresses or replies can't be overwritten. Swap it with `std.mem.swap`, then release the old one.

This is from [`examples/restart.blood`](../examples/restart.blood). A crash, such as a division by zero, still ends the whole program.

## Cancelled tasks

Blood cancels a task when, for example, another branch of a `race` wins. An actor started inside it then:

1. finishes the message it is handling;
2. refuses new messages;
3. declines the queued ones, so nobody waits for an answer that can't come;
4. with `pulse.pool_with`, releases its state, and the answers it still owed with it.

Only a question tells its sender. A plain message that was already queued is dropped, although its `send` succeeded. When you need to know that a message was handled, make it a question.

An actor that is waiting for a message notices the cancellation at the latest when its `spawn` or `pool` block ends. A handler that never returns can't be cancelled.

## Crashes

A trap, such as a division by zero or an overflow, ends the whole program with exit code 101. The other actors don't get to finish. pulse can't restart an actor, because Blood can't contain a trap yet ([blood#3113](https://github.com/anomalyco/blood/issues/3113)).

For failures you expect, make them part of the conversation: answer with a `Result`, or decline.

## `unsupported budget` when you build

Blood gives up on types that nest too deep. In pulse that happens when too many types of actors know each other, which means that the messages of one hold the address of the next. `blood check` doesn't notice.

| Types that hold each other's addresses | |
|---|---|
| Two or three, in any direction | Fine |
| Four in a row, where the last holds none | Fine |
| Four in a ring, or five in a row | Refused |

Holding the address of your own type costs nothing more, and neither does knowing many types that hold no addresses. A `Reply<u64>` or another plain answer doesn't count. A `RefReply` counts for more than a `Ref`: two types that ask each other for addresses are fine, three are refused. Large types of your own around an address count too.

If you hit it, put some of the actors in one pool, with one `enum` for their messages and one for their states. We reported the limit as [blood#10050](https://github.com/anomalyco/blood/issues/10050).

## Deadlocks

These wait forever:

- an actor that asks itself;
- two actors that ask each other;
- an actor that sends to itself while its mailbox is full;
- an `ask` whose `Reply` travels on in messages, or stays in a state, and is never answered. If an actor of a pool asks, the pool never ends;
- a [pool](patterns.md#thousands-of-actors) where every worker runs a handler that waits for another actor of that pool, in `ask` or in `send` to a full mailbox. With one worker, a single such handler is enough. Many actors that answer the same one need a mailbox with room for all their answers.

Let messages flow in one direction, and answer with `Reply` instead of sending back. Where you can't be sure, ask with a limit: `r.ask_timeout(std.time.millis(50), { move reply => ... })`. It ends the wait of the one who asks, not the work of the actor. The limit isn't exact: while the mailbox is full, it runs over by about 6%, and more below 10 ms. Tasks waiting in `send` also get the free places first, so with a mailbox that is always full, a short limit often fails.
