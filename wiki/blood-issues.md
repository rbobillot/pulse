---
kind: record
description: Limits of Blood that shape pulse, with how to reproduce each one and what we do instead.
paths: [lib.blood, pool.blood, examples]
checked: 5f6ea2f
---

# Blood issues

All reproduced with Blood 0.0.25 on Linux x86-64, except where noted.

| Limit | Reproduce | What we do |
|---|---|---|
| A trap ends the program ([#3113](https://github.com/anomalyco/blood/issues/3113)) | Divide by zero in a handler: exit code 101 | No supervision |
| Trait methods can't declare `needs`. Callbacks can ([#2184](https://github.com/anomalyco/blood/issues/2184)). Seen with 0.0.21 | `fn handle(..) needs { std.sys.Stdio }` in an `impl` | The handler is a callback |
| `fork` can't take ownership of a value | `fork { eat(move b) }` with a struct that isn't `Copy`: `worker_violation` | The state travels through the seat |
| A generic type declared `linear` can't be used in a `fork`, not even to read | Declare `Ref` as `pub linear struct`: `examples/workers.blood` is refused | `Ref` isn't declared `linear`. It holds something that is, so forgetting one is still refused |
| A `fork` in a loop or an `if`, before a call to a block in the same `scope`, doesn't compile | [Below](#a-fork-in-a-loop) | `pool` writes out its 32 forks |
| `std.sync.Channel` takes a lock for each operation when its capacity is above 4,096 or not a power of two | `RING_MAX_CAP` in Blood's `std/sync` | The pool's line has 4,096 places, and a list for the rest |
| A block can't pass on its failures through a function that needs `Tasks` | A function with `body: .. fails E` works. Add `needs { std.tasks.Tasks }` and it's refused with `undeclared_failure` | The conversation goes in its own function, called with `try` |
| A function can't call itself from inside a `spawn` block | A recursive function that nests `spawn`: refused. With 0.0.21 the code was `bad_callback` | Nothing: write it another way |
| A waiting task holds a thread, so about 253 can wait at once ([#1881](https://github.com/anomalyco/blood/issues/1881)). Reported there, not reproduced here | Start 1,000 tasks that wait on a channel | [The pool](../docs/patterns.md#thousands-of-actors) |
| `scope_cancelled()` stays false under `Tasks.Deterministic`, though a cancelled wait does end | In `wait_answer`, always use `cancelled_or`: `a cancelled ask says Cancelled, not TimedOut` fails | Test cancellation on threads. `ask` without a limit doesn't rely on it |
| A local that a block used can't be passed to a callback parameter later: `UseUninit` ([#1538](https://github.com/anomalyco/blood/issues/1538)) | In `lib.blood`, put `put_answer` back into `fill_slot` | `put_answer` is a function of its own |
| No function can cross to another thread, not even one that captures nothing | Give `Reply` a field `free: fn(move T) -> ()` | `RefReply` is a type of its own ([decision 13](decisions/0013-names.md)) |
| A type can nest 64 levels deep. More is refused with `unsupported budget`, by `blood build` but not by `blood check` ([#10050](https://github.com/anomalyco/blood/issues/10050)) | Four types of actors in a ring, each with a `Ref` to the next in its messages | An address leads to as few types as possible ([decision 14](decisions/0014-depth.md)) |
| Channels have no send with a time limit | `blood map std.sync` | `ask_timeout` tries again until time is up |
| A package from git can't contain a symbolic link | Commit one, then `blood pkg lock` in a project that depends on it: `refusing to export symbolic link from Git tree` | Roles and skills are real files in `.claude/`, which Cursor reads too. The gate installs pulse through git |
| Blood commands started together fail with `superseded by a newer owner` | `blood lint` and `blood test` at once | `scripts/gate` runs one at a time |

## A fork in a loop

This is refused with `[lower] unsupported ownership: BIR ownership rule UseUninit`. Without the call to `body`, or with the forks written one after the other, it compiles. Blood knows ([#569](https://github.com/anomalyco/blood/issues/569)), and a fix is open ([#723](https://github.com/anomalyco/blood/pull/723)).

```text
fn crew<R: ?Discard>(n: u64, body: u64 -> R from { body }) -> R needs { std.tasks.Tasks } {
    scope {
        let all: Vec<std.tasks.Task<(), std.tasks.NoError>> = []
        for _ in 0..n { all.push(fork { () }) }
        let r = body(7)
        for t in move all { t.join_ok() }
        r
    }
}
```
