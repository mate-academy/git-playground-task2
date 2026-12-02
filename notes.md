# Lesson 2 — let Claude write the commit message


## Quick message (the one you'd dash off)

search finds partial words

## Claude's commit message

```
Fix search to match notes that contain the term

`matches()` compared each note's text to the search term with `===`,
so `notes search milk` only found a note whose whole text was "milk"
and missed notes like "buy milk". The search command is meant to list
every note that contains the term, so use `String.prototype.includes`
instead.

This makes the two failing search tests pass; all three tests are green.
```

## Comparison

Claude's message explains the why as well as the what. It says what was wrong (exact `===` match), gives a concrete example of the bug, says what the command is meant to do, and confirms the tests pass. "fix search" only says which area changed, so someone reading the history later would have to open the diff to understand it.
