# pulse

Small actors for Blood. The library is one file, `lib.blood`.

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
