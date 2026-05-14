<h1 align="center">Synapse Run</h1>

<p align="center">
  <strong>Wasm-native sandboxes for AI agents.</strong><br>
  Sub-millisecond execution. Cryptographic receipts. Sovereign and self-hostable.
</p>

<p align="center">
  <a href="https://synapserun.dev">synapserun.dev</a> ·
  <a href="https://github.com/Synapse-Run/cell">github.com/Synapse-Run/cell</a> ·
  <a href="mailto:hello@synapserun.dev">hello@synapserun.dev</a>
</p>

---

## What is Synapse Run?

The world's AI agents make billions of `subprocess.run()` and cloud-sandbox calls every day. Each one is slow, expensive, and unauditable.

We're building the verified replacement: a **Wasm-native execution layer** where every code run is sandboxed, sub-millisecond, and produces a cryptographic receipt you can audit. No kernel boot. No container. No cold start. No `CLOUD Act`.

## Projects

| Project | Status | What it is |
|---------|--------|------------|
| **[cell](https://github.com/Synapse-Run/cell)** | Public · v0.5+ | The Wasm sandbox + E2B-compatible SDK. 138-152× faster than E2B at p50. The flagship runtime. |
| **boreal** | Coming soon | A computational engineering model for cold-weather aircraft design — built on Cell + receipt-chained execution. Currently AGPL-3.0/Apache-2.0 dual but not yet extracted from our research monorepo. |
| **research** | Private | Our research arm (ternary distillation, Z3-verified `.syn` execution, the Verifying Mind). Stays private — for now. |

## How we license

| Layer | License |
|-------|---------|
| Core runtime, .syn compiler, SDKs | [Apache 2.0](https://github.com/Synapse-Run/cell/blob/main/LICENSE) |
| Pro features (heavy FFIs, persistent sessions) | [AGPL v3](https://github.com/Synapse-Run/cell/blob/main/LICENSE-AGPL.md) |
| Hub features (fleet, federation, audit-grade receipts) | [AGPL v3](https://github.com/Synapse-Run/cell/blob/main/LICENSE-AGPL.md) |
| Closed-source commercial deployments | [Commercial dual-license](https://github.com/Synapse-Run/cell/blob/main/COMMERCIAL_LICENSE.md) |

Everything is self-hostable for free under AGPL. We sell convenience (managed hosting), compliance (Hub + audit receipts), trust (commercial cert + signed registry), and the right to keep your modifications proprietary. We don't sell access. See the [Manifesto](https://github.com/Synapse-Run/cell/blob/main/MANIFESTO.md) for the values that drive these choices.

## Brand

"Synapse Cell," "EdgeCell," and "Synapse Hub" are trademarks of Freshfield AI Inc. (Canada). See the [Trademark Policy](https://github.com/Synapse-Run/cell/blob/main/TRADEMARK.md) for what you can and can't do with these names.

## Security

Vulnerabilities go through [private vulnerability reporting](https://github.com/Synapse-Run/cell/security/advisories/new), not public issues. See our org-wide [SECURITY.md](https://github.com/Synapse-Run/.github/blob/main/.github/SECURITY.md). Acknowledged in 48 hours; high-severity fixes within 14 days; full public disclosure on every CVE.

## Who runs this

Built by [Freshfield AI Inc.](https://synapserun.dev) — a bootstrapped Canadian company. No VC. No SAFEs. We pay our bills with the commercial dual-license, not with rent extraction.

<p align="center">
  <em>Wasm-native. Sovereign. Self-hosted.</em>
</p>
