---
kind: state
description: What works now, what is unverified, and what comes next. Start here to resume work.
paths: []
checked: 58cb141
---

# Status

Updated 2026-12-27. Nothing is published: no remote, no tag, no license.

**Works.** `spawn`, `send`, `try_send`, `ask`, `stop`, `share`, on Blood 0.0.25. Handlers can use services. Seventeen tests cover fibers and real threads, and five examples run in the gate. Installing from a git address works with `caps: [.Scheduler]`, tried with a local `file://` address.

**Not verified:**

- More than 64 actors at once. Others report about 253 waiting tasks as the ceiling ([blood-issues.md](blood-issues.md)).
- macOS and Windows. Everything was run on Linux x86-64.
- Speed. Nothing was measured.
- Installing from GitHub, since there is no repository there.
- A full outside review. One was started and stopped halfway; it found the two bugs behind [decision 5](decisions/0005-cancellation.md).

**Waiting for the maintainer:**

- A license. Without one, others may not use the code.
- Where to publish, and whether to offer it to Blood as `pkg/actor`: Blood asks for plain package names.
- A docs site, planned for later with hemadoc.

**Next:** a timeout for `ask`, the first entry of [backlog.md](backlog.md).
