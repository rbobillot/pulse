---
kind: state
description: What works now, what is unverified, and what comes next. Start here to resume work.
paths: []
checked: 52f8fba
---

# Status

Updated 2026-12-28. Public at <https://github.com/rbobillot/pulse>. release-please makes the [releases](../CONTRIBUTING.md#commits-and-releases). The license is MIT.

**Works.** `spawn` for one actor, `pool` for thousands, and `pool_with` for actors that start others, keep addresses, watch each other, send themselves reminders and take those back, all with the same `Ref`, on Blood 0.0.25. The tests cover fibers, under many task orders, and real threads. CI runs the gate, the race checker and the memory checker on Linux x86-64 and on macOS with Apple silicon.

**Not verified:**

- Windows, and Linux on ARM.
- A pool that runs for hours.

**Waiting for the maintainer:**

- Whether to offer pulse to Blood as `pkg/actor`: Blood asks for plain package names.
- A docs site, planned for later with hemadoc.

**Next:** see the [backlog](backlog.md).
