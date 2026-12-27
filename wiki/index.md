---
kind: index
description: Map of the wiki by task and by topic. Read this first, then open one page.
paths: []
checked: 58cb141
---

# Wiki

Notes for whoever works on pulse, people or agents. Read this page, then the one your task needs. The code wins over anything written here. How to use pulse is in [the docs](../README.md#docs), not here.

## I want to...

| Task | Open |
|---|---|
| Resume work, or see what is open | [status.md](status.md) |
| Find something to do | [backlog.md](backlog.md) |
| Change something and know what goes with it | [changes.md](changes.md) |
| Understand how `spawn` works, or touch `lib.blood` | [design.md](design.md) |
| Know which Blood limits shape the code | [blood-issues.md](blood-issues.md) |
| Build the pool for thousands of actors | [decision 7](decisions/0007-many-actors-are-scheduled.md) |
| Avoid a mistake we already made | [lessons.md](lessons.md) |
| See what happened and when | [log.md](log.md) |
| Write in this wiki | the [wiki-maintain skill](../.agents/skills/wiki-maintain/SKILL.md) |

## Why is it like this?

| Decision | In short |
|---|---|
| [0001](decisions/0001-handler-function.md) | An actor is a state and a function, not a trait |
| [0002](decisions/0002-actors-end-with-their-block.md) | An actor lives inside its `spawn` call |
| [0003](decisions/0003-replies-are-linear.md) | A `Reply` can't be dropped, so messages know how to decline |
| [0004](decisions/0004-bounded-mailboxes.md) | Every mailbox has a fixed size |
| [0005](decisions/0005-cancellation.md) | A cancelled actor closes its own mailbox |
| [0006](decisions/0006-answers-without-sleeping.md) | An asker watches for its answer before it sleeps |
| [0007](decisions/0007-many-actors-are-scheduled.md) | Many actors will share a few workers. Not built yet |
