# Architecture and coding standards

## Non-negotiable invariants

- Preflight is mandatory and read-only.
- Core collectors run automatically only through explicit profile/mode membership; plugins and MODs are opt-in.
- Authorization acknowledgement and requested capability approvals occur before worker launch.
- Each collector runs in an isolated process/workspace and cannot mutate its peers, repository, or process environment.
- One collector failure does not stop independent work and cannot be hidden by packaging success.
- Only registered, verified artifacts enter packages.
- Cancellation and cleanup affect only the current run's owned state.
- Diagnostics are redacted; intentional evidence is preserved byte-for-byte.

## Layer ownership

Keep contracts/data types free of host behavior. Configuration validates persistent policy. Discovery and validation prove collector structure. Modes/profiles select membership. Planning resolves dependencies, authorization, privilege, and deterministic order. Runtime owns worker isolation and scheduling. Platform adapters own host calls. Artifact code owns publication. Manifest and packaging own durable evidence catalogs and verified exports. CLI/API translate user intent into these services.

Crossing these boundaries directly makes tests less trustworthy and usually weakens policy. Add an injectable seam instead of importing `subprocess`, `socket`, `winreg`, `ctypes`, or unrestricted traversal into application/collector code.

## Configuration and compatibility

Reject unknown core settings, duplicate JSON keys, non-finite numbers, invalid IDs, unsafe paths, and values outside documented limits. Plugin/MOD namespaces may accept extension-defined settings without weakening core schemas. Persistent configuration, profile membership, and one-run invocation choices remain separate.

Compatibility is a bounded translation into v4 contracts. Do not revive historical `CODE/Logicytics.py`, shared `ACCESS` output, unrestricted script enumeration, or parallel legacy execution paths. See [[Extensions and migration|10-Extensions-and-Migration]].

## Concurrency and resources

Parallelism is planned, not assumed. Respect dependency barriers, interactive exclusivity, `parallel_safe`, and conflicting disk/network/registry resource classes. Every worker has bounded time, memory, output, artifacts, heartbeats, and child-process handling. Retrying is allowed only when metadata permits it and no evidence has been registered.

## Errors and observability

Return typed results for expected terminal outcomes. Preserve the original failure if cleanup also fails. Structured failure data should identify operation, platform error, remediation, retry safety, exit/termination state, and useful progress without leaking secrets. Do not convert malformed or unexpected data into a false success.

## Code and review quality

Use Python 3.11 typing, immutable contract objects, deterministic ordering, explicit encodings, `pathlib`, bounded reads/writes, context managers, and small cohesive functions. Avoid wildcard imports, global mutable state, shell strings, hidden network access, broad exception suppression, and platform behavior during import.

Tests must prove the contract at the same scope as the claim. Keep unit seams for parsing/policy, isolated worker tests for lifecycle/security, golden tests for bytes, flow tests for CLI behavior, and live Windows tests for platform boundaries. Complete the full repository gates before release claims.
