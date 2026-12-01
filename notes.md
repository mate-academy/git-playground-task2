# Lesson 2 — let Claude write the commit message

## My quick commit message

fix search

## Claude's commit message

```
Fix search to match notes that contain the term

`matches()` compared each note's text to the search term with `===`,
so `notes search milk` only found a note whose whole text was exactly
"milk" and missed notes like "buy milk". Use `String.includes()` so
search returns every note whose text contains the term, as the README
describes.

All three tests in tests/notes.test.js now pass.
```

## Comparison

Claude's message is clearly better. My "fix search" only says *what* area changed, while Claude's explains *what was wrong* (an exact `===` match instead of "contains"), *why it mattered* (searching "milk" missed "buy milk"), and confirms the tests pass. Someone reading the history later would understand the change without opening the diff.

---
*How this was done: the fix, the test run and the commit were made by Claude at my request.*
