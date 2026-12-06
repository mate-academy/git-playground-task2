# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A tiny zero-dependency Node.js CLI notes tool, used as a practice repo for a git/commit-message lesson. CI (`.github/workflows/ci.yml`) runs `npm test` on pull requests with Node 22.

## Commands

- `npm test` — run all tests (`node --test`)
- `node --test tests/notes.test.js` — run a single test file
- `node --test --test-name-pattern="<pattern>"` — run tests matching a name
- `node notes.js add <text> | list | search <term> | delete <id>` — run the CLI (`npm start -- <args>` also works)

## Architecture

- `notes.js` — entry point; a `switch` on the command that does arg parsing and printing only.
- `lib/store.js` — all persistence and search logic. Notes live in `notes.json` at the repo root (gitignored, created on first write; `load()` falls back to `{ nextId: 1, notes: [] }` if missing or invalid). `matches(notes, term)` is the pure search predicate that tests target directly.
- `lib/config.js` — app settings (currently only `SESSION_TIMEOUT_MINUTES`, which is only echoed in the CLI help text).

## Known state

- The README says the repo ships with an intentional bug: `matches` in `lib/store.js` uses exact equality (`note.text === term`) instead of substring matching, so two of the three tests in `tests/notes.test.js` fail until it is fixed. Don't assume failing tests there indicate a broken environment.
