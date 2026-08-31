# Usage

Run commands from the repository root with Python 3.11 or later on Windows.

## Inspect before collecting

```powershell
python -m logicytics --help
python -m logicytics preflight
python -m logicytics --modes
python -m logicytics plan --profile standard
```

`preflight` is read-only. It reports environment information, valid collectors, invalid core collectors, quarantined extensions, and optional Sysinternals state. `plan` resolves the exact order, dependencies, capabilities, sensitivity, estimated cost, and plan fingerprint without starting a run.

## Run a profile

```powershell
python -m logicytics run --profile minimal --acknowledge-authorization
python -m logicytics run --profile standard --acknowledge-authorization
python -m logicytics run --profile deep --acknowledge-authorization
python -m logicytics run --profile offline --acknowledge-authorization
```

- `minimal` selects essential local inventory.
- `standard` is the bounded default collection surface.
- `deep` selects exhaustive and potentially slower collectors.
- `offline` rejects collectors requiring network access.

Use `--mode standard`, `balanced`, `quick`, `thorough`, `offline`, `extensions`, `non-python`, or `performance` for a complete execution policy. Historical flags such as `--default`, `--threaded`, `--minimal`, `--depth`, `--modded`, `--nopy`, and `--performance-check` are validated aliases and cannot conflict with canonical options.

## Select and schedule work

```powershell
python -m logicytics plan --profile standard --include core.system.system_info
python -m logicytics run --profile standard --exclude core.browser.browser_data_backup --parallel --workers 4 --acknowledge-authorization
python -m logicytics collector core.system.system_info --acknowledge-authorization
```

`--include` and `--exclude` accept exact collector IDs and may be repeated. `--sequential` is useful for deterministic debugging; `--parallel` uses bounded scheduling and still serializes conflicting resource classes. The `collector` action runs one selected ID plus declared dependencies, not unrelated profile members.

## Capability approval

Planning fails closed when a selected collector requires an unapproved capability. Add only the values printed by the plan, for example:

```powershell
python -m logicytics run --profile deep `
  --allow-capability subprocess `
  --allow-capability registry_read `
  --acknowledge-authorization
```

Available approval values are `filesystem_read`, `filesystem_write`, `registry_read`, `subprocess`, `network`, `packet_capture`, `browser_data`, `sensitive_files`, `private_keys`, and `elevated_privileges`. Approval does not create elevation; start an authorized administrator terminal when the plan requires it.

## Extensions, reruns, and packaging

`--plugins` opts into valid plugin collectors. `--mods` opts into sidecar-declared scripts. Neither runs by default. `--no-package` finalizes a manifest and run tree without ZIP creation. To rerun specific collectors from a finalized run:

```powershell
python -m logicytics run --rerun-from output/data/run-<id>/metadata/manifest.json `
  --include core.system.system_info --acknowledge-authorization
```

The rerun receives a new run ID and records its parent. `--reboot` and `--shutdown` are mutually exclusive and run only after successful verified packaging.

## Interaction and maintenance

```powershell
python -m logicytics --match "collect quickly"
python -m logicytics --usage
python -m logicytics debug
python -m logicytics update
python -m logicytics dev
```

Natural-language matching is local. History persists only when enabled in configuration. `update` is read-only unless `--apply` is explicit. `dev --write-manifest --next-version X.Y.Z` changes the reviewed integrity manifest. See [[Debugging and diagnostics|4-Debugging-&-Diagnostics]].

## Cancellation and exit codes

Ctrl+C sets the run-owned cancellation marker. Cooperative collectors stop at safe boundaries; the supervisor terminates unresponsive worker trees and finalizes recoverable evidence.

- `0`: requested successful collection or read-only action.
- `1`: unsuccessful collection or maintenance result.
- `2`: invalid arguments, configuration, preflight, authorization, or another contract error.
