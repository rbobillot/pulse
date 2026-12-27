---
kind: state
description: What works now, what is unverified, and what comes next. Start here to resume work.
paths: []
checked: 58cb141
---

# Status

Updated 2026-12-27. Nothing is published: no remote and no tag. The license is MIT.

**Works.** `spawn`, `send`, `try_send`, `ask`, `ask_timeout`, `stop`, `share`, on Blood 0.0.25. Handlers can use services. Twenty-one tests cover fibers, under many task orders, and real threads, and five examples run in the gate. Installing from a git address works with `caps: [.Scheduler]`, tried with a local `file://` address.

**Not verified:**

- More than 64 actors at once. Others report about 253 waiting tasks as the ceiling ([blood-issues.md](blood-issues.md)).
- Windows. Linux x86-64 runs the whole gate. On macOS with Apple silicon, the tests, the race and memory checkers and four examples passed at `be36740`, not the docs step.
- Installing from GitHub, since there is no repository there.

**Waiting for the maintainer:**

- Where to publish, and whether to offer it to Blood as `pkg/actor`: Blood asks for plain package names.
- A docs site, planned for later with hemadoc.

**Next:** many actors on few threads. The design is chosen in [decision 7](decisions/0007-many-actors-are-scheduled.md). Its public functions aren't.
