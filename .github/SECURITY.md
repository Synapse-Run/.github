# Org-Wide Security Policy

This policy applies to every repository under the `Synapse-Run` organization that does not provide its own `SECURITY.md`. Individual projects (e.g. [`synapse-run/cell`](https://github.com/Synapse-Run/cell/blob/main/SECURITY.md)) may publish more specific policies that override this one.

## Reporting a vulnerability

**Do not file public issues for security bugs.**

Use GitHub's [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) on the affected repository's **Security** tab → **Report a vulnerability**. This sends an encrypted advisory directly to maintainers.

If private vulnerability reporting is unavailable, email **security@synapserun.dev** with:

- Affected project + version
- Repro steps (or a minimal proof of concept)
- Your assessment of severity
- Whether you've disclosed elsewhere
- How you'd like to be credited

## What you can expect

- **Acknowledged within 48 hours** of report
- **Triage decision within 7 days** (confirmed / not-a-vulnerability / needs more info)
- **High-severity fix within 14 days** of confirmation (or coordinated extension with the reporter)
- **Medium-severity fix within 30 days**
- **Full public disclosure on patch release**, with credit to the reporter unless they prefer anonymity
- **Bounty for material findings** when the report enables a fix that would otherwise have shipped (paid in CAD or USD at the reporter's preference)

## What we will NOT do

- We will not silence researchers.
- We will not require an NDA as a condition of reporting.
- We will not retaliate against good-faith research.
- We will not delay disclosure indefinitely. Coordinated disclosure has a 90-day cap.

## Scope

In scope:
- All repositories under `github.com/Synapse-Run/*`
- Hosted services we operate (e.g. `cell.synapserun.dev`, future managed offerings)
- Published packages (PyPI `synapserun`, npm `@runsynapse/sdk`, GHCR `ghcr.io/synapse-run/*`)

Out of scope (file a bug report instead, not a security advisory):
- Documentation typos
- Reproducible build determinism issues
- Outdated dependencies without an exploitable path
- Findings against the demo `cell.synapserun.dev` instance that don't reproduce against a self-hosted build
