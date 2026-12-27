# pulse

Small actors for Blood. The library is two files: `lib.blood`, and `pool.blood` for thousands of actors.

- How to use it: [README.md](README.md) and [docs/](docs/guide.md).
- Why things are the way they are, and what is next: [wiki/index.md](wiki/index.md). Resuming work? Start with [wiki/status.md](wiki/status.md).
- Setup and how to send a change: [CONTRIBUTING.md](CONTRIBUTING.md).
- What goes with a change: [wiki/changes.md](wiki/changes.md).

## Rules

1. `scripts/gate` is the definition of healthy. Run it before every commit. Never weaken a test to get past it.
2. Blood is young: run `blood guide TOPIC` rather than guess (`blood guide list` names the topics).
3. A bug fix starts with a test that fails without it.
4. Write the simplest code that works. The README and docs describe only what is built.
5. Code wins over the wiki. Fix the page you find wrong, by the rules of the [wiki-maintain skill](.agents/skills/wiki-maintain/SKILL.md).

## Roles

[`.agents/roles/`](.agents/roles) holds one brief per kind of work. Claude Code and Cursor load them as subagents; anyone else can read the file and follow it. Give a role the diff and the goal, not your conclusion.

| After you | Ask |
|---|---|
| Touched a channel, slot, atomic, task or cancellation | [`safety`](.agents/roles/safety.md) |
| Fixed a bug or added a function | [`tester`](.agents/roles/tester.md) |
| Tried to make something faster | [`performance`](.agents/roles/performance.md) |
| Changed workers, mailboxes or how many actors fit | [`elasticity`](.agents/roles/elasticity.md) |
| Finished any code change | [`reviewer`](.agents/roles/reviewer.md) |
| Changed the public API, an example or the docs | [`newcomer`](.agents/roles/newcomer.md) |

Ask only the roles whose row applies. The gate is always needed.
