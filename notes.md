# Lesson 2: my message vs. Claude's

**My quick version:** `fix search`

**Claude's version:** `Fix search so it matches notes containing the term`, with a body.

**Compare:** mine says that something was fixed. Claude's says what was wrong (`===` compared the whole text), what a user saw (searching "milk" missed "buy milk"), why `includes` is right, and what did not change (matching is still case-sensitive). Someone reading `git log` later can understand the fix without opening the diff.
