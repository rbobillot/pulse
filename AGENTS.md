# pulse

Fast, lightweight actors for Blood. The library is four files: `lib.blood`, `pool.blood` for thousands of actors, `watch.blood` for news of those that ended, and `later.blood` for messages an actor sends itself.

- How to use it: [README.md](README.md) and [docs/](docs/guide.md).
- Why things are the way they are, and what is next: [wiki/index.md](wiki/index.md). Resuming work? Start with [wiki/status.md](wiki/status.md).
- Setup and how to send a change: [CONTRIBUTING.md](CONTRIBUTING.md).
- What goes with a change: [wiki/changes.md](wiki/changes.md).

## Rules

1. `scripts/gate` is the definition of healthy. Run it before every commit. Never weaken a test to get past it.
2. Blood is young: run `blood guide TOPIC` rather than guess (`blood guide list` names the topics).
3. A bug fix starts with a test that fails without it.
4. Write the simplest code that works. The README and docs describe only what is built.
5. Commits and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/). Pick the type by what changes for someone who uses pulse: `feat`, `fix` and `perf` make a release, `!` says that programs break. [CONTRIBUTING.md](CONTRIBUTING.md#commits-and-releases) has examples.
6. Work on a branch and open a pull request. Never push to `main`, and never change a version or `CHANGELOG.md` by hand: release-please does.
7. Code wins over the wiki. Fix the page you find wrong, by the rules of the [wiki-maintain skill](.claude/skills/wiki-maintain/SKILL.md).

## Roles

[`.claude/agents/`](.claude/agents) holds one brief per kind of work. Claude Code and Cursor load them as subagents; anyone else can read the file and follow it. Never add a symbolic link to share them: Blood can't install a package that contains one. Give a role the diff and the goal, not your conclusion.

| After you | Ask |
|---|---|
| Touched a channel, slot, atomic, task or cancellation | [`safety`](.claude/agents/safety.md) |
| Fixed a bug or added a function | [`tester`](.claude/agents/tester.md) |
| Tried to make something faster | [`performance`](.claude/agents/performance.md) |
| Changed workers, mailboxes or how many actors fit | [`elasticity`](.claude/agents/elasticity.md) |
| Finished any code change | [`reviewer`](.claude/agents/reviewer.md) |
| Changed the public API, an example or the docs | [`newcomer`](.claude/agents/newcomer.md) |

Ask only the roles whose row applies. The gate is always needed.
