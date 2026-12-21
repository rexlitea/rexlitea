### `rexlitea`

Independent security researcher focused on **EVM smart contracts**, **cryptographic & wallet clients**, and **application / SDK security**.

---

#### Focus Areas

- **Smart Contracts & DeFi (EVM / Solidity):** governance & voting-escrow accounting, UUPS/proxy upgrade safety, access control, vault/lending rounding & invariant testing.
- **Cryptography & Client Security:** elliptic curve validation edge cases, desktop/mobile wallet hardening, local storage hygiene, and embedded WebView/proxy isolation.
- **Application & SDK Security:** authentication flows (WebAuthn/FIDO2, OAuth, JWT), CLI/agent tool-server trust boundaries, API authorization & DoS boundaries, static source auditing across `Rust`, `Solidity`, `TypeScript`, `Go`, `Python`, and `C#`.

---

#### Bug Bounty Track Record *(Anonymized — Embargo Compliant)*

| Status | Target Category *(Redacted)* | Vulnerability Class | Outcome |
| :--- | :--- | :--- | :--- |
| **Accepted & Rewarded** | Self-Hosted Hardware Wallet Companion App | Mobile local export storage hygiene & cleanup gap | Low — Paid *(details embargoed pending patch)* |
| **Confirmed (Duplicate)** | Self-Hosted Hardware Wallet Companion App | Embedded WebView proxy/routing isolation bypass | Confirmed valid — already known at submission |
| **Confirmed (Duplicate)** | Self-Hosted Multi-Chain Wallet Backend | Server-side WebAuthn challenge verification flaw | Confirmed valid — already known at submission |
| **Under Triage** | Exchange CLI/MCP, DAO Infra & Web APIs *(4 active)* | Tool-server boundaries, API authz & state integrity | Private disclosures under vendor review |

*Vendor names, affected versions, and technical details are intentionally omitted for all active or unpatched disclosures.*

---

#### Public Notes & Checklists

- [`web3-audit-invariants`](https://github.com/rexlitea/web3-audit-invariants) — Practical invariant checklists for EVM audits (UUPS upgrades, governance & ve-escrow, DeFi vaults/lending).
- [`appsec-research-notes`](https://github.com/rexlitea/appsec-research-notes) — Field notes on authentication lifecycles, client/wallet hardening, and API/SDK trust boundaries.

---

#### Methodology

1. **Policy-First Scope Review** — Verify live `SECURITY.md` boundaries, exclusions, and safe harbor terms before starting any review.
2. **Offline Source-First Analysis** — Audit production source code, dependencies, and test suites locally; never probe live production systems or mainnet state without authorization.
3. **Minimal, Reproducible Proofs** — Validate preconditions and realistic impact with local forks or offline unit tests; filter out low-signal noise before reporting.

---

#### Coordinated Disclosure

All vulnerabilities are reported privately via official channels (GitHub Private Vulnerability Reporting or designated `SECURITY.md` contacts). Unpatched or embargoed research is never published here.
