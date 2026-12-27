---
kind: record
description: Limits of Blood that shape pulse, with how to reproduce each one and what we do instead.
paths: [lib.blood, examples]
checked: 58cb141
---

# Blood issues

All reproduced with Blood 0.0.25 on Linux x86-64, except where noted.

| Limit | Reproduce | What we do |
|---|---|---|
| A trap ends the program ([#3113](https://github.com/anomalyco/blood/issues/3113)) | Divide by zero in a handler: exit code 101 | No supervision |
| Trait methods can't declare `needs`. Callbacks can ([#2184](https://github.com/anomalyco/blood/issues/2184)). Seen with 0.0.21 | `fn handle(..) needs { std.sys.Stdio }` in an `impl` | The handler is a callback |
| `fork` can't take ownership of a value | `fork { eat(move b) }` with a struct that isn't `Copy`: `worker_violation` | The state travels through the seat |
| Our `linear` types can't be used in a `fork`, not even to read | `fork { work(r) }` with a `Ref`: `worker_violation` | `share` and a channel, as in `examples/workers.blood` |
| A block can't pass on its failures through a function that needs `Tasks` | A function with `body: .. fails E` works. Add `needs { std.tasks.Tasks }` and it's refused with `undeclared_failure` | The conversation goes in its own function, called with `try` |
| A function can't call itself from inside a `spawn` block | A recursive function that nests `spawn`: refused. With 0.0.21 the code was `bad_callback` | Nothing: write it another way |
| A waiting task holds a thread, so about 253 can wait at once ([#1881](https://github.com/anomalyco/blood/issues/1881)). Reported there, not reproduced here | Start 1,000 tasks that wait on a channel | [Many states in one actor](../docs/patterns.md#many-small-states) |
| `scope_cancelled()` stays false under `Tasks.Deterministic`, though a cancelled wait does end | In `wait_answer`, always use `cancelled_or`: `a cancelled ask says Cancelled, not TimedOut` fails | Test cancellation on threads. `ask` without a limit doesn't rely on it |
| Channels have no send with a time limit | `blood map std.sync` | `ask_timeout` tries again until time is up |
| Blood commands started together fail with `superseded by a newer owner` | `blood lint` and `blood test` at once | `scripts/gate` runs one at a time |
