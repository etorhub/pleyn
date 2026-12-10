---
title: "oob-table-corrupted"
description: "A bare table tag before an out-of-band table makes htmx drop the table."
---

## The failure

htmx parses a response inside one `<template>`. That is the only reason a stray
`<tr>`, `<td>`, or other table-context tag survives outside a `<table>` at all.
The cost is that the parser stays in table-insertion mode for everything that
follows, and a `<table>` encountered one `<template>` deep while in that mode
is **ignored**, not inserted.

So a delete whose main swap is a hidden `<tr>`, sent ahead of an out-of-band
node that carries the rebuilt table, looks fine on the wire and lands empty.
No console error, no server-side symptom. The list is gone until the next full
reload.

## Why nothing else sees it

The response body contains the table. A test that asserts on the body finds it.
The browser that receives the response does not: the table was dropped while
the response was parsed, before any swap ran.

## The fix

Answer the main swap with a comment when the rebuilt table already travels out
of band. A comment does not leave the parser in table-insertion mode, so the
table that follows is inserted.

Order matters. An out-of-band table that comes *before* the orphan tag is
fine — the parser has not yet been left in that mode. The rule only fires when
the orphan comes first.

Fixture: `BARE_ROW_THEN_OOB_TABLE` / `COMMENT_THEN_OOB_TABLE` in
[Fixtures](/htmx-contract/fixtures/).
