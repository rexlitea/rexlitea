### `rexlitea`

Independent security researcher focused on **EVM smart contracts**, **cryptographic & wallet clients**, and **application/SDK security**.

---

#### Focus Areas

- **Smart Contracts & DeFi (EVM / Solidity):** governance & voting-escrow accounting, UUPS/proxy upgrade safety, access control, vault/lending rounding & invariant testing.
- **Cryptography & Client Security:** elliptic curve validation edge cases, desktop/mobile wallet hardening, transport & embedded web-view isolation.
- **Application & SDK Security:** authentication flows (WebAuthn/FIDO2, OAuth, JWT), API authorization & DoS boundaries, static source auditing across `Solidity`, `TypeScript`, `Go`, `Python`, and `C#`.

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
