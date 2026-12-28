---
kind: guide
description: Recipes. For each common kind of change, what must change with it and what proves it.
paths: [lib.blood, pool.blood, watch.blood, later.blood, examples, docs, scripts/gate, bench]
checked: 5f6ea2f
---

# To change something

Every recipe starts with a failing test and ends with `scripts/gate`.

## Change or add a public function

1. Edit `lib.blood`, `pool.blood`, `watch.blood` or `later.blood`, with a `///` comment that says what the signature doesn't.
2. Add a `check_` function to `lib_tests.blood`, `pool_tests.blood`, `pool_with_tests.blood`, `watch_tests.blood`, `later_tests.blood` or `forget_tests.blood`, and call it from a `fibers:` and a `threads:` test.
3. Update [the reference](../docs/reference.md), and the guide or patterns if a reader would use it there.
4. If it adds a field that depends on the message, check that an address doesn't lead to it: `depth_tests.blood` must still build ([decision 14](decisions/0014-depth.md)).
5. If it touches the task or a channel, reread the invariants in [design.md](design.md#invariants), and run the race check: `blood test --tsan -k threads:`.

## Add an error

Add the variant to `Error` in `lib.blood`, then the table in [When things fail](../docs/failures.md#the-four-errors). `ask_secret` in `examples/busy.blood` matches every variant, so the build shows you that one.

## Make something faster

Measure before and after with `bench/speed.blood`, or `bench/crowd.blood` for the pool, as the [performance role](../.claude/agents/performance.md) says. Put what you tried in a decision page, failures included.

## Change an example

The docs quote `examples/` line by line. Copy the new lines into the page: the gate names each Blood snippet that is in no tracked file. If the output changes, update it in `scripts/gate` and in the README.

## Fix a timing bug

Make the order certain in the test, with a channel the handler waits on. Repeat it with `BLOOD_NO_VERDICT_CACHE=1`, or Blood answers from its cache. Then undo the fix and see the test fail ([lessons.md](lessons.md)).

## Change a picture

The SVG files in `docs/assets/` are written by hand. Update `<desc>` and the `alt` text with them, and look at the result: `rsvg-convert docs/assets/banner.svg -o /tmp/banner.png`.

## Make a release

Merge the pull request that release-please keeps open. Before that:

1. Its version should match what changed: a break in the API needs a title with `!`.
2. CI doesn't run on it, because a workflow opened it. It changes only version numbers and `CHANGELOG.md`, so look at `main` instead: it has to be green.
3. If speed changed since the last release, measure again and update the README and `docs/assets/scaling.svg`.

A page that names the current version needs the `x-release-please` marks around it, and its path in `.github/release-please-config.json`.
