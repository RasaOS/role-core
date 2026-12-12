# CLAUDE.md — role-core

You are in **`rasa.role.core`**, the template every RasaOS role forks from
(canon SA-038). It is not a role to load and not the tenant.

## Shape (locked by canon SA-038 + galt ADR 0064)

- The payload is at the root (`role.json`, `prompt.md`, `.claude-plugin/`): galt passes the repo root as `--plugin-dir`. `content/` is optional (role skills only).
- `rasa.json`: `kind: role`, `nature: brain`, name `rasa.role.<id>`, repo `RasaOS/role-<id>`, the role's id and version under `rasa`, and `rasa.corpora`.

## Rules

1. **Changes here change every future role.** Keep the template generic; anything role-specific belongs in a fork.
2. **Nothing that widens.** No `settings.json`, `.mcp.json` or `hooks/`; `permissions` stays `[]`.
3. **One version everywhere:** `VERSION`, `rasa.json`, `plugin.json`, the README `**Version:**` line, the top `CHANGELOG.md` heading.
4. **Gate:** `RASA_SCHEMA_DIR=<schema checkout> bin/check-role` GREEN before every commit. `bin/check-role` is copied byte for byte into every fork; change it here first.
5. **Public.** Never put a secret or customer data in it.
