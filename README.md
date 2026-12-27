# pulse

Small actors for Blood. An actor owns its state and handles one message at a time, so you never lock anything yourself.

> **Early:** the API will change.

```blood
namespace app

enum Msg { Add(u64), Total(pulse.Reply<u64>) }

impl pulse.Message for Msg {
    fn decline(move msg: Msg) {
        match move msg {
            .Add(_) => (),
            .Total(reply) => reply.decline(),
        }
    }
}

/// The actor: its state, and one message at a time.
fn count(mut total: u64, move msg: Msg) needs { std.sys.Stdio } {
    match move msg {
        .Add(n) => {
            total += n
            std.sys.Stdio.eprintln("got $n")
        },
        .Total(reply) => reply.send(total),
    }
}

pub fn main() needs { std.sys.Stdio } fails { pulse.Error } {
    provide { std.tasks.PoolTasks } {
        let total = pulse.spawn(0, 8, count) { counter =>
            let _ = try counter.send(Msg.Add(40))
            let _ = try counter.send(Msg.Add(2))
            try counter.ask({ move reply => Msg.Total(reply) })
        }
        std.sys.Stdio.eprintln("total: ${total?}")
    }
}
```

It prints `got 40`, `got 2` and `total: 42`.

## What to know

- **An actor lives inside its `spawn` call.** When the block ends, the actor handles what's already queued, then stops. `r.stop()` does the same earlier.
- **Mailboxes are bounded.** The second argument is the size. `send` waits while the mailbox is full, and `try_send` hands the message back instead.
- **Handlers can use services**, such as the console or files. The function that calls `spawn` declares them in its `needs`. Your own services must be `shareable`.
- **A handler can't drop a question by accident.** A `Reply` has to be answered, declined or kept for later, or the program doesn't compile.
- **`decline`** is called on a message no actor will handle. Decline any reply it carries.
- **If the surrounding task is cancelled**, messages still queued are declined, and `ask` can fail with `Error.Cancelled`.

## Limits

- **A crash ends the whole program.** A trap, such as an overflow or a division by zero, isn't contained to one actor, so there's no supervision.
- **Waiting in a circle never ends.** That includes an actor asking itself, or sending to itself while its mailbox is full.
- **Your own `fork` can't use a `Ref` directly.** Send it `r.share()` through a channel, as `check_forks` does in `lib_tests.blood`. Handlers of other actors can use a `Ref` as is.
- **`ask` has no timeout yet.**
- **A waiting actor occupies a thread** under `PoolTasks`. Tests cover 64 at once, not thousands. For many small states, keep a table of them in a few actors.

## Tests

`blood test` runs the main checks on deterministic fibers and on real threads, and the cancellation checks on threads.
