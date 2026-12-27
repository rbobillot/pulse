---
kind: state
description: What works now, what is unverified, and what comes next. Start here to resume work.
paths: []
checked: 52f8fba
---

# Status

Updated 2026-12-27. Public at <https://github.com/rbobillot/pulse>, version 0.1.0. The license is MIT.

**Works.** `spawn` for one actor and `pool` for thousands, with the same `Ref`, on Blood 0.0.25. The tests cover fibers, under many task orders, and real threads. CI runs the gate, the race checker and the memory checker on Linux x86-64 and on macOS with Apple silicon.

**Not verified:**

- Windows, and Linux on ARM.
- A pool that runs for hours.

**Waiting for the maintainer:**

- Whether to offer pulse to Blood as `pkg/actor`: Blood asks for plain package names.
- Whether to report [the fork in a loop](blood-issues.md#a-fork-in-a-loop) to Blood.
- A docs site, planned for later with hemadoc.

**Next:** see the [backlog](backlog.md). State that can hold addresses is what people will miss first.
