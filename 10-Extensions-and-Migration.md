# Extensions and migration

## Plugins

Plugins live under `plugins/`, use `plugin.<name>` identities, implement the typed plugin collector contract, and may define custom specialties. They remain opt-in through `--plugins` or exact selection. Invalid unselected plugins are quarantined; invalid selected plugins block planning.

Plugins use the same lifecycle, capability, isolation, cancellation, artifact, failure, and packaging boundaries as core collectors. A plugin cannot weaken core validation or run merely because it was discovered.

## MODs

MOD payloads live under `MODS/` and require a matching `.mod.json` sidecar. Supported adapters are Python, PowerShell, batch, and executable. Sidecars declare identity, execution type, capability/privilege policy, output media types, time/resource limits, and scheduling behavior.

Enable all valid MODs with `--mods`, use mode `extensions` for the standard profile plus extensions, or mode `non-python` for PowerShell/batch/executable MODs only. Python MODs execute from copied source inside a private workspace. Native MODs must explicitly declare their write risk; output still enters the run only through artifact registration.

Read the full [MODS contract](https://github.com/DefinetlyNotAI/Logicytics/blob/main/MODS.md) before creating an extension.

## Supported migration

Logicytics 4.0 does not retain the historical shared-script engine. Supported compatibility inputs are bounded translations:

- schema-3 JSON configuration and `CODE/config.ini` migrate in memory to schema 4;
- legacy flags map to one canonical mode/profile/scheduling policy and cannot conflict;
- sidecar-declared legacy scripts run only through the MOD pipeline;
- generated historical `CODE` evidence may enter through the bounded `core.integration.legacy_code_outputs` collector;
- old `ACCESS` data remains untouched and is never silently moved into a v4 run.

There is no supported path for importing legacy source, executables, models, caches, broad shared output, untyped results, or implicit plugin execution. Canonical v4 results live under `output/data/run-<id>/`.

Follow the repository [MIGRATION.md](https://github.com/DefinetlyNotAI/Logicytics/blob/main/MIGRATION.md) before reusing any old configuration, command, extension, or evidence workflow.
