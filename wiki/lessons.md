---
kind: record
description: Mistakes made here, one short entry each, with what to do instead.
paths: []
checked: 58cb141
---

# Lessons

- **Look for a way around before blaming the language.** The first version could not do I/O in handlers, and an issue for Blood was about to be written. A comment on an existing issue showed that callbacks can do what trait methods can't, and the design changed instead.
- **A test must not depend on who wins a race.** Two cancellation tests expected `Cancelled` and failed 68 times out of 73, because the actor sometimes answered first. One now holds the actor at a gate, the other accepts both outcomes.
- **Undo the fix to test the test.** That is how the race above showed up: a test failed for a fix it had nothing to do with.
- **Write the Blood version next to a claim.** Blood went from 0.0.21 to 0.0.25 during the first day, and one of the limits we had met was gone.
- **Ask for a review from someone who didn't write it.** It found two bugs that ten passing tests and the race checker had missed.
