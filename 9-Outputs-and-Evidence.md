# Outputs and evidence

The default output root is `output/data`. Every request owns one immutable run directory:

```text
output/data/run-<id>/
  artifacts/<collector-id>/
  collectors/<collector-id>/
  metadata/manifest.json
  reports/summary.txt
  reports/performance.json
  logs/
  packages/<action>-<utc>-<run-id>.zip
  hashes/<package-name>.sha256
```

`output/logs/` holds application diagnostics. `output/data/zip/` and `output/data/hashes/` are compatibility landing directories and are not populated with duplicate packages; canonical ZIPs and hashes are run-owned.

## Manifest and catalog

The manifest records run identity/action/parent, configuration snapshot, plan fingerprint, authorization policy, environment, lifecycle status, collector records, artifact catalog, reports, errors, and package/hash verification. Secret-like diagnostic fields and inline credentials are redacted.

Each artifact record contains collector ownership, safe relative path, name, media type, evidence kind, size, SHA-256, provenance, creation time, and terminal collector status. The writer rejects escapes, symlinks outside owned storage, undeclared formats/names, changed source bytes, and quota violations.

## Package layout

The ZIP is manifest-led and separates `evidence/`, `metadata/`, `reports/`, `logs/`, and `hashes/`. It contains registered evidence and generated diagnostics only—never repository source, executables, caches, models, configuration files, or unregistered workspace material. A separate MOD package is produced when enabled MOD evidence exists.

The adjacent SHA-256 sidecar hashes the final ZIP bytes. Package publication is atomic and verified before a post-run reboot/shutdown can be scheduled.

## Retention and handling

Published evidence, manifests, packages, and hashes remain with the run until the user explicitly removes that run. Worker scratch data is removed after durable publication. `--no-package` retains the run manifest/tree but intentionally creates no ZIP or ZIP hash.

Treat all output as potentially sensitive. Do not attach raw evidence or unredacted diagnostics to an issue. Validate the sidecar before trusting a copied package. See the complete per-collector path and media-type matrix in [OUTPUTS.md](https://github.com/DefinetlyNotAI/Logicytics/blob/main/OUTPUTS.md).
