---
id: pl-q0qwg
title: Print an issue's file path
type: feature
status: closed
priority: low
related: pl-m4gzt
created: 2026-11-29
---

An issue's body has no editing command, which is deliberate: editing the file in an editor shows a reviewable diff, where replacing the whole body from stdin does not. But nothing tells a reader where the file is. `show` (and `show --json`) print the header and body without the path, and `new` prints only the id, so a reader works the path out from the fan-out layout (`issues/<character>/<id>.md`) or from `git status`.

Proposed: a way to get the path from an id or a unique prefix of one, e.g. `punch show <id> --path` printing just the path, and a `"path"` key in `show --json`.

Open question: should `new` print the path as well as the id? Its one-line output is easy for scripts to read, so changing it may break a caller; a flag, or the JSON key above, avoids that.
