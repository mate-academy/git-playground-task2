# Notes about this repo

## What it is
A tiny command-line notes tool (`notes-cli`, MIT licence, no dependencies). It is the practice repo for Unit 4, Lesson 2: make one small change and commit it with a clear message.

## How it is laid out
- `notes.js` is the entry point. It reads the command from the command line and calls the store.
- `lib/store.js` loads, saves, adds, removes and searches notes. Notes are kept in `notes.json`, which is git-ignored and created on first use.
- `lib/config.js` holds app settings. Currently only `SESSION_TIMEOUT_MINUTES` (15), which `notes.js` mentions in its help text.
- `tests/notes.test.js` tests the search behaviour using Node's built-in test runner.
- `.github/workflows/ci.yml` runs `npm test` on every pull request (Node 22).

## Commands
- `node notes.js add <text>` adds a note
- `node notes.js list` lists all notes
- `node notes.js search <term>` lists notes containing the term
- `node notes.js delete <id>` deletes a note

Run the tests with `npm test`.

## Expected results
Claude will comment with a fix and the diff.

## The search bug and its fix
The starter repo shipped with a deliberate bug. `matches()` in `lib/store.js` compared the note text with `===`, so a search only found notes whose text was exactly the search term. Two of the three tests failed because of this.

The fix is one line: `note.text === term` became `note.text.includes(term)`. All three tests now pass (3 pass, 0 fail). The change is in commit `ff03b90`.

## Quick commit message
My own quick commit-message draft to compare with Claude I used was: "Stage my changes and commit with a good message in NOTES.md"

## Things to know
- The "no results" test passes even when search is broken, so only the other two tests reveal the bug.
- Search is case-sensitive: "Milk" will not find "buy milk". The tests do not ask for this to change.
- The README suggests jotting your own commit message in `notes.md` before asking Claude to write one, so you can compare the two.
