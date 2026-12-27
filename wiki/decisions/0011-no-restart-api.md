---
kind: decision
description: A handler can catch its own failures and replace its state, so restarting an actor needs no API.
paths: [examples/restart.blood, docs/failures.md]
checked: a7529e4
---

# 11. A fresh start is a few lines in the handler

**Context.** We wanted actors that start again when they fail ([#8](https://github.com/rbobillot/pulse/issues/8)). Blood can't contain a crash yet ([blood#3113](https://github.com/anomalyco/blood/issues/3113)), so this could only be for failures that a function declares with `fails`.

**Decision.** No new API. A handler catches the failure and replaces its state, as in `examples/restart.blood`. We tried this before we designed anything, and it answers the questions of the issue:

- **The address and the queue stay**, because the actor never ended.
- **The message that failed** is the handler's to answer. If it forgets a `Reply`, the program doesn't compile.
- **How many times** is a number in the state.
- **Who is told:** the actor calls `me.stop()`, and whoever watches it hears that.

**Accepted.** `me.stop()` still lets queued messages in, so an actor that gave up has to decline them itself. Actors from `spawn` and `pool` have no `me`, and can only decline.

**Considered.** Another model argued for the opposite. It agreed that restarts need no API, but proposed `me.abort()`: stop, and decline what is queued. That saves one line of the example, so it can wait until more programs need it. Waiting longer before each fresh start needs [#9](https://github.com/rbobillot/pulse/issues/9), with or without an API.

**Look again** when Blood can contain a crash. A handler can't catch that itself, so the library would have to.
