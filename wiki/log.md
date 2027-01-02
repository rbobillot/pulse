---
kind: state
description: What happened, oldest first, one or two lines each.
paths: []
checked: 52f8fba
---

# Log

Newest last. Entries are never changed.

## [2026-12-27] create | First version, with an `Actor` trait

Handlers could not use services, because Blood's trait methods can't declare `needs`.

## [2026-12-27] redesign | Handlers became functions

Services work, and the trait and its `stopped` hook are gone ([decision 1](decisions/0001-handler-function.md)).

## [2026-12-27] fix | Two cancellation bugs, found by an outside review

A cancelled actor kept accepting messages, and a cancelled caller was told `Declined` ([decision 5](decisions/0005-cancellation.md)).

## [2026-12-27] docs | Examples, docs, wiki and gate

## [2026-12-27] speed | `ask` is about five times faster, and can time out

Askers watch for the answer before they sleep ([decision 6](decisions/0006-answers-without-sleeping.md)). An outside review found no lost wakeup, and two loose ends in the timeout, now fixed or documented. Then the new `reviewer` and `safety` roles found that a cancelled caller was told `Declined` again, and that the first fix was wrong under fibers.

## [2026-12-27] tests | Fiber tests take a seed

## [2026-12-27] agents | Six roles in `.agents/roles/`

## [2026-12-27] mac | Tests and benchmarks pass on a Mac mini M4

The numbers are in [decision 6](decisions/0006-answers-without-sleeping.md).

## [2026-12-27] study | Many actors on a few threads

Two designs, measured on two machines. Scheduled won ([decision 7](decisions/0007-many-actors-are-scheduled.md)).

## [2026-12-27] build | The pool

Thousands of actors on up to 32 workers ([decision 8](decisions/0008-the-pool.md)). A `Ref` can now be used in a `fork` directly.

## [2026-12-27] publish | On GitHub, with the gate in CI

## [2026-12-27] release | release-please, and Conventional Commits

## [2026-12-27] build | `pool_with`

Actors start actors and keep addresses ([decision 9](decisions/0009-states-that-hold-addresses.md)). A review found that a cancelled pool left some askers waiting.

## [2026-12-27] build | `me.watch`

An actor hears when another one ends ([decision 10](decisions/0010-news-of-actors-that-ended.md)). The inbox got smaller on the way.

## [2026-12-27] tests | `closes_soon` waits by time

It counted tries, and failed once on a busy machine: a cancelled actor took up to 189 ms to close, in 0.2.0 too.

## [2026-12-27] decision | no restart API

A handler that catches a failure and replaces its state does all that [#8](https://github.com/rbobillot/pulse/issues/8) asked for ([decision 11](decisions/0011-no-restart-api.md)). It's an example and a section in the docs.

## [2026-12-27] build | `me.after`

An actor can send itself a message for later ([decision 12](decisions/0012-reminders.md)). A ticket now knows the place of its message.

## [2026-12-27] found | addresses of a type whose messages hold addresses

Blood refuses messages with the address of another type whose messages hold addresses as well, in 0.3.0 too. First we thought that the two had to hold each other's. A control that should have compiled showed that a plain chain is enough. It's in [the docs](../docs/failures.md#unsupported-budget-when-you-build) and the backlog.

## [2026-12-27] build | `ask_ref`

An answer can be an address, so an actor can keep the names of others ([decision 13](decisions/0013-names.md)).

## [2026-12-28] build | types that know each other

Three types of actors can hold each other's addresses, or four in a row ([decision 14](decisions/0014-depth.md)). The line holds numbers now, and waiting messages are in drawers on the shelves. With gaps between the numbers, two workers on a Mac are three times as fast.

## [2026-12-28] build | `me.forget`

An actor can take back a reminder or a watch, even one that is due already ([decision 15](decisions/0015-forget.md)). `me.after` and `me.watch` now return a `Pending`.
