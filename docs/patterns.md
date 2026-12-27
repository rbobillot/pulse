# Patterns

| You have | Use |
|---|---|
| To ask about something in particular | [A question that carries data](#a-question-that-carries-data) |
| Steps that follow each other | [One actor feeds another](#one-actor-feeds-another) |
| Work done in parallel, one result | [Several tasks, one actor](#several-tasks-one-actor) |
| One actor per user, room or connection | [Thousands of actors](#thousands-of-actors) |
| A final result to read | [Read the state at the end](#read-the-state-at-the-end) |

## A question that carries data

Put the data next to the reply. An account answers whether it accepts a withdrawal:

```blood
        .Withdraw { amount, reply } => {
            let accepted = amount <= balance
            if accepted { balance -= amount }
            reply.send(accepted)
        },
```

```blood
fn withdraw(from: pulse.Ref<Msg>, amount: u64) -> bool fails { pulse.Error } {
    from.ask({ move reply => Msg.Withdraw { amount, reply } })?
}
```

The check and the change happen in one message, so nobody can withdraw in between. The whole program is [`examples/bank.blood`](../examples/bank.blood).

## One actor feeds another

A handler can use the address of an actor started around it. Here a parser sends the numbers it finds to `sum`:

```blood
fn parse_into(sum: pulse.Ref<Sum>) -> u64 needs { std.tasks.Tasks, std.sys.Stdio } fails { pulse.Error } {
    let fed = pulse.spawn(0, 8, { mut skipped: u64, move line: Line =>
        let number: Option<u64> = try line.text.parse_u64()
        if number is .Some(n) {
            sum.send(Sum.Add(n)) catch { e => std.sys.Stdio.eprintln("lost $n: $e") }
        } else {
            skipped += 1
            std.sys.Stdio.eprintln("skipped $skipped: ${line.text}")
        }
    }) { parser => try feed(parser) }
    fed?
    sum.ask({ move reply => Sum.Total(reply) })?
}
```

When the inner `spawn` returns, the parser has handled every line. So the total is complete, without any extra signal. The whole program is [`examples/pipeline.blood`](../examples/pipeline.blood).

Send in one direction only. Two actors that ask each other [wait forever](failures.md#deadlocks).

## Several tasks, one actor

A `fork` can use a `Ref` from around it, like any other shared value:

```blood
fn work(r: pulse.Ref<Msg>, from: u64) needs { std.sys.Stdio } {
    for n in from..from + 10 { r.send(Msg.Done(n)) catch { e => std.sys.Stdio.eprintln("lost $n: $e") } }
}
```

```blood
            scope {
                let a = fork { work(r, 1) }
                let b = fork { work(r, 11) }
                a.join_ok()
                b.join_ok()
            }
```

To keep an address, or to put it in a message, make another one with `r.share()`. Release each of those once: Blood refuses to compile if you forget. The whole program is [`examples/workers.blood`](../examples/workers.blood).

## Thousands of actors

`pulse.spawn` gives its actor a task, and each waiting task holds a thread. For one actor per room, user or connection, use a pool: its actors share a few workers. The handler is an ordinary one:

```blood
/// One room: its state is its posts.
fn room(mut posts: Vec<str>, move msg: Msg) {
    match move msg {
        .Post(text) => posts.push(text),
        .Count(reply) => reply.send(posts.len()),
    }
}
```

`pool.start` takes the starting state and returns the address:

```blood
        let posts = pulse.pool(4, 64, room) { pool =>
            let rooms: Vec<pulse.Ref<Msg>> = []
            for _ in 0..10_000 { rooms.push(pool.start([])) }
            let posts = try chat(rooms)
            for r in move rooms { r.release() }
            posts
        }
```

- `4` is the number of workers. `std.tasks.Tasks.width()` gives one per processor thread; above 32, pulse uses 32. `64` is the size of each mailbox.
- Any free worker takes the next actor that has messages. So a slow room delays only itself, while another worker is free.
- An actor's state can't hold a `Ref` or a `Reply`. Pass addresses in messages instead.
- The addresses are yours: release each one. An actor nobody can reach any more ends, after its last message.
- When the block returns, the pool waits until no actor has anything left to handle, including what they send each other. A task outside the pool that never stops sending keeps it open, so end those first.

> [!WARNING]
> A handler that waits keeps its worker. If every worker waits for an actor of the same pool, [nothing moves](failures.md#deadlocks).

The whole program is [`examples/rooms.blood`](../examples/rooms.blood).

## Read the state at the end

Ask for it last. The answer reflects every message you sent before, because one sender's messages stay in order. When several tasks send, wait for them first, as the workers example does.
