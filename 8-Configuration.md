# Configuration

Logicytics loads `logicytics.json` from the project root by default. `--config PATH` selects an explicit schema-v4 JSON file or supported legacy INI file; relative explicit paths resolve from the project root. Modern JSON is limited to 2 MiB and rejects duplicate keys and non-finite values.

## Safe complete example

```json
{
  "schema_version": 4,
  "runtime": {
    "output_root": "output/data",
    "default_max_workers": 4,
    "maximum_workers": 16,
    "package_completed_runs": true,
    "maximum_run_output_bytes": 4294967296
  },
  "interaction": {
    "history_enabled": false,
    "similarity_threshold": 0.55,
    "model_name": "stdlib-sequence-matcher",
    "model_debug": false
  },
  "maintenance": {
    "remote_manifest_url": null,
    "remote_manifest_sha256": null,
    "local_manifest_path": "project.manifest.json",
    "minimum_python": "3.11",
    "recommended_python": "3.11"
  },
  "logging": {
    "level": "INFO",
    "console_enabled": true,
    "color_enabled": true,
    "file_enabled": true,
    "maximum_bytes": 4194304,
    "delete_previous": false,
    "retention_days": 30
  },
  "collectors": {
    "core.network.bandwidth_sample": {
      "sample_count": 4,
      "interval_seconds": 1.0
    }
  }
}
```

## Collector-specific settings

Shipped core collectors accept only documented schemas:

- `core.network.bandwidth_sample`: `sample_count` 1–10; `interval_seconds` 0.1–60.
- `core.packet.packet_capture`: `packet_count` 1–10,000; `timeout_seconds` 1–60; `retry_window_seconds` 0–60; non-empty `interface`.
- `core.filesystem.system_drive_tree` and `system_drive_listing`: `max_entries` 1–50,000 and `max_depth` 1–32.
- `core.filesystem.sensitive_file_inventory`: absolute `root`, `max_directories` 1–50,000, and `max_matches` 1–5,000.
- `core.process.memory_map`: `max_regions` 1–100,000; `output_limit_bytes` 1 KiB–64 MiB; bounded `disk_safety_margin_bytes`; safe relative `dump_directory`.

Unknown settings for shipped core IDs fail before planning. Valid `plugin.<name>` and `mod.<name>` objects remain open for extension-owned validation.

## What is not persistent configuration

Profiles, modes, includes/excludes, plugin/MOD opt-in, workers for one run, capability approval, authorization acknowledgement, sequential/parallel selection, rerun source, packaging suppression, interactive pause, and reboot/shutdown are invocation policy. Keep them on the command line or in the API request.

Schema-3 JSON and historical `CODE/config.ini` are read-only migration inputs. They are translated in memory and their provenance is recorded. The full field-by-field source of truth is [CONFIGURATION.md](https://github.com/DefinetlyNotAI/Logicytics/blob/main/CONFIGURATION.md).
