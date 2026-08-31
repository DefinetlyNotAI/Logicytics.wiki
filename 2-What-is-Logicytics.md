# What is Logicytics?

Logicytics 4.0 collects authorized Windows system data, records exactly what happened, and exports registered evidence in a verifiable package. It is intended for diagnostics, incident response, inventory, troubleshooting, and forensic workflows where predictable provenance matters.

## The v4 run model

Before collection, Logicytics loads a bounded configuration, performs strict static and isolated runtime preflight, resolves profile membership and dependencies, checks capability approvals, and produces a deterministic plan fingerprint. No collector starts until authorization and privilege requirements are satisfied.

Each selected collector then receives:

- a dedicated process and private workspace;
- a run-owned cancellation marker and structured event channel;
- only its validated configuration settings;
- an artifact writer that enforces paths, media types, file counts, and byte limits; and
- explicit lifecycle stages: prepare, collect, finalize, and cleanup.

Terminal results are `succeeded`, `partial`, `skipped`, `cancelled`, or `failed`. Optional Windows feature absence and permission denial remain visible; one collector failure does not abort unrelated work.

## Collector surface

The 66 core collectors cover system and hardware inventory, processes and memory, filesystems, networking and packets, Wi-Fi, Bluetooth, USB, browser data, registry, event logs, storage, BitLocker, media, SSH material, diagnostics, and bounded legacy-evidence import. Integrations include PowerShell, CIM/WMI, optional WMIC, registry, Windows event logs, BitLocker, Win32 privilege APIs, networking, and optional Sysinternals.

The exact current collector and mode matrix is machine-readable:

```powershell
python -m logicytics --modes
```

## Evidence integrity

Collectors cannot publish arbitrary files. Evidence must be registered from the collector workspace and match declared output names and MIME types. The engine records SHA-256, size, provenance, timestamps, evidence kind, and ownership in the run manifest.

When packaging is enabled, each run creates a verified ZIP and adjacent SHA-256 sidecar. Packages contain registered evidence and generated metadata only. Public readers revalidate schema, ownership, paths, sizes, and hashes before returning bytes.

## Safety boundaries

Logicytics is local-first and core runtime code uses only the Python standard library. Sensitive access, filesystem reads, registry reads, subprocesses, network access, packet capture, browser data, private keys, and elevation are explicit per-collector capabilities. Selected capabilities must be approved; administrative collectors also require a live elevated process.

The supervisor bounds workers, deadlines, memory, output bytes, artifact counts, heartbeats, and process trees. Ctrl+C requests cooperative cancellation and preserves a recoverable partial report when possible.

See the [complete release record](https://github.com/DefinetlyNotAI/Logicytics/blob/main/V4_RELEASE.md) and [feature status](https://github.com/DefinetlyNotAI/Logicytics/blob/main/FEATURE_STATUS.md).
