# soroban-ui-kit

> A modular, accessible, and themeable React component library purpose-built for Soroban dApp development on the Stellar network.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)
![Drips Wave Program](https://img.shields.io/badge/Drips-Wave%20Program-8B5CF6)

---

## 🧩 What Is This?

`soroban-ui-kit` is a production-ready React component library that gives developers a headstart when building frontends for Soroban smart contracts. Instead of reinventing wallet connection logic, transaction status displays, or token input fields in every project, developers can install this kit and compose dApp UIs in minutes.

Every component is:
- **Headless-ready** — unstyled variants available for custom design systems
- **Wallet-agnostic** — works with Freighter, xBull, Albedo, and Lobstr via Stellar Wallets Kit
- **Typed** — fully typed with TypeScript generics

---

## 🏗️ Technical Architecture

### Component Layer
- **React 18 + TypeScript** — all components are functional with strict typing
- **Tailwind CSS** — utility-first styling with a custom Stellar-themed design token system
- **Radix UI primitives** — accessible, unstyled primitives underpin interactive components (modals, dropdowns)

### Wallet & Chain Layer
- **`@stellar/freighter-api`** — direct Freighter browser extension integration
- **`@creit.tech/stellar-wallets-kit`** — unified wallet adapter for multi-wallet support
- **`@stellar/stellar-sdk`** — transaction building, signing, and submission helpers exposed as React hooks

### Build & Distribution
- **Rollup** — tree-shakeable ESM + CJS output
- **Storybook 7** — interactive component documentation
- **Vitest + React Testing Library** — unit and integration tests

---

## 🌊 Drips Wave Program

This repository is an **active participant in the [Drips Wave Program](https://www.drips.network/)** — a protocol that funds open-source contributors by streaming payments for completing scoped GitHub issues.

### How to Contribute & Earn Rewards

**Step 1 — Register on Drips**
1. Visit [drips.network](https://www.drips.network/) and connect your Ethereum-compatible wallet (MetaMask, WalletConnect, etc.)
2. Navigate to **"Projects"** and search for `stellarforge-labs/soroban-ui-kit`
3. Click **"Support"** to follow the project and get notified of funded issues

**Step 2 — Browse Funded Issues**
Issues are tagged by complexity:

| Label | Complexity | Typical Reward |
|-------|-----------|----------------|
| `drips:trivial` | Docs, typo fixes, minor style changes | 💧 Low |
| `drips:medium` | New components, hook improvements, test coverage | 💧💧 Medium |
| `drips:high` | Wallet adapter refactors, new theming engine, a11y overhaul | 💧💧💧 High |

**Step 3 — Claim an Issue**
1. Find an open issue tagged `drips:*` on the [Issues tab](../../issues)
2. Comment **"I'd like to claim this"** and wait for a maintainer to assign it to you
3. Fork the repo, open a branch named `feat/issue-{number}-short-description`

**Step 4 — Submit & Earn**
1. Open a Pull Request referencing the issue (`Closes #XX`)
2. A maintainer reviews and merges your PR
3. Rewards are streamed to your registered wallet address via the Drips protocol 🎉

> 💡 **First-time contributor?** Look for issues tagged `good first issue` alongside `drips:trivial` to get started without friction.

---

## 📁 Project Structure
```
soroban-ui-kit/
├── src/
│   ├── components/
│   │   ├── Button/           # Primary CTA button with loading/tx-pending states
│   │   ├── WalletConnect/    # Multi-wallet connect modal and hook
│   │   ├── TxStatusBadge/    # Displays PENDING / SUCCESS / FAILED tx state
│   │   ├── TokenInput/       # Amount input with token selector and balance display
│   │   └── AddressDisplay/   # Truncated Stellar address with copy + explorer link
│   ├── hooks/                # useWallet, useSorobanTransaction, useBalance
│   ├── utils/                # Address formatting, stroops conversion, error parsing
│   └── theme/                # Tailwind config, CSS variables, design tokens
├── docs/
│   └── examples/             # Usage examples and Storybook stories
├── tests/                    # Vitest unit and integration tests
├── package.json
└── README.md
```

---

## 🚀 Getting Started
```bash
npm install @stellarforge-labs/soroban-ui-kit
```
```tsx
import { WalletConnect, TxStatusBadge } from '@stellarforge-labs/soroban-ui-kit'

export default function App() {
  return (
    <div>
      <WalletConnect network="testnet" />
      <TxStatusBadge status="PENDING" />
    </div>
  )
}
```

---

## 📄 License

MIT © [StellarForge Labs](https://github.com/stellarforge-labs)
