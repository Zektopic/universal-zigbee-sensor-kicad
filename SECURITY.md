# Security Policy

## Supported Versions

Only the latest release / `HEAD` of the default branch is supported with security updates. Older snapshots may not receive fixes — please upgrade before reporting.

## Reporting a Vulnerability

Please **do not** open a public issue for security vulnerabilities.

Report privately via GitHub: **Security → Report a vulnerability** (Private Vulnerability Reporting) on this repository. Include:

- Affected version / commit
- Steps to reproduce or proof-of-concept
- Impact assessment (confidentiality / integrity / availability)

You can expect an initial acknowledgement within 7 days. Confirmed issues will be patched on a priority basis and credited in the release notes (unless you prefer anonymity).

## Scope Notes

- This repository contains KiCad hardware design files (schematics, PCB layout, footprints, symbols, and 3D models) rather than firmware or software packages.
- Please report electrical safety hazards, critical pinout/footprint errors that could cause short circuits or hardware damage, or supply-chain/integrity concerns with bundled libraries.
- Never commit secrets (`.env`, API keys, certificates) or local machine paths. If a secret was committed, rotate it immediately — removing it from history alone is not sufficient.
