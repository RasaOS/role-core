# role-core

**Version:** 0.1.0 · `rasa.role.core` · public · template

The template every RasaOS **role** forks from. A role is a brain told to be
someone (canon SA-038): a domain teaches a field, modules add structure, and a
role says who the session is.

| File | What it is |
|---|---|
| `role.json` | The role's fields (id, name, summary, version, consumers, knowledge, takes, kinds, grants, optional `crew`). galt publishes them to `/tenant_config/roles/<id>`. |
| `prompt.md` | The role's prompt. |
| `.claude-plugin/plugin.json` | Makes the repo loadable with `--plugin-dir`. |
| `rasa.json` | The Element manifest: `kind: role`, `nature: brain`, the role id and version under `rasa`, and the `rasa.corpora` slot. |
| `bin/check-role` | The release gate. |

## Making a role

1. `galt element new role <id>` (or copy this repo to `RasaOS/role-<id>`).
2. Replace `core` with the id everywhere: `rasa.json` (`name` `rasa.role.<id>`, `aliases`, `source`, `capabilities` `role.<id>`, `rasa.role_id`), `role.json` `id`, `plugin.json` `name` `rasa-role-<id>`. Drop `rasa.template`.
3. Write `prompt.md` and `role.json`.
4. Declare the corpora it works on in `rasa.corpora` (`{ "name", "purpose" }`); data never goes in the prompt.
5. `RASA_SCHEMA_DIR=<schema checkout> bin/check-role` must be GREEN. Tag `v<VERSION>`.
