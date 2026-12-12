# Changelog — role-core

## 0.1.0 — 2026-12-11

First release: the role template for canon SA-038's `role` kind. Shape taken
from the 32 existing `role-*` repos (`role.json`, `prompt.md`,
`.claude-plugin/plugin.json`, `bin/check-role`), with `kind: role`,
`nature: brain`, name `rasa.role.<id>` and an empty `rasa.corpora` slot.
`bin/check-role` check 1 now expects that shape and still passes the
pre-SA-038 `kind: module` / `rasa.module.role.<id>` shape with a note, so the
existing roles can take the new gate before they move.
