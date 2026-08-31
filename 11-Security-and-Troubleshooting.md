# Security and troubleshooting

## Authorized use only

Use Logicytics only on systems and data you are authorized to inspect. Authorization acknowledgement is required for collection. Capability approval is explicit and collector-specific; it does not bypass operating-system permissions or create administrator elevation.

Sensitive collectors are excluded from ordinary defaults unless deliberately selected. Plugins and MODs never run implicitly. Offline policy rejects network collectors even when network capability is approved.

## Report vulnerabilities privately

Do not open a public issue containing an exploit, credential, token, cookie, private key, collected artifact, host identifier, or unredacted log. Follow the repository [security policy](https://github.com/DefinetlyNotAI/Logicytics/blob/main/SECURITY.md) and email `Nirt_12023@outlook.com` with the affected version/commit, Windows/Python versions, boundary affected, reproducible steps, impact, authorization/elevation state, and a minimal redacted proof of concept.

Security issues include authorization/capability bypass, workspace escape, undeclared evidence publication, diagnostic secret leakage, unapproved host/network/process access, package/hash verification failure, or cross-collector/run interference.

## Troubleshooting quick reference

- **Configuration rejected:** inspect the exact field in [[Configuration|8-Configuration]]. Unknown core fields, unsafe paths, duplicate keys, booleans used as numbers, and out-of-range values fail closed.
- **Collector skipped:** check manifest remediation. Optional feature absence or access denial may be expected.
- **Elevation required:** reopen an authorized terminal as administrator and approve `elevated_privileges`; approval alone is insufficient.
- **WMIC unavailable:** install the optional Windows feature if that exact legacy view is required; CIM/WMI collectors continue independently.
- **Sysinternals missing:** provide the expected local archive or accept the explicit diagnostic skip. Logicytics does not silently download or execute it during collection.
- **Plugin quarantined:** run preflight and correct its metadata, lifecycle annotations, imports, or validation behavior.
- **Capability rejected:** run `plan`, then approve only the exact printed capability values.
- **Run interrupted:** open the run manifest and summary. Recoverable registered evidence is retained; incomplete unpublished scratch data is removed.
- **Package hash mismatch:** do not open or distribute the ZIP. Preserve it for investigation and create a new run.
- **Output too large:** choose a bounded profile and lower documented collector/run limits; never disable artifact validation.

For reproducible bug reports, include sanitized commands, settings, version/commit, Windows/Python versions, relevant preflight and manifest failure fields, and whether optional integrations were available. Never upload the evidence directory.
