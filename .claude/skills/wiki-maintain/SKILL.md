---
name: wiki-maintain
description: Use when a decision is made, `lib.blood` changes shape, a wiki page disagrees with the code, or you add or review a page in `wiki/`. Holds the rules of the wiki.
---

# The wiki and its rules

The wiki is what agents read first, so that a session starts from what earlier ones learned. A wrong sentence costs more than a missing one, because readers believe it.

## Read

1. Open `wiki/index.md`, then the one page it names for your task.
2. `scripts/gate` ends with a note for each page whose code changed since it was checked. Read those with care.
3. The code wins. If a page is wrong, fix it in the same change.

## Write

Write when you learned something the next session would have to find out again: a reason, an invariant, a trap, a failed attempt. Don't write what a reader gets by opening the file.

| You | Update |
|---|---|
| Chose between real alternatives | A new page in `decisions/` |
| Changed an invariant | `design.md` |
| Changed what a common change requires | `changes.md` |
| Made a mistake worth one line | `lessons.md` |
| Hit a limit or bug in Blood | `blood-issues.md`, with a way to reproduce it and the version |
| Finished something | `status.md`, rewritten, and one entry in `log.md` |
| Found work to do | `backlog.md` |

## Front matter

The same four fields on every page, one line each:

| Field | Meaning |
|---|---|
| `kind` | `index`, `state`, `guide`, `module`, `decision` or `record` |
| `description` | One plain sentence that lets a reader decide whether to open the page |
| `paths` | Files and folders the page makes claims about, such as `[lib.blood, examples]`. Empty when it describes no code |
| `checked` | The commit at which somebody compared **every** claim with the code. After fixing one line, leave it |

## Rules by kind

- `status.md` is rewritten, and true today. `log.md` only grows.
- A decision is never rewritten: context, decision, consequences, evidence. To change one, write a new page with the next number, and add `Superseded by [decision N](NNNN-title.md).` under the old title.
- Numbers come with the command, the machine and the commit.

## Style

- Check each claim in the code first. Mark what you only infer as "inferred". Call an unknown reason unknown.
- Point to code by path and function name, never by line number. Name the test that proves a claim.
- One fact, one place. If `docs/` says it, link to it. `docs/` is for people who use pulse, the wiki for those who change it.
- Short sentences and simple words. A table only for things a reader looks up or compares.
- Write as if the repository were public: nothing from private projects, no personal paths, no addresses.

## Before you finish

- [ ] New pages are in git (`git add`) and in `wiki/index.md`.
- [ ] `scripts/gate` is green, with `hemadoc` in the `PATH` or in `HEMADOC`, so that links are checked.
- [ ] Functions and test names in backticks exist: no tool looks for them.
