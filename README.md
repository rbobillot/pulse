<p align="center">
  <img src="docs/assets/banner.svg" alt="pulse: small actors for Blood" width="100%">
</p>

<p align="center">
  <b>Private state, a mailbox, one message at a time.</b><br>
  An actor library for <a href="https://github.com/anomalyco/blood">Blood</a>, in one file.
</p>

> [!NOTE]
> pulse is young: the API will change. [Limits](#limits) says what it can't do.

An actor owns its state, and other code can only send it messages. It handles them one by one, so you never lock anything yourself.

<p align="center">
  <img src="docs/assets/how-it-works.svg" alt="Your code sends messages to a mailbox. The actor takes them one at a time and owns its state. Each question gets one reply." width="760">
</p>

## A first actor

An actor is a starting state and a function. This one counts:

```blood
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

/// What we say to it. Each `?` stops here if the actor is gone.
fn talk(counter: pulse.Ref<Msg>) -> u64 fails { pulse.Error } {
    counter.send(Msg.Add(40))?
    counter.send(Msg.Add(2))?
    counter.ask({ move reply => Msg.Total(reply) })?
}

pub fn main() needs { std.sys.Stdio } fails { pulse.Error } {
    provide { std.tasks.PoolTasks } {
        let total = pulse.spawn(0, 8, count) { counter => try talk(counter) }
        std.sys.Stdio.eprintln("total: ${total?}")
    }
}
```

```console
$ blood run examples.counter.main
got 40
got 2
total: 42
```

`0` is the starting state and `8` the size of the mailbox. The whole program, with its `Msg` type, is [`examples/counter.blood`](examples/counter.blood).

## Add it to a project

pulse isn't published yet. Until then, point your `package.blood` at a clone:

```text
deps: [Dep {
    name: "pulse"
    source: .Git { url: "file:///path/to/pulse", branch: "main" }
    caps: [.Scheduler]
}]
```

Then run `blood pkg lock`. Actors run on tasks, so `caps` must allow `.Scheduler`: without it, the build fails inside `pulse.spawn`.

## What you get

| | |
|---|---|
| **No forgotten questions** | A handler that drops a `Reply` doesn't compile |
| **No runaway queues** | Mailboxes have a fixed size, and a full one makes senders wait |
| **No strays** | An actor ends with the block that started it, after finishing its queue |
| **Real work in handlers** | They can print, read files and use other services |
| **Quick answers** | Asking and getting the answer takes about 0.3 µs, sending about 0.05 ([measured](wiki/decisions/0006-answers-without-sleeping.md)) |
| **Failures with a reason** | `Stopped`, `Declined`, `Cancelled` or `TimedOut`, and [what each one means](docs/failures.md) |

## Docs

| | |
|---|---|
| [Write an actor](docs/guide.md) | Messages, state, questions and stopping, step by step |
| [Patterns](docs/patterns.md) | Pipelines, several tasks on one actor, thousands of small states |
| [When things fail](docs/failures.md) | Busy and stopped actors, cancellation, crashes and deadlocks |
| [Reference](docs/reference.md) | Every type and function |

Each Blood example in them comes from [`examples/`](examples), which the tests run.

## Limits

- **A crash ends the whole program.** A trap, such as a division by zero, isn't contained to one actor, so there is no supervision.
- **A waiting actor holds a thread.** Tests run 64 at once. For more, [keep many states in one actor](docs/patterns.md#many-small-states).
- **Your own `fork` can't use a `Ref` directly.** [Pass it through a channel](docs/patterns.md#several-tasks-one-actor).

## Contributing

Everyone is welcome. [CONTRIBUTING.md](CONTRIBUTING.md) gets you from a clone to a checked change, and [the wiki](wiki/index.md) says why things are the way they are.

## License

[MIT](LICENSE)
