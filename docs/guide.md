# Write an actor

This page builds the counter from [`examples/counter.blood`](../examples/counter.blood), one piece at a time.

## 1. List the messages

One `enum` holds everything the actor understands. A question carries a `pulse.Reply` with the type of its answer.

```blood
enum Msg { Add(u64), Total(pulse.Reply<u64>) }

impl pulse.Message for Msg {
    fn decline(move msg: Msg) {
        match move msg {
            .Add(_) => (),
            .Total(reply) => reply.decline(),
        }
    }
}
```

`decline` says how to give up on a message that no actor will handle, for example because the actor has stopped. Decline each reply, so that whoever asked stops waiting. The rest needs nothing.

## 2. Write the handler

The handler gets the state and one message. It may change the state, and nothing else can.

```blood
fn count(mut total: u64, move msg: Msg) needs { std.sys.Stdio } {
    match move msg {
        .Add(n) => {
            total += n
            std.sys.Stdio.eprintln("got $n")
        },
        .Total(reply) => reply.send(total),
    }
}
```

- The state can be any type that Blood can move to another task and drop, such as a number, a struct or a `Map`. It can't hold a `Ref` or a `Reply`.
- List the services the handler uses in `needs`. A service of your own must be a `shareable service`, because the handler runs on another task.
- You can't lose a `Reply`. Answer it, decline it or pass it on in another message, or the program doesn't compile.

## 3. Talk to it

`send` queues a message. `ask` queues a question and waits for the answer.

```blood
fn talk(counter: pulse.Ref<Msg>) -> u64 fails { pulse.Error } {
    counter.send(Msg.Add(40))?
    counter.send(Msg.Add(2))?
    counter.ask({ move reply => Msg.Total(reply) })?
}
```

Messages from one sender arrive in the order it sent them. So the answer counts both numbers.

## 4. Start it

```blood
    provide { std.tasks.PoolTasks } {
        let total = pulse.spawn(0, 8, count) { counter => try talk(counter) }
        std.sys.Stdio.eprintln("total: ${total?}")
    }
```

`spawn` takes the starting state, the size of the mailbox and the handler. The block gets the actor's address, a `pulse.Ref`, and its result is the result of `spawn`.

Keep the conversation in a function such as `talk`, and call it with `try`. Blood doesn't let the block itself fail with `?`.

**The size of the mailbox** is how many messages can wait. When it's full, `send` waits for room, which slows a fast sender down to the pace of the actor. A small number is a good start.

## 5. Stop it

There's nothing to do: when the block ends, the actor handles what is already queued, then stops, and `spawn` returns. To stop it earlier, call `counter.stop()`.

![An actor runs after spawn. After stop, or when the block ends, it finishes its queue. When the task is cancelled, it declines its queue. Then it is done.](assets/lifecycle.svg)

The lower path is for [cancelled tasks](failures.md#cancelled-tasks).

## Test it

Give the test `std.tasks.Tasks.Deterministic` instead of `std.tasks.PoolTasks`. The actor then runs on fibers in a repeatable order. pulse tests itself on both.

Next: [patterns](patterns.md), for more than one actor, or thousands.
