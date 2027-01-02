# Patterns

| You have | Use |
|---|---|
| To ask about something in particular | [A question that carries data](#a-question-that-carries-data) |
| Steps that follow each other | [One actor feeds another](#one-actor-feeds-another) |
| Work done in parallel, one result | [Several tasks, one actor](#several-tasks-one-actor) |
| One actor per user, room or connection | [Thousands of actors](#thousands-of-actors) |
| Work that grows, or actors that know each other | [Actors that start actors](#actors-that-start-actors) |
| Rooms and users, orders and stocks | [Several types of actors](#several-types-of-actors) |
| Someone leaves, or a job is over | [Know when an actor ends](#know-when-an-actor-ends) |
| A reminder, or a limit on silence | [Do something later](#do-something-later) |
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
- An actor's state can't hold a `Ref` or a `Reply`. [`pulse.pool_with`](#actors-that-start-actors) lifts that.
- The addresses are yours: release each one. An actor nobody can reach any more ends, after its last message.
- When the block returns, the pool waits until no actor has anything left to handle, including what they send each other. A task outside the pool that never stops sending keeps it open, so end those first.

> [!WARNING]
> A handler that waits keeps its worker. If every worker waits for an actor of the same pool, [nothing moves](failures.md#deadlocks).

The whole program is [`examples/rooms.blood`](../examples/rooms.blood).

## Actors that start actors

`pulse.pool_with` is a pool with two more abilities. A state can hold a `Ref` or a `Reply`, and the handler gets a third argument, `me`: `me.start(state)` starts another actor of the pool, and `me.address()` is your own address, to give to someone. [The reference](reference.md#start-an-actor) has the rest.

Here an actor that has too much to add up shares the work. It remembers who asked, and how many parts are missing:

```blood
/// Who wants the result: whoever asked first, or the actor that shared out the work.
enum Asker { Outside(pulse.Reply<u64>), Parent(pulse.Ref<Msg>) }

struct State { asker: Option<Asker>, missing: u64, total: u64 }
```

It starts another actor for each half, with its own address as the place to answer:

```blood
/// Starts an actor for one half. It answers to this one.
fn hand_over(from: u64, to: u64, me: pulse.Me<Msg, State>) {
    let child = me.start(new())
    let _ = try child.send(Msg.Sum { from, to, asker: Asker.Parent(me.address()) })
    child.release()
}
```

Release what you get from `me.start` and `me.address`, as here, or keep it in the state, as [the lobby](#several-types-of-actors) does. The compiler refuses to lose one. So to put a new value in a field, swap the old one out and let go of it:

```blood
                hand_over(from, middle, me)
                hand_over(middle, to, me)
                state.missing = 2
                release(move std.mem.replace(mut state.asker, .Some(move asker)))
```

`release` is a function of this example. `pool_with` takes one too, as its last argument, and calls it with the state when an actor ends, however it ends:

```blood
        let total = pulse.pool_with(4, 8, add, { move state => release(move state.asker) }) { pool =>
            let first = pool.start(new())
            let total = try first.ask({ move reply => Msg.Sum { from: 1, to: 1_000_001, asker: Asker.Outside(reply) } })
```

The whole program is [`examples/split.blood`](../examples/split.blood).

> [!WARNING]
> - **Give the mailbox room for every answer.** If twelve actors answer one whose mailbox holds eight, all the workers can end up waiting for it, and [nothing moves](failures.md#deadlocks).
> - **Only release and decline in the last function.** When the pool ends, the other actors already refuse messages, and waiting for one can hang.

Actors that hold each other's address, or their own, end with `stop` or with the pool.

## Several types of actors

The actors of a pool have one type of message and one type of state. For two types, use two pools: a handler can start actors in a pool from around it. Here a lobby opens a room the first time a message names it, keeps its address, and passes the message on:

```blood
struct Open { name: str, at: pulse.Ref<RoomMsg> }

/// The lobby: its state is the address of every room it opened.
fn lobby(rooms: pulse.Pool<RoomMsg, Vec<str>>, mut open: Vec<Open>, move msg: Say) {
    let Say { name, what } = move msg
    let at = 0
    while at < open.len() && open[at].name != name { at += 1 }
    if at == open.len() { open.push(Open { name, at: rooms.start([]) }) }
    let _ = try open[at].at.send(move what)
}

/// When the lobby ends, it lets go of its rooms, and they end too.
fn close(move open: Vec<Open>) { for r in move open { r.at.release() } }
```

```blood
        let posts = pulse.pool(4, 64, room) { rooms =>
            pulse.pool_with(1, 64, { mut open, move msg, _me => lobby(rooms, mut open, move msg) }, close) { desks =>
                let desk = desks.start([])
```

A question goes through the lobby in the same way, and the room answers it:

```blood
/// The question goes through the lobby, and the room answers.
fn posts_in(desk: pulse.Ref<Say>, name: str) -> u64 fails { pulse.Error } {
    desk.ask({ move reply => Say { name: name.clone(), what: RoomMsg.Count(reply) } })?
}
```

The addresses are in a `Vec`, because a `Map` can't hold a `Ref`. With many rooms, keep their positions in a `Map`. The whole program is [`examples/lobby.blood`](../examples/lobby.blood).

Let messages between pools go one way, from the inner pool to the outer one. The inner pool ends first and waits only for its own actors, so a late message back to it is refused. Two types can hold each other's addresses, but if every message has to arrive, they belong in one pool, with an `enum` for the messages and one for the states.

## Find an actor by name

`ask_ref` is an `ask` whose answer is an address. So one actor can keep the names, and you talk to the others directly. Here a directory opens a room the first time somebody asks for it, and forgets it once it closed:

```blood
struct Open { name: str, at: pulse.Ref<RoomMsg> }

fn place(open: Vec<Open>, name: str) -> u64 {
    let at = 0
    while at < open.len() && open[at].name != name { at += 1 }
    at
}

fn directory(rooms: pulse.Pool<RoomMsg, Vec<str>>, mut open: Vec<Open>, move msg: Find, me: pulse.Me<Find, Vec<Open>>) {
    match move msg {
        .Room { name, reply } => {
            let at = place(open, name)
            if at == open.len() {
                let new = rooms.start([])
                me.watch(new, Find.Closed(name.clone()))
                open.push(Open { name, at: new })
            }
            reply.send(open[at].at.share())
        },
        .Closed(name) => match move (try open.swap_remove(place(open, name))) {
            .Ok(Open { name: _, at }) => at.release(),
            .Err(_) => (),
        },
    }
}
```

What you get is yours to release. For a moment after a room closed, the directory still gives out its old address, and sending there fails with `Stopped`. So ask again:

```blood
/// The address of the room called `name`. Release it.
fn find(desk: pulse.Ref<Find>, name: str) -> pulse.Ref<RoomMsg> fails { pulse.Error } {
    desk.ask_ref({ move reply => Find.Room { name: name.clone(), reply } })?
}
```

```blood
/// For a moment after a room closed, the directory still gives out its old address. Then ask again.
fn post_in(desk: pulse.Ref<Find>, name: str, text: str) -> u64 fails { pulse.Error } {
    loop {
        // If the directory itself stopped, this fails, and the loop ends.
        let r = find(desk, name)?
        defer r.release()
        match try post(r, text.clone()) {
            .Ok(posts) => return posts,
            .Err(.Stopped) => (),
            .Err(e) => fail e,
        }
    }
}
```

- `reply` is a `pulse.RefReply<RoomMsg>`. Like every reply, it must be used exactly once, with `send` or `decline`.
- `send` gives the address away. To keep it too, send a `share()`.
- A directory that only knows existing rooms can `decline` for the others. The one who asked gets `Declined`.
- A directory that stopped says `Stopped` as well. That's why `find` is outside the `match`: otherwise the loop would never end.
- If your task is cancelled while you wait, the address is released for you.
- The messages of the actors you look up can hold addresses too, but [not of ever more types](failures.md#unsupported-budget-when-you-build).

With [the lobby](#several-types-of-actors), every message goes through one actor. Here only the first one does. The whole program is [`examples/directory.blood`](../examples/directory.blood).

## Know when an actor ends

`me.watch(other, msg)` sends you `msg` when another actor ends, whether it stopped, lost its last address or was cancelled. You write the message in advance, so it can say who it was about. Here a front desk counts who is inside. Visitors don't have to say goodbye:

```blood
        .Arrived(visitor) => {
            me.watch(visitor, Msg.Left)
            visitor.release()
            d.inside += 1
            d.came += 1
        },
        .Left => d.inside -= 1,
```

- The two can have different types of messages, and be in different pools. An actor from `pulse.spawn` can be watched too.
- If the other one had already ended, the message comes at once.
- It comes after everything the other one sent you, and gets in even when your mailbox is full.
- Watching keeps nobody alive. An actor whose last address is released ends, and gets no more news. To wait for some, keep `me.address()` in your state, and let go of it later.
- Don't put `other`'s address in `msg`: the message waits with it, so `other` can't end by losing its last one. Use a name or a number.

The whole program is [`examples/desk.blood`](../examples/desk.blood).

## Do something later

`me.after(delay, msg)` sends you `msg` once `delay` has passed. This chat closes when nobody has spoken for a while. The reminder carries how many messages there were, so it can tell whether one came in the meantime:

```blood
        .WhenQuiet(reply) => { let _ = me.after(QUIET, Msg.Check { said, reply }) },
        .Check { said: before, reply } => {
            // Somebody spoke in the meantime: look again later.
            if said > before { let _ = me.after(QUIET, Msg.Check { said, reply }) } else {
                reply.send(said)
                me.stop()
            }
        },
```

- The message never comes too early. It can come late when all workers are busy.
- It gets in even when your mailbox is full.
- It keeps nobody alive. If the actor or its pool ends first, the message is declined.
- For something regular, call `me.after` again each time it comes.

A pool needs no extra thread for this, and 100,000 waiting at once came as punctually as 1,000. In tests on `std.tasks.Tasks.Deterministic`, an hour passes at once, and always in the same way.

The whole program is [`examples/quiet.blood`](../examples/quiet.blood).

## Change your mind

`me.after` and `me.watch` return a `pulse.Pending`. Give it to `me.forget`, and the message won't come. Here a seat is held for a moment, and whoever pays in time keeps it:

```blood
        .Hold(reply) => {
            let free = !s.sold && s.held is .None
            if free { s.held = .Some(me.after(LIMIT, Msg.Expired)) }
            reply.send(free)
        },
        .Pay(reply) => {
            if s.held is .Some(limit) {
                me.forget(limit)
                s.held = .None
                s.sold = true
            }
            reply.send(s.sold)
        },
        .Expired => s.held = .None,
```

- After `me.forget`, the message never comes, even if it was due already and waited behind the one you're handling. So `Expired` always means the hold that is in the state.
- The message is declined. If it carried a `Reply`, whoever asked gets `Declined`.
- If it came already, nothing happens.
- A `Pending` is for the actor that got it. Another one in the same pool can't do anything with it. Don't give it to an actor in another pool: it could match one of that actor's own messages by chance.
- A `Pending` is a plain value: copy it, or ignore it with `let _ =` where Blood wants a `()`.
- For a timeout that starts again with every message, forget the old one and set a new one. Nothing piles up. If there are very many messages, the way above is cheaper: it looks once at the end.

The whole program is [`examples/hold.blood`](../examples/hold.blood).

## Read the state at the end

Ask for it last. The answer reflects every message you sent before, because one sender's messages stay in order. When several tasks send, wait for them first, as the workers example does.
