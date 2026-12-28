# Write an actor

This page builds the counter from [`examples/counter.blood`](../examples/counter.blood), one piece at a time. To follow along, make a project and add pulse to it:

<!-- x-release-please-start-version -->

```sh
blood new myapp && cd myapp
blood pkg add https://github.com/rbobillot/pulse --name=pulse --tag=v0.6.0 --caps=Scheduler
```

<!-- x-release-please-end -->

The pieces go in its `main.blood`, below the `namespace` line and in place of the rest. `--caps=Scheduler` lets pulse start tasks: without it, the build fails inside `pulse.spawn`.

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

- The state can be any type that Blood can move to another task and drop, such as a number, a struct or a `Map`. It can't hold a `Ref` or a `Reply`, except with [`pulse.pool_with`](patterns.md#actors-that-start-actors).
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

A question can carry data too, next to its reply: [is this withdrawal accepted?](patterns.md#a-question-that-carries-data)

Messages from one sender arrive in the order it sent them. So the answer counts both numbers.

## 4. Start it

```blood
pub fn main() needs { std.sys.Stdio } fails { pulse.Error } {
    provide { std.tasks.PoolTasks } {
        let total = pulse.spawn(0, 8, count) { counter => try talk(counter) }
        std.sys.Stdio.eprintln("total: ${total?}")
    }
}
```

`blood run` prints `got 40`, `got 2`, then `total: 42`.

`spawn` takes the starting state, the size of the mailbox and the handler. The block gets the actor's address, a `pulse.Ref`, and its result is the result of `spawn`.

Keep the conversation in a function such as `talk`. A `?` can't leave the block, so `try` turns a failure into a value there, the block returns it, and `?` comes after `spawn`.

**The size of the mailbox** is how many messages can wait. When it's full, `send` waits for room, which slows a fast sender down to the pace of the actor. A small number is a good start.

## 5. Stop it

There's nothing to do: when the block ends, the actor handles what is already queued, then stops, and `spawn` returns. To stop it earlier, call `counter.stop()`.

![An actor runs after spawn. After stop, or when the block ends, it finishes its queue. When the task is cancelled, it declines its queue. Then it is done.](assets/lifecycle.svg)

The lower path is for [cancelled tasks](failures.md#cancelled-tasks).

## Test it

Give the test `std.tasks.Tasks.Deterministic` instead of `std.tasks.PoolTasks`. Tasks then take turns in an order that `seed` decides, so a failure can be repeated. Here two tasks withdraw 60 each from an account of 100:

```blood
test "only one of them gets it, whatever the order" (seed: u64) {
    std.tasks.fiber_seed(seed)
    provide { std.tasks.Tasks.Deterministic } {
        let day = pulse.spawn(100, 8, account) { shared => try shop(shared) }
        assert day is .Ok(got) && got == (1u64, 40u64)
    }
}
```

`blood test` tries a few seeds, and `blood test --seeds 100` a hundred. This one is from [`examples/bank.blood`](../examples/bank.blood).

Next: [patterns](patterns.md), for more than one actor, or thousands.
