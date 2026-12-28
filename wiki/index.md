---
kind: index
description: Map of the wiki by task and by topic. Read this first, then open one page.
paths: []
checked: 52f8fba
---

# Wiki

Notes for whoever works on pulse, people or agents. Read this page, then the one your task needs. The code wins over anything written here. How to use pulse is in [the docs](../README.md#docs), not here.

## I want to...

| Task | Open |
|---|---|
| Resume work, or see what is open | [status.md](status.md) |
| Find something to do | [backlog.md](backlog.md) |
| Change something and know what goes with it | [changes.md](changes.md) |
| Understand how `spawn`, `ask` or the pool works, or touch them | [design.md](design.md) |
| Know which Blood limits shape the code | [blood-issues.md](blood-issues.md) |
| Avoid a mistake we already made | [lessons.md](lessons.md) |
| See what happened and when | [log.md](log.md) |
| Write in this wiki | the [wiki-maintain skill](../.claude/skills/wiki-maintain/SKILL.md) |

## Why is it like this?

| Decision | In short |
|---|---|
| [0001](decisions/0001-handler-function.md) | An actor is a state and a function, not a trait |
| [0002](decisions/0002-actors-end-with-their-block.md) | An actor lives inside its `spawn` call |
| [0003](decisions/0003-replies-are-linear.md) | A `Reply` can't be dropped, so messages know how to decline |
| [0004](decisions/0004-bounded-mailboxes.md) | Every mailbox has a fixed size |
| [0005](decisions/0005-cancellation.md) | A cancelled actor closes its own mailbox |
| [0006](decisions/0006-answers-without-sleeping.md) | An asker watches for its answer before it sleeps |
| [0007](decisions/0007-many-actors-are-scheduled.md) | Many actors share a few workers, and any free one takes the next actor |
| [0008](decisions/0008-the-pool.md) | A pool gives out ordinary addresses, and ends when nothing is left to do |
| [0009](decisions/0009-states-that-hold-addresses.md) | With `pool_with`, a state can hold addresses, and a function of yours frees it |
| [0010](decisions/0010-news-of-actors-that-ended.md) | The watched actor knows its watchers by number, so they can be of any type |
| [0011](decisions/0011-no-restart-api.md) | An actor that fails starts again in its own handler, without an API |
| [0012](decisions/0012-reminders.md) | `me.after` needs no task of its own: a worker that sleeps watches the clock |
| [0013](decisions/0013-names.md) | No registry: an actor keeps the names, and `ask_ref` gives an address |
| [0014](decisions/0014-depth.md) | The line holds numbers, and waiting messages are on the shelves, so that types can know each other |
| [0015](decisions/0015-forget.md) | A message that is due waits in its drawer, so `me.forget` can still take it |
