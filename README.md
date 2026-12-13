# Heirloom (WalterSafed) — Trust-Minimized Digital Inheritance Protocol

A decentralized, threshold-based Dead Man's Switch and digital asset recovery protocol built for the **BitNBuild Hackathon (Maharashtra Round)**.

[![React](https://img.shields.io/badge/React-19-blue?logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38BDF8?logo=tailwindcss)](https://tailwindcss.com/)
[![Solidity](https://img.shields.io/badge/Solidity-Hardhat-363636?logo=solidity)](https://hardhat.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Problem Overview

People increasingly hold critical assets digitally — encrypted recovery phrases, private credentials, legal documents, cryptocurrency wallets, and confidential archives.

- **The Inheritance Dilemma:** When an owner becomes permanently unavailable or incapacitated, heirs and beneficiaries often have no reliable way to access these critical assets.
- **The Inactivity Risk:** Traditional dead man's switches relying solely on a simple timer risk premature disclosure if the owner is temporarily offline, hospitalized, or traveling.
- **The Centralization Risk:** Entrusting secrets to a single custodian, cloud platform, or administrator creates single points of failure and unauthorized access risks.

**Heirloom (WalterSafed)** solves this by providing a **trust-minimized, multi-guardian dead man's switch protocol** that guarantees secure asset succession without relying on a single trusted third party.

---

## Key Features

- **Owner Heartbeat Signal:** Regular on-chain check-ins (`heartbeat(vaultId)`) reset the vault countdown timer, confirming the owner's active status.
- **Fail-Safe Grace Period:** When a heartbeat interval expires without a check-in, anyone can invoke `triggerInactivity(vaultId)` to move the vault into `InGracePeriod` rather than releasing data immediately.
- **Multi-Guardian Quorum Verification:** Designated guardians independently attest on-chain (`attestVault(vaultId)`) until the configured `guardianThreshold` is reached.
- **Emergency Owner Intervention:** The owner retains full authority to recover (`heartbeat`) or cancel (`cancelVault`) an active or grace-period vault at any time before claim.
- **Client-Side AES-256-GCM & IPFS Payloads:** Secrets are encrypted client-side via Web Crypto (`PBKDF2` + `AES-GCM`) and referenced by IPFS Content Identifiers.
- **Multi-Role Dashboard:** Switch between **Owner**, **Guardian**, and **Beneficiary** views to monitor heartbeats, submit attestations, and claim/decrypt approved vaults.

---

## Tech Stack

- **Frontend (`client/`):** React 19, Vite 8, Tailwind CSS 3, Ethers.js v6, Lucide React
- **Smart Contracts (`contracts/`):** Solidity, Hardhat, OpenZeppelin Contracts, Ethers.js, Chai
- **Backend (`server/`):** Node.js, Express 5, Mongoose (MongoDB), Ethers.js v6

---

## Vault Lifecycle & State Machine

```
                  +-----------------------------------+
                  |              ACTIVE               |
                  |     (Heartbeat operational)       |
                  +-----------------+-----------------+
                                    |
                    Heartbeat interval expires
                                    |
                                    v
                  +-----------------------------------+
                  |          IN GRACE PERIOD          | <--- Owner can RECOVER / CANCEL
                  |   (Guardians review & approve)    |
                  +-----------------+-----------------+
                                    |
                    Quorum threshold reached (e.g. 2/3)
                                    |
                                    v
                  +-----------------------------------+
                  |             APPROVED              |
                  |  (Payload unlocked for release)   |
                  +-----------------+-----------------+
                                    |
                    Beneficiary claims payload
                                    |
                                    v
                  +-----------------------------------+
                  |              CLAIMED              |
                  |      (Asset transfer complete)    |
                  +-----------------------------------+
```

See [SPEC.md](SPEC.md) for the full contract interface and mechanism specification.

---

## Repository Structure

```
WalterSafed_maharashtra_round/
├── client/                     # React + Vite frontend & Web Crypto encryption
│   ├── src/
│   │   ├── components/         # Navbar, MetricsRow, VaultCard, CreateVaultModal, SecretPayloadViewer, Toast, EmptyState
│   │   ├── context/            # WalletContext (MetaMask / EIP-1193 provider)
│   │   ├── contracts/          # Compiled HeirloomVault ABI
│   │   ├── hooks/              # useDashboardData, useHeirloomVault
│   │   └── utils/              # Client-side AES-GCM encryption helpers
│   └── package.json
├── contracts/                  # Hardhat Solidity project
│   ├── contracts/              # HeirloomVault.sol
│   ├── scripts/                # deploy.cjs
│   ├── test/                   # HeirloomVault.test.cjs
│   └── package.json
├── server/                     # Express + Mongoose API & sentinel/storage services
│   ├── config/                 # MongoDB & key configuration
│   ├── controllers/            # dashboardController, vaultController
│   ├── models/                 # VaultRecord schema
│   ├── routes/                 # /api/v1/dashboard, /api/v1/vaults
│   ├── scripts/                # seed.js, testCrypto.js, testEndToEnd.js
│   └── services/               # chainService, sentinelService, storageService
├── SPEC.md                     # Protocol & contract specification
├── LICENSE                     # MIT License
└── package.json                # Root convenience scripts
```

---

## Getting Started

### Prerequisites

- **Node.js** v18+ (Node 22 recommended)
- **npm**
- **MongoDB** (for running the backend server locally)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Rohit-Pandey10/WalterSafed_maharashtra_round.git
   cd WalterSafed_maharashtra_round
   ```

2. **Install dependencies across packages**
   ```bash
   (cd client && npm install)
   (cd contracts && npm install)
   (cd server && npm install)
   ```

3. **Configure environment variables**
   - Copy `contracts/.env.example` to `contracts/.env` (for contract deployment)
   - Copy `server/.env.example` to `server/.env` (for MongoDB URI, RPC URL, and storage config)

### Running Locally

- **Start the frontend dev server:**
  ```bash
  npm run dev
  ```
- **Start the backend API server:**
  ```bash
  npm run dev:server
  ```
- **Build the frontend for production:**
  ```bash
  npm run build
  ```

### Running Tests & Lint

- **Smart contract tests (Hardhat):**
  ```bash
  npm run test:contracts
  ```
- **Crypto engine verification:**
  ```bash
  npm run test:crypto
  ```
- **Frontend lint:**
  ```bash
  cd client && npm run lint
  ```

---

## License

This project is open-source and licensed under the [MIT License](LICENSE).
