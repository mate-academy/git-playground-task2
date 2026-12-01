# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

A small command-line notes tool used as the practice repo for Unit 4, Lesson 2 (committing well). The learner makes one small fix and has Claude commit it with a clear message.

- The starter ships with a deliberate bug: `matches` in `lib/store.js` compares for equality instead of containment, so two `search` tests fail. A red test run on the untouched starter is expected. The intended fix is one line. Once fixed, `search` is a case-insensitive substring match.
- Commit messages should explain why the change was made, not just what changed.
- The lesson flow is: run tests, confirm they pass, commit on a new branch, then open a PR against the main repository (not the fork).
- The README has the learner draft their own commit message in `notes.md` or a scratch note, to compare with Claude's. `notes.md` is not gitignored, so keep it out of the commit.

## Commands

There are no dependencies, build step, or linter.

```sh
npm test                                                   # all tests (node:test)
node --test tests/notes.test.js                            # one file
node --test --test-name-pattern="single containing"        # tests matching a name
node notes.js <add <text> | list | search <term> | update <id> <text> | delete <id>>
```

CI (`.github/workflows/ci.yml`) runs `npm test` on Node 22, on pull requests only.

## Architecture

CommonJS, split into three layers:

- `notes.js`: argument parsing and all console output.
- `lib/store.js`: all persistence. Every operation reloads and rewrites the whole `notes.json`, which lives at the repo root regardless of the current working directory. A missing or unparseable file is treated as empty, so the next write replaces it.
- `lib/config.js`: app settings. `SESSION_TIMEOUT_MINUTES` is only printed in the help text; nothing enforces it.

`matches(notes, term)` is a pure function, exported separately from `search` so tests can pass in fixture data without touching `notes.json`.
