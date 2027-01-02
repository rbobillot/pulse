---
kind: record
description: Mistakes made here, one short entry each, with what to do instead.
paths: []
checked: 52f8fba
---

# Lessons

- **Look for a way around before blaming the language.** The first version could not do I/O in handlers, and an issue for Blood was about to be written. A comment on an existing issue showed that callbacks can do what trait methods can't, and the design changed instead.
- **A test must not depend on who wins a race.** Two cancellation tests expected `Cancelled` and failed 68 times out of 73, because the actor sometimes answered first. One now holds the actor at a gate, the other accepts both outcomes.
- **Undo the fix to test the test.** That is how the race above showed up: a test failed for a fix it had nothing to do with.
- **Write the Blood version next to a claim.** Blood went from 0.0.21 to 0.0.25 during the first day, and one of the limits we had met was gone.
- **Ask for a review from someone who didn't write it.** It found two bugs that ten passing tests and the race checker had missed.
- **Test the theory about what is slow.** The channel made for each question looked like the cost of `ask`. Replacing it changed little: the time went to threads falling asleep. A few tiny programs, each with one difference, showed it in a minute.
- **When you replace code, list what the old code guaranteed.** The faster `ask` lost one `cancelled_or`, and a cancelled caller was told `Declined` again. All 19 tests passed. The reviewer found it by reading the old version.
- **Benchmark as a user would.** Our first program showed 14 ns for `send`. The one in the repository shows about 50, so that is the number we give.
- **A first prototype measures its author, not the design.** The scheduled one looked up to thirty times slower than pinned. Most of that was a queue too big for Blood's fast path. Time each piece alone before you drop an idea.
- **Test what a queue does when it overflows, not only that it survives.** All 5,000 messages of our overflow test arrived, so it passed. In which order, nobody had asked, and one actor could keep all the others out.
- **Install it the way a user does, after every change.** Installing had worked once. Then four symbolic links came in for the agent roles, and Blood refuses a package that contains one. All checks passed, because the examples use the package next to them. Somebody who followed the README found it in a minute.
- **Search for a bug by its error, not by your own words for it.** "fork in a loop" found nothing. `UseUninit`, from the message, led to the report and its fix.
- **Keep the end of a benchmark out of the timing.** Asking 10,000 actors for their totals, one by one, took longer than the load itself.
- **When something new can reach an actor, check every place that assumed nobody could.** An ending actor left its inbox open for a moment, which was safe for as long as only addresses led to it. News of other actors made it a crash. A test with random timing found it, and reading had not.
- **Look for your own leftovers before you measure.** A test we had broken on purpose still ran after its time was up, and kept two cores busy for twenty minutes of benchmarks.
- **When a struct grows and everything slows down, look at what lies next to what.** We blamed the size first, then the new check. Three variants later it was a polled field beside one that changes with every message.
- **Try the types that users will write.** Our tests had one type of message each. A type with the address of another, whose messages hold addresses as well, had never compiled with `pool_with`.
- **Cut a failing program down before you say why it fails.** We took a refused type for a limit on the number of steps, and wrote so in a public report. A version with only the types showed that it was the depth.
- **A test on threads can't count on two messages arriving close together.** One sent a reminder of 1 ms and then a message that forgets it. On a busy CI machine the sender paused in between, and the reminder rightly came. What has to happen within some time belongs in one turn of one handler.
- **Remove each check once and see which test complains.** The number of a watch was compared, but no test noticed when we took that out. The test only gave the seat to another actor, not the place of the message.
- **A slowdown you can't explain may point to a speedup.** Smaller entries made the pool's line slower. Asking why showed that the old ones had always been too small, and large ones made it up to three times as fast.
- **Measure two builds that differ only in unused code.** One build of the same version can be 10% faster than the next, always. Then one build of each proves nothing.
