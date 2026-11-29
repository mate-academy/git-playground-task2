# Lesson 2 notes

## My quick commit message (written before Claude's)

fix search

## Claude's commit message

Fix search to match notes that contain the term

## Comparison

My quick message says only that something about search was fixed. Claude's message names the behavior (substring matching instead of exact matching) and explains why the change was needed: `search` returned a note only when its whole text equalled the term, so searching for "milk" missed "buy milk". It also records that the tests now pass. It answers why the change was made, not only what changed.
