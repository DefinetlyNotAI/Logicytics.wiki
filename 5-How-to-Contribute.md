# How to contribute

Read the repository [CONTRIBUTING.md](https://github.com/DefinetlyNotAI/Logicytics/blob/main/CONTRIBUTING.md), [DCO](https://github.com/DefinetlyNotAI/Logicytics/blob/main/DCO.md), security policy, and the contract document related to your change before editing.

## Development setup

```powershell
git clone https://github.com/DefinetlyNotAI/Logicytics.git
cd Logicytics
python -m logicytics preflight
python -m unittest discover -v
```

The core has no third-party runtime dependency. Work in a focused branch, preserve unrelated changes, and use conventional commits. Each commit should contain one coherent feature, fix, refactor, test, or documentation theme with a clear body explaining behavior and verification.

## Choose the correct layer

- Collector behavior belongs in one module under `core/<specialty>/` or `plugins/`.
- Identity, capability, sensitivity, scheduling, cost, and output declarations belong in collector metadata.
- Configuration parsing belongs in `logicytics/configuration.py` and must update the complete configuration contract.
- Host operations belong behind injectable platform adapters.
- Planning and authorization decisions belong in the planner, not collectors.
- Workspaces, worker lifecycle, cancellation, and resource enforcement belong in runtime.
- Evidence registration belongs in the artifact writer; packaging consumes only the finalized manifest catalog.

Do not introduce a second engine, shared collector output directory, untyped result, direct host-process shortcut, hidden capability, or fallback that bypasses preflight.

## Collector changes

A core file owns exactly one collector class and primary job. Split separate privileges, sensitivities, capabilities, timeouts, outputs, or failure policies into separate IDs. Preserve prepare/collect/finalize/cleanup signatures, cooperative cancellation, deterministic results, and stable output contracts.

Every collector must pass static preflight and an isolated runtime probe without validation-time side effects. Add focused tests for success, expected absence/access denial, malformed host data, cancellation, and artifact bytes. Update the mode matrix and output documentation when membership or outputs change.

## Plugins and MODs

Extensions remain opt-in. Plugins implement the typed class contract. MODs require strict `.mod.json` sidecars and run through explicit Python, PowerShell, batch, or executable adapters. Declare every capability and media type. Never assume an invalid unselected extension can weaken core validation.

## Verification and pull requests

Run focused tests while editing, then all applicable release gates from [[Debugging and diagnostics|4-Debugging-&-Diagnostics]]. A broad change is not verified by a narrow unit test. Live Windows behavior requires the Windows integration suite; output-format changes require exact/golden evidence; configuration changes require parser-backed documentation tests.

Pull requests should state the problem, focused result, contract impact, exact commands/results, and any intentionally unverified host probe. Never attach credentials, private evidence, generated run data, or unredacted logs.
