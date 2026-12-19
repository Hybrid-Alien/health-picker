# 500 suggestions — health app

A static, right-to-left Arabic page with 500 numbered, tappable suggestions for building and
improving the Android health tracker, grouped into nineteen sections.

Picks save on the device (localStorage) and post themselves to a Google Form that writes into
the "Health app picks (الردود)" sheet, so no copying or sending is needed. Rows are
`client|kind|id|text`, where kind is tap, untap, snap, clear, done or bye.

- `index.html` — the page
- `suggestions.md` — the full id → suggestion list

Open `index.html#selftest` for the built-in self-check.
