[![BloodPkg](https://bloodpkg.org/badge/rbobillot/pulse.svg)](https://bloodpkg.org/pkg/rbobillot/pulse/)

<p align="center">
  <img src="docs/assets/banner.svg" alt="pulse: fast, lightweight actors for Blood" width="100%">
</p>

<p align="center">
  <b>One actor or a million, on a handful of threads.</b><br>
  An actor library for <a href="https://github.com/anomalyco/blood">Blood</a>, with no locks to take and no reply to forget.
</p>

<p align="center">
  <a href="https://github.com/rbobillot/pulse/actions/workflows/ci.yml"><img src="https://github.com/rbobillot/pulse/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.25-c4162f" alt="Checked with Blood 0.0.25"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-c4162f" alt="MIT license"></a>
</p>

Give each room, connection or worker its own state. pulse hands it one message at a time, so your code never has to lock that state.

<p align="center">
  <img src="docs/assets/how-it-works.svg" alt="Your code sends messages to a mailbox. The actor takes them one at a time and owns its state. Each question carries a Reply, for one answer." width="760">
</p>

> [!NOTE]
> pulse is young, and so is Blood: expect changes between versions. [Limits](#limits) says what it can't do.

## A first actor

An actor is a starting state and a function that handles one message at a time. This one counts. `Msg` lists its messages, a `Ref` is its address, and a `reply` carries one answer back:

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
```

Start it with `0` as its state and room for `8` messages. When the block ends, so does the actor:

```blood
    provide { std.tasks.PoolTasks } {
        let total = pulse.spawn(0, 8, count) { counter => try talk(counter) }
        std.sys.Stdio.eprintln("total: ${total?}")
    }
```

That prints `total: 42`. The whole program is [`examples/counter.blood`](examples/counter.blood).

**Forget the reply, and it doesn't compile.** So a handler can't lose a question by accident. An answer can still be slow, and `ask_timeout` stops waiting for it:

```console
$ blood check
rejected linear_not_consumed: a `linear` value must be consumed exactly once
22 |         .Total(reply) => (),
```

## Add it to your project

<!-- x-release-please-start-version -->

```sh
blood new myapp && cd myapp   # or go to a project you have
blood pkg add https://github.com/rbobillot/pulse --name=pulse --tag=v0.6.0 --caps=Scheduler
```

<!-- x-release-please-end -->

`--caps=Scheduler` lets pulse start tasks, which is what actors run on. Then [write an actor](docs/guide.md).

**Or ask your agent.** Paste this into Claude Code, Codex, Cursor or another one, in your repository:

```text
Add actors to this Blood project with pulse. Read these first:
https://raw.githubusercontent.com/rbobillot/pulse/main/docs/guide.md
https://raw.githubusercontent.com/rbobillot/pulse/main/docs/patterns.md
```

## Ten thousand actors, four threads

One actor per room, user or connection? Start them in a pool. They share a few workers, and while one of those is free, a slow actor only delays itself:

```blood
        let posts = pulse.pool(4, 64, room) { pool =>
            let rooms: Vec<pulse.Ref<Msg>> = []
            for _ in 0..10_000 { rooms.push(pool.start([])) }
            let posts = try chat(rooms)
            for r in move rooms { r.release() }
            posts
        }
```

<p align="center">
  <img src="docs/assets/pool.svg" alt="Most of the 10,000 actors are idle. Those with messages wait in a line. Any free worker takes the next one, handles its messages, and puts its state back." width="760">
</p>

`room` is an ordinary handler, and you talk to it through the same `Ref`. The whole program is [`examples/rooms.blood`](examples/rooms.blood).

**Actors can start actors**, and keep their addresses, with `pulse.pool_with`. In [`examples/split.blood`](examples/split.blood), one shares out a sum among others it starts. [Patterns](docs/patterns.md#actors-that-start-actors) shows how, how to mix several types of actors, and [how one learns that another ended](docs/patterns.md#know-when-an-actor-ends).

## Fast

<p align="center">
  <img src="docs/assets/scaling.svg" alt="Messages per second with 2 microseconds of work each: 0.49 million with 1 worker, 0.99 with 2, 1.97 with 4 and 3.39 with 8." width="760">
</p>

| | Mac mini M4 | Ryzen 5 6600H, Linux |
|---|---|---|
| Send a message | 13-34 ns | 47-61 ns |
| Ask, and get the answer | 0.2 µs | 0.3 µs |
| Start an actor in a pool | 24-48 ns | 0.2 µs |
| Memory of an actor in a pool, before its first message | 189 bytes | 168 bytes |
| 99% of answers arrive within, next to an actor stuck for 1 ms | 0.5-1.2 µs | 1.1-4.5 µs |

The last row is for 10,000 actors on 4 workers, the others are separate measurements. Try it on your machine: `blood build bench.crowd.main -o crowd && ./crowd`. How we measured, and what didn't work, is in decisions [6](wiki/decisions/0006-answers-without-sleeping.md) and [8](wiki/decisions/0008-the-pool.md).

## What you get

| | |
|---|---|
| **No runaway queues** | Mailboxes have a fixed size, and a full one makes senders wait |
| **No strays** | An actor never outlives the block that started it. It finishes its queue first, unless its task is cancelled |
| **Real work in handlers** | They can print, read files and use other services |
| **Failures with a reason** | `Stopped`, `Declined`, `Cancelled` or `TimedOut`, and [what each one means](docs/failures.md) |
| **Tests you can repeat** | Actors also run on Blood's deterministic tasks, where a seed fixes the order |

## Docs

| | |
|---|---|
| [Write an actor](docs/guide.md) | Messages, state, questions and stopping, step by step |
| [Patterns](docs/patterns.md) | Pipelines, several tasks on one actor, thousands of actors, actors that start actors |
| [When things fail](docs/failures.md) | Busy and stopped actors, cancellation, crashes and deadlocks |
| [Reference](docs/reference.md) | Every type and function |

Each Blood example in them comes from [`examples/`](examples), which CI runs.

<details>
<summary>Coming from Erlang, Akka or Go?</summary>

| You know | Here |
|---|---|
| `spawn`, `actorOf` | `pulse.spawn` for one actor, `pool.start` for many, `me.start` from a handler |
| `self()`, `context.self` | `me.address()` |
| `terminate`, `postStop` | The `release` function of `pulse.pool_with` |
| `Pid`, `ActorRef` | `pulse.Ref` |
| `!`, `cast`, `tell` | `r.send(msg)`. It waits when the mailbox is full |
| `call`, `ask` | `r.ask(...)`, or `r.ask_timeout(...)` |
| Selective receive, `become` | Not there: `match` on the message and your state |
| `monitor`, `watch` | `me.watch(other, msg)` |
| `send_after`, timers | `me.after(delay, msg)` |
| A registry, `whereis` | [An actor that keeps the names](docs/patterns.md#find-an-actor-by-name), and `r.ask_ref(...)` |
| Restart after a failure | [A few lines in the handler](docs/failures.md#a-fresh-start) |
| Supervisors, links | [Not there](#limits) |
| Actors on other machines | Not there |
| A goroutine that loops on a channel | What `pulse.spawn` gives you, with an end you can't forget |

</details>

## Limits

- **A crash ends the whole program.** A trap, such as a division by zero, isn't contained to one actor, so there is no supervision.
- **A handler that waits for another actor of its pool holds a worker.** If all of them wait, [nothing moves](docs/failures.md#deadlocks).
- **An actor from `pulse.spawn` holds a thread while it waits.** For more than a few dozen, use a pool.
- **A pool has 32 workers at most**, even if you ask for more.
- **Three types of actors can hold each other's addresses**, or four in a row. With more, [the program doesn't build](docs/failures.md#unsupported-budget-when-you-build).

## Contributing

Everyone is welcome. [CONTRIBUTING.md](CONTRIBUTING.md) gets you from a clone to a checked change, and [the wiki](wiki/index.md) says why things are the way they are. Coding agents start at [AGENTS.md](AGENTS.md).

[MIT license](LICENSE)
