# Debugging and diagnostics

## Start with preflight

```powershell
python -m logicytics preflight
```

A release-ready checkout reports every shipped core collector as valid. Invalid core collectors block planning. Invalid unselected plugins are quarantined; explicitly selected invalid extensions fail closed. Missing optional WMIC, BitLocker, or Sysinternals support does not invalidate unrelated collectors.

## Inspect a plan

Use `plan` with the same profile, selections, extensions, settings, and approvals intended for the run. It exposes missing capabilities and privilege requirements before any workspace is created:

```powershell
python -m logicytics plan --profile deep
```

## Read run diagnostics

Every run owns `metadata/manifest.json`, `reports/summary.txt`, `reports/performance.json`, and structured JSONL logs beneath `output/data/run-<id>/`. The manifest is the authoritative machine-readable status. For each collector inspect:

- terminal status and summary;
- lifecycle timestamps and duration;
- errors and structured failure details;
- remediation and retry safety;
- worker exit/termination reason and progress;
- registered artifact paths, sizes, hashes, kinds, and provenance.

Secrets are redacted from configuration snapshots, logs, summaries, errors, and packaged diagnostics. Intentional evidence bytes remain unchanged and must be handled as sensitive material.

## Debug action

```powershell
python -m logicytics debug --profile standard
```

The debug action writes dedicated diagnostics; it does not silently start ordinary collection. Application logs live under `output/logs/` according to the configured level, rotation, console, color, deletion, and retention policy.

## Common diagnoses

- `skipped`: expected absence, denied access, unsupported optional integration, or cancellation before useful evidence. Read the summary/remediation.
- `failed`: collector crash, invalid output, deadline/memory/output boundary, unsafe mutation, or command/parsing error. Independent peers continue.
- `partial`: useful registered evidence exists, but the collector or run did not fully complete.
- package/hash failure: do not trust the ZIP; rerun after checking storage and permissions.
- timeout: use a more appropriate profile or configuration bound; do not disable isolation.
- quarantined plugin/MOD: fix metadata, lifecycle annotations, declared capabilities, or runtime validation before enabling it.

## Maintainer verification

```powershell
python -m unittest discover -v
python -m compileall -q logicytics core tests
python -m logicytics preflight
python -m unittest tests.test_windows_integration -v
git diff --check
```

The full suite covers direct and orchestrated collectors, lifecycle/failure/cancellation, strict configuration, modes, extensions, artifact integrity, packaging, hashes, APIs, mocked host responses, and live bounded Windows integration.
