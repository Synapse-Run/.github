<h1 align="center">Synapse Run</h1>

<p align="center">
  <strong>Wasm-native sandboxes for AI agents.</strong><br>
  Sub-millisecond execution. Cryptographic receipts. Self-hostable.
</p>

<p align="center">
  <a href="https://synapserun.dev">synapserun.dev</a> ·
  <a href="https://github.com/Synapse-Run/cell">github.com/Synapse-Run/cell</a> ·
  <a href="mailto:hello@synapserun.dev">hello@synapserun.dev</a>
</p>

---

## What is Synapse Run?

AI agents need to execute code. Today that means cloud sandboxes that boot a Linux kernel per request — slow, expensive, and opaque.

Synapse Run is a Wasm-native replacement. Code runs inside a sandboxed WebAssembly arena on bare metal — no kernel, no container, no cold start — at sub-millisecond p50 latency. Every execution produces a SHA-256 receipt, so the execution chain can be audited.

## Projects

[cell](https://github.com/Synapse-Run/cell) — the flagship runtime: the Wasm sandbox, the E2B-compatible SDKs (Python + JS), and the deployment story. Public, AGPL-3.0 + Apache-2.0 dual licensed, with a commercial license available for closed-source deployments.

## How we license

| Layer | License |
|-------|---------|
| Core runtime, .syn compiler, SDKs | [Apache 2.0](https://github.com/Synapse-Run/cell/blob/main/LICENSE) |
| Pro features (heavy FFIs, persistent sessions) | [AGPL v3](https://github.com/Synapse-Run/cell/blob/main/LICENSE-AGPL.md) |
| Hub features (fleet, federation, audit-grade receipts) | [AGPL v3](https://github.com/Synapse-Run/cell/blob/main/LICENSE-AGPL.md) |
| Closed-source commercial deployments | [Commercial dual-license](https://github.com/Synapse-Run/cell/blob/main/COMMERCIAL_LICENSE.md) |

Everything is self-hostable for free under AGPL. The commercial license is the path for organizations that want to ship Cell inside closed-source products. We don't gate access — we charge for convenience (managed hosting), compliance (audit-grade receipts), and the right to keep modifications proprietary. See the [Manifesto](https://github.com/Synapse-Run/cell/blob/main/MANIFESTO.md) for the values that drive these choices.

## Brand

"Synapse Cell," "EdgeCell," and "Synapse Hub" are unregistered trademarks of the Synapse Run project. See the [Trademark Policy](https://github.com/Synapse-Run/cell/blob/main/TRADEMARK.md) for what you can and can't do with these names.

## Security

Vulnerabilities go through [private vulnerability reporting](https://github.com/Synapse-Run/cell/security/advisories/new), not public issues. See our org-wide [SECURITY.md](https://github.com/Synapse-Run/.github/blob/main/.github/SECURITY.md). Acknowledged in 48 hours; high-severity fixes within 14 days; coordinated public disclosure on patch.

## Who runs this

Synapse Run is maintained by independent contributors in Canada. The corporate vehicle is in formation.

<p align="center">
  <em>Wasm-native. Sovereign. Self-hosted.</em>
</p>
