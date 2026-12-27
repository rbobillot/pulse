---
kind: decision
description: Why a Reply must be used exactly once, and why every message type implements Message.
paths: [lib.blood]
checked: 52f8fba
---

# 3. A `Reply` can't be dropped

**Context.** In many actor libraries, a handler that forgets to answer leaves the other side waiting, and nothing tells you.

**Decision.** `Reply` is `linear`, so Blood refuses a handler that drops one. A message that holds a `Reply` is then linear too, and pulse can't throw it away either. So each message type implements `Message.decline`.

**Consequences.**

- Forgetting to answer is a compile error: `linear_not_consumed`.
- Each message type needs a small `decline`, even when it carries no reply.
- A handler can still keep a `Reply` and never answer. Nothing catches that.

**Evidence.** Tried by hand with Blood 0.0.25: `examples/counter.blood` with `.Total(_reply) => ()` in `count` doesn't compile. The gate has no test for it.
