# Contributing

Bug reports, questions, docs fixes and code are all welcome. A small change can go straight to a pull request. For a bigger one, open an issue first, so that nobody works for nothing.

## Set up

You need [Blood](https://github.com/anomalyco/blood) and Clang 16 or newer. pulse was last checked with Blood 0.0.25. In a clone of this repository:

```sh
blood run examples.counter.main   # see it work
scripts/gate                      # run every check, in a few seconds
```

The gate also checks the links and snippets in the docs when it finds [hemadoc](https://github.com/rbobillot/hemadoc). Without it, that step is skipped, which is fine for most changes. To include it, put `hemadoc` in your `PATH`, or its path in `HEMADOC`.

## Find your way

| Path | What it is |
|---|---|
| `lib.blood` | One actor: `spawn`, `Ref`, `Reply`, `Error` |
| `pool.blood` | Thousands of actors on a few workers |
| `watch.blood` | News of actors that ended |
| `later.blood` | Messages an actor sends itself for later |
| `lib_tests.blood`, `pool_tests.blood`, `pool_with_tests.blood`, `watch_tests.blood`, `later_tests.blood` | Their tests, on fibers and on real threads |
| `examples/` | Small programs. The docs quote them |
| `bench/` | What the published numbers come from |
| `docs/` | For people who use pulse |
| [`wiki/`](wiki/index.md) | For people who change it: the design, the reasons, what is next |

Looking for something to do? The [backlog](wiki/backlog.md) lists ideas, with what is known about each.

## Send a change

1. For a bug, write a test that fails first.
2. Make the change. [To change something](wiki/changes.md) says what goes with it.
3. Run `scripts/gate`. It has to end with `gate: green`.
4. Commit with [Conventional Commits](https://www.conventionalcommits.org/), and give the pull request a title of the same form: [see below](#commits-and-releases).
5. Say in the pull request what changes for someone who uses pulse, and why.

## Commits and releases

We squash each pull request into one commit, named after its title. That title decides the next version and what the changelog says, so write it for someone who uses pulse:

| Title | Next version |
|---|---|
| `fix: wake a sender that waits for room`, or `perf:` for speed | 0.1.0 → 0.1.1 |
| `feat: let a state hold addresses` | 0.1.0 → 0.2.0 |
| `feat!: rename Ref.stop`, with `!` for a change that breaks programs | 0.1.0 → 0.2.0, as long as pulse is before 1.0 |
| `docs:`, `test:`, `refactor:`, `ci:`, `build:`, `chore:`, `style:` | No release by itself |

[release-please](https://github.com/googleapis/release-please) keeps a pull request open with the next version and its changelog. Merging that one makes the release. Never change a version number or `CHANGELOG.md` by hand.

## Working with an agent

Working with a coding agent is fine: [AGENTS.md](AGENTS.md) is where it starts. You answer for what you send, so read it first.

By contributing, you agree that your work is under the [MIT license](LICENSE).
