# Patterns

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

Blood doesn't let your own `fork` borrow a `Ref`. Give each task an address of its own, through a channel:

```blood
fn work(addresses: std.sync.Channel<pulse.Ref<Msg>>, from: u64) needs { std.sys.Stdio } {
    if (try addresses.recv()) is .Ok(r) {
        report(r, from) catch { e => std.sys.Stdio.eprintln("worker $from ended early: $e") }
        r.release()
    }
}
```

Before the `fork`, put one shared address per task in the channel:

```blood
            for _ in 0..2 {
                match addresses.try_send(r.share()) {
                    .Ok(_) => (),
                    .Err(.Full { item }) | .Err(.Closed { item }) => item.release(),
                }
            }
```

Every address from `share` has to be released once. Blood refuses to compile if you forget. The whole program is [`examples/workers.blood`](../examples/workers.blood).

## Many small states

One actor per user or per room doesn't scale here, since each waiting actor holds a thread. Keep a table in one actor instead, and put the key in the message:

```blood
fn host(mut posts: Map<u64, u64>, move msg: Msg) {
    match move msg {
        .Post { room } => posts.insert(room, (posts.get(room) ?? 0) + 1),
        .Posts { room, reply } => reply.send(posts.get(room) ?? 0),
    }
}
```

[`examples/rooms.blood`](../examples/rooms.blood) keeps a thousand rooms this way. One slow message delays every room in the table. If that hurts, start a few of these actors and pick one from the key, for example with `room % 4`.

## Read the state at the end

Ask for it last. The answer reflects every message you sent before, because one sender's messages stay in order. When several tasks send, wait for them first, as the workers example does.
