---
id: pl-m4gzt
title: show --json silently overwrites config fields named body, blocks, or comments
type: bug
status: open
related: pl-q0qwg
created: 2026-11-29
---

FIELD_RE in config.py accepts any lowercase name as a field, so a config can declare a field called body, blocks, or comments. show --json builds its row from json_fields and then sets those keys, so the issue's own value for that field is silently replaced in the output. Parsers fail closed: config validation should reject these names as field names, with a test.
