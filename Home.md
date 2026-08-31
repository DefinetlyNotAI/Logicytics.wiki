# Logicytics 4.0 wiki

Logicytics is a Windows-focused, run-oriented system-data collection and evidence-packaging framework. Version 4.0 replaces the historical shared-script design with a typed pipeline:

`request -> validated plan -> isolated collectors -> registered artifacts -> manifest -> verified package`

The release ships 66 independently runnable core collectors. Plugins and MODs are opt-in. Every collector declares its capabilities, sensitivity, privilege, scheduling, timeout, and output contracts before it can run. A failed collector cannot stop independent peers or make a run appear fully successful.

## Start here

1. Install Python 3.11 or later on Windows.
2. Clone the [main repository](https://github.com/DefinetlyNotAI/Logicytics).
3. Run `python -m logicytics preflight` from the repository root.
4. Inspect a plan with `python -m logicytics plan --profile standard`.
5. Run only on systems and data you are authorized to inspect:

```powershell
python -m logicytics run --profile standard --acknowledge-authorization
```

## Documentation map

- [[What is Logicytics|2-What-is-Logicytics]] — architecture, guarantees, and collector surface.
- [[Usage|3-Usage]] — commands, profiles, modes, approvals, cancellation, and exit status.
- [[Debugging and diagnostics|4-Debugging-&-Diagnostics]] — preflight, status, failures, and troubleshooting.
- [[How to contribute|5-How-to-Contribute]] — development workflow and verification gates.
- [[Collector development|6-Code-tips-and-tricks]] — strict collector and artifact contracts.
- [[Architecture and coding standards|7-Advanced-Coding-Standards]] — layer boundaries and security invariants.
- [[Configuration|8-Configuration]] — complete settings model and safe example.
- [[Outputs and evidence|9-Outputs-and-Evidence]] — run layout, manifests, packages, hashes, and retention.
- [[Extensions and migration|10-Extensions-and-Migration]] — plugins, MODs, and supported legacy translations.
- [[Security and troubleshooting|11-Security-and-Troubleshooting]] — authorization, reporting, and common failures.

The versioned repository documents remain authoritative: [README](https://github.com/DefinetlyNotAI/Logicytics/blob/main/README.md), [configuration contract](https://github.com/DefinetlyNotAI/Logicytics/blob/main/CONFIGURATION.md), [output contract](https://github.com/DefinetlyNotAI/Logicytics/blob/main/OUTPUTS.md), [migration guide](https://github.com/DefinetlyNotAI/Logicytics/blob/main/MIGRATION.md), and [v4 release record](https://github.com/DefinetlyNotAI/Logicytics/blob/main/V4_RELEASE.md).

Wiki synchronized with Logicytics `4.0.0` on 2026-08-31.
