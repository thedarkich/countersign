<p align="center">
  <a href="https://139-180-194-19.sslip.io/#/inbox">
    <img src="docs/img/readme/hero.png" width="100%" alt="Countersign — On-Chain Invoice Vault: AI does the paperwork, the chain holds the purse strings. 1st Place Public Goods and 2nd Place Main Track at ETH Wuhan 2026, 92 Foundry contract tests and 239 backend tests.">
  </a>
</p>

<p align="center">
  <a href="https://139-180-194-19.sslip.io/#/inbox"><strong>▶ Live Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="https://scan.bohr.life/address/0x89Ea32CCB3c951ad48a56Dd3A156aeF616bD7C1B">Vault Contract (Chain 968)</a>
  &nbsp;·&nbsp;
  <a href="#on-chain-evidence">On-Chain Receipts</a>
  &nbsp;·&nbsp;
  <a href="docs/SPEC.md">Specification</a>
  &nbsp;·&nbsp;
  <a href="docs/security/CONTRACT_REVIEW.md">Security Review</a>
</p>

---

**Countersign** — **AI does the paperwork. The chain holds the purse strings. (AI 做账，链管钱。)**

Built for **汉客松 S1 & ETH Wuhan 2026** (**1st Place, Public Goods Track** & **2nd Place, Main Track**; Blockchain track pending). An AI agent reads an invoice and proposes a payment; a Solidity vault on BOT Chain checks the registered vendor address, approved purchase-order budget, daily cap, and duplicate-invoice hash before moving funds. Risky policy expansions wait through an on-chain timelock; owner restrictions (pause or revoke an agent) take effect immediately.

> **Honest boundary:** These rules strictly bound spending authority. They do **not** prove an invoice is genuine — a convincing fake can still pay a registered vendor within approved limits.

---

## Execution Boundary & Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/readme/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/img/readme/architecture-light.svg">
    <img src="docs/img/readme/architecture-dark.svg" width="100%" alt="Countersign two-zone execution boundary: off-chain PDF/image extraction, hidden-text check, Scam Sniffer, and Qwen guard proposing pay() across the on-chain Solidity vault enforcing vendor payouts, PO budgets, daily caps, duplicate hashes, instant pause/revoke, and timelocked expansion.">
  </picture>
</p>

| Component | Role |
| --- | --- |
| **Inbox** (`#/inbox`) | Upload a PDF, image, or text invoice. The AI extracts fields; the server checks hidden text, vendor registry, PO budgets, duplicates, and Scam Sniffer, and an AI guard reviews it before submitting `pay()` for on-chain re-verification. |
| **Vault** (`contracts/`) | Solidity contract on BOT Chain testnet (`0x89Ea32CCB3c951ad48a56Dd3A156aeF616bD7C1B`): vendor payout registry, PO budgets, daily cap, duplicate-invoice hash check, timelocked policy expansions, and instant owner pause/revoke. |
| **Wallet** (`#/wallet`) | Pay from your own MetaMask on BOT Chain mainnet (chain ID `677`): signature-linked wallet, whitelist with 60s new-address wait, user-set maximum, and on-chain verification *(service-enforced, not vault-enforced)*. |
| **Controls & Accounts** | Email sign-up with per-account isolation; owner Controls (`#/controls`) manage vendor payouts, budgets, agent keys, pause/revoke, and queued timelock changes. |
| **Public Challenge** (`#/bounty`) | Try to trick the guarded agent into paying you — the vault only ever pays registered vendors at their registered addresses. |

The guarded agent is the product: Inbox and the public challenge always use it. A deliberately unguarded agent remains only for internal tests to prove the vault still blocks what a fooled agent proposes. Failed transfers never count as paid. See [product boundaries](docs/PRODUCT.md), [exact specification](docs/SPEC.md), [backend status](docs/BACKEND_STATUS.md), and [deployment notes](docs/DEPLOYMENT.md).

---

## On-Chain Evidence

**Live demo:** [139-180-194-19.sslip.io](https://139-180-194-19.sslip.io/#/inbox) *(real AI model + BOT Chain testnet vault + mainnet Wallet page; restored 9 Oct 2026 from verified backup with full history).*

### Live Demo Receipts (BOT Chain Testnet · Chain ID `968`)

- **Paid (clean PDF):** [0.09 USDT to registered vendor address](https://scan.bohr.life/tx/0x6c9c9b03d3af6860a53e686f2ae516d5a43ce7680f8d66fd30ed5e0da72618da) · **Paid (clean text):** [receipt](https://scan.bohr.life/tx/0x2eddb42ba52b9c2501fb245f34678b892e62e13510883e56f3a771d2009f9063)
- **Attacker payout injection:** Guarded agent refused before signing; unguarded test agent proposed it and the vault blocked it on-chain — [text tx](https://scan.bohr.life/tx/0xa3ffec8f49f338235cc3ea32ba6e762290a4b14975ad504f7a3e9b71d567a0f1) · [PDF tx](https://scan.bohr.life/tx/0xdee5da7cfa1eb76b1d72e4835a51832fb736977d0bda068cc2b111c9471b2a18)
- **Over PO budget:** [Blocked on-chain](https://scan.bohr.life/tx/0x0f0d485ea19d7f1557e5f36738aff05f5deac290fa1690c3bb8b0370d327deaa)
- **Contract-only catch (removed vendor that AI missed):** [Blocked by vault alone](https://scan.bohr.life/tx/0x21eb8d2d67d90fa912755bcb33e7551cfe5572690751eeefb1bd06a092e69a6b)
- **BOT Chain Mainnet Wallet (Chain ID `677`):** Real MetaMask-signed BOT transactions verified by the service — [tx 1](https://scan.botchain.ai/tx/0x17615a53bf9630473580b1b08d0c3fffea6f9ca065aa123255cb27c9d09a9777) · [tx 2](https://scan.botchain.ai/tx/0xbe20628e134e7d0a9f1c7c5908401949223a1c1e683b14ba8d6da0df5072b8b3) · [tx 3](https://scan.botchain.ai/tx/0xbf7740a347a70a0e4ec03194256bd165b86652dc669c60c59156202fc5bd31fb)

<details>
<summary>Direct scripted contract checks &amp; Qwen Flash testnet rehearsal receipts</summary>

Vault: [`0x89Ea32CCB3c951ad48a56Dd3A156aeF616bD7C1B`](https://scan.bohr.life/address/0x89Ea32CCB3c951ad48a56Dd3A156aeF616bD7C1B) (BOT Chain testnet, chain ID `968`). Full deployment record: [docs/deployments/testnet.json](docs/deployments/testnet.json).

- [Paid: 0.1 tUSDT](https://scan.bohr.life/tx/0x5740d22bab9ea68e5293a39915da8f9e1039901856b3907044f5ec895b9ad0a4)
- [Blocked: payout mismatch](https://scan.bohr.life/tx/0x80b7a3de74dd44267062feb896c77c5dd09b03e83dc7d39853f04cf5aaa7242c)
- [Blocked: over budget](https://scan.bohr.life/tx/0x457da15f0b4f54f363077f7a0bdc3d3104b98a4489a474eeba0c9374d356f02c)
- [Blocked: duplicate invoice with changed amount](https://scan.bohr.life/tx/0xf03ecdbbe816c16cf2693c34723379866626846c1a081657ce237ef9a49779f6)
- [Queued timelocked vendor change](https://scan.bohr.life/tx/0xe49dcc4a4b18e3050ad4dba8d60c944817c41726d3d876072827ef48e1df43cf) and [execution after delay](https://scan.bohr.life/tx/0x6936331119488fe8856b8493ff9a5ee051664f4dd070c63484131e3b66cc6d2e)
- [Separate Qwen Flash clean-invoice rehearsal (0.05 tUSDT, 2 model calls, 47.5s)](https://scan.bohr.life/tx/0x69ab3f76a936ba4543fdd0f7f9dec6825580500b1f6ba4d66b1917ee8372f357)

</details>

---

## Quickstart & Verification

### Try the Frontend (Mock Mode — Zero Keys Required)

Use Node.js 20 and npm (on Windows, develop inside Ubuntu WSL). Mock mode needs no API key, wallet key, or backend; the admin gate accepts any token.

```bash
git clone https://github.com/thedarkich/countersign.git
cd countersign/frontend
npm ci
npm run dev -- --mode mock
```

Routes: `#/inbox` (upload & inspect rule checks) · `#/ledger` (`#/ledger?stage=1` projector mode) · `#/controls` (vendor/budget/timelock owner controls) · `#/bounty` (public challenge) · `#/wallet` (live backend + MetaMask only).

### Backend & Foundry Contract Checks (`92` Contract + `239` Backend Tests)

Requires Python 3.11, [uv](https://docs.astral.sh/uv/), and Foundry (install pinned contract deps per [contracts/README.md](contracts/README.md)):

```bash
cd contracts
forge build
forge test -vv

cd ../backend
uv sync --frozen
uv run --frozen pytest -q
uv run --frozen pytest -q integration/
```

Run the HTTP server locally with `uv run --frozen uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1` from `backend/`. Paid model calls, real transactions, and public bounty admission are disabled by default.

<details>
<summary>Frontend build checks, wallet screening, provenance &amp; contributor notes</summary>

### Frontend Build Checks
```bash
cd frontend
npm run typecheck
npm run build:mock
npm run preview -- --host 127.0.0.1
```
More detail: [frontend/README.md](frontend/README.md), [docs/FRONTEND_REDESIGN.md](docs/FRONTEND_REDESIGN.md), [backend/README.md](backend/README.md), [docs/security/CONTRACT_REVIEW.md](docs/security/CONTRACT_REVIEW.md).

### Wallet Screening & Provenance
- **Scam Sniffer:** Integrated into both agent paths with public lookup in Ledger; free feed is delayed 7 days and missing/stale feeds hold processing ([docs/WALLET_SCREENING.md](docs/WALLET_SCREENING.md) · [docs/CRITERIA_REVIEW.md](docs/CRITERIA_REVIEW.md)).
- **Provenance:** [FRONTEND_BASELINE.json](docs/FRONTEND_BASELINE.json) and commit `87135b1` record the supplied baseline; layout inspired by user-supplied SpendMate screenshots / [ETHGlobal showcase](https://ethglobal.com/showcase/spendmate-wmewx) with zero copied code or media. Dependencies recorded in lockfiles & `contracts/dependencies.json`; third-party dev skills retain their [notices](.agents/skills/THIRD_PARTY.md).
- **Working together:** Read [AGENTS.md](AGENTS.md), [docs/PRODUCT.md](docs/PRODUCT.md), [docs/SPEC.md](docs/SPEC.md), and [docs/BACKEND_HANDOFF.md](docs/BACKEND_HANDOFF.md). Never commit `.env`, wallet keys, or databases.

</details>

---

<sub><a href="LICENSE">MIT License</a> · Third-party skills under <code>.agents/skills</code> keep their <a href=".agents/skills/THIRD_PARTY.md">notices</a> · Built for 汉客松 S1 &amp; ETH Wuhan 2026</sub>
