# Commit message: mine vs. Claude's

## My quick message (written first)
`fix search`

## Claude's message (commit f26849b)
```
Fix search to match notes that contain the term

matches() compared note.text === term, so `notes search milk` only
returned a note whose whole text was exactly "milk". Use
String.prototype.includes so search lists every note that contains
the term, as the README describes.

Tests: npm test now passes 3/3 (was 1/3).
```

## Comparison
Claude's message is clearly better. Mine only says *what* area changed. Claude's subject line says what the fix does, the body explains *why* it was broken (exact match instead of contains), with a concrete example, and it confirms the tests pass. Someone reading `git log` months from now would understand the change without opening the diff.
