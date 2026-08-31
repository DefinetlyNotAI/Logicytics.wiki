# Collector development

This page summarizes the v4 collector contract. The repository implementation and tests are authoritative.

## Identity and placement

Place a core collector at `core/<specialty>/<name>.py` with ID `core.<specialty>.<name>`. Plugins use `plugin.<name>`. A module owns one collector class, has no import-time work, and uses an allowed specialty. Keep dependencies and mutable state inside the instance or run context.

## Metadata first

Collector metadata is an immutable security and scheduling declaration. It covers identity, version, description, specialty, profiles, dependencies, capabilities, privilege, network access, sensitive-data categories, output media types/names, evidence kind, resource classes, parallel safety, deadlines, memory/output/file limits, retry policy, and supported platforms.

Do not under-declare an operation. A collector that reads the registry, launches PowerShell, accesses browser data, captures packets, or reads private keys must declare the matching capability. A new security boundary normally deserves a separate collector ID.

## Lifecycle

Implement the typed lifecycle methods expected by the base collector:

1. `validate()` performs bounded, read-only checks and returns validation issues.
2. `prepare(context)` creates only collector-workspace state.
3. `collect(context)` gathers data and returns a typed `CollectorResult`.
4. `finalize(context)` completes evidence without changing the terminal meaning.
5. `cleanup(context)` removes only collector-owned temporary state.

Check `context.cancellation_requested()` before and during long loops, copies, queries, captures, and serialization. Do not cache cancellation state.

## Host access

Use `logicytics.platform_adapters` for processes, executable lookup, registry, networking, filesystem traversal/copying, privilege, and Windows APIs. Commands are explicit argument sequences with `shell=False`, bounded timeouts, bounded capture, and deterministic decoding. Map expected command absence/access denial to a typed skip or partial result; preserve unexpected failures.

## Artifact publication

Write candidate files beneath `context.workspace`, then publish through `context.artifacts.register_file(...)`. The writer enforces workspace confinement, declared names/media types, per-file limits, aggregate collector/run limits, cancellation, atomic ownership, and SHA-256 provenance. Never write directly into the run artifact store or ZIP.

Prefer deterministic UTF-8 text, canonical JSON, stable CSV column order, and streamed writes for large evidence. Output names and MIME types are public contracts listed in [OUTPUTS.md](https://github.com/DefinetlyNotAI/Logicytics/blob/main/OUTPUTS.md).

## Logging and secrets

Use the context/application event logger rather than `print()` for diagnostics. Structured fields are preferred. Never log evidence bytes, credentials, tokens, cookies, private keys, or full sensitive paths. The redactor is a defense-in-depth boundary, not permission to emit secrets.

## Testing checklist

- Static preflight accepts the module and metadata.
- Isolated runtime validation has no host side effects.
- Direct execution selects only the collector and dependencies.
- Success produces exactly the declared output bytes.
- Cancellation removes unpublished partial files.
- Access denial and optional absence are typed accurately.
- One failure does not stop an independent collector.
- Mocked host responses exercise every platform branch.
- Mode and output documents remain exact.
