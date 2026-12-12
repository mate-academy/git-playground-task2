# Notes

## Search fix

`notes search <term>` now returns every note whose text **contains** the term,
not only notes whose text is exactly equal to it.

- Cause: `matches()` in `lib/store.js` used `note.text === term`.
- Fix: use `note.text.includes(term)`.
- Tests: `npm test` in `tests/notes.test.js` covers multiple, single and no matches.

Known gap: search is still case-sensitive (`Milk` does not match `milk`).
