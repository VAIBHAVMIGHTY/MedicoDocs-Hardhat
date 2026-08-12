# MedicoDocs — Smart Contracts (Hardhat)

Solidity smart-contract codebase for **MedicoDocs**, a blockchain-based patient
medical-record system. Deploys the `PatientMedicalRecordSystem` contract and
(optionally) syncs the address + ABI into the Next.js frontend and the subgraph.

> Part of a 3-repo project:
> - **MedicoDocs-Hardhat** (this repo) — smart contracts
> - [MedicoDocs-Nextjs](https://github.com/VAIBHAVMIGHTY/MedicoDocs-Nextjs) — frontend
> - [MedicoDocs-TheGraph](https://github.com/VAIBHAVMIGHTY/MedicoDocs-TheGraph) — subgraph indexer

## Prerequisites

- Node.js 18+ (tested on 22)
- npm
- [MetaMask](https://metamask.io/) browser extension (to use the frontend)

## Folder layout expectation

The frontend-sync script writes into a **sibling** folder, so keep the three
repos side by side:

```
MedicoDocs/
├── MedicoDocs-Hardhat/    <- you are here
├── MedicoDocs-Nextjs/
└── MedicoDocs-TheGraph/
```

## Setup

```bash
npm install
cp .env.example .env        # on Windows: copy .env.example .env
```

For local development the defaults in `.env.example` are enough — no testnet
keys required.

## Run locally (recommended)

1. **Start a local blockchain** (leave this terminal running):

   ```bash
   npx hardhat node
   ```

   This prints 20 funded accounts + private keys on `http://127.0.0.1:8545`
   (chainId **31337**). Import a few of these keys into MetaMask.

2. **Deploy the contracts** to the local node (new terminal):

   ```bash
   npx hardhat deploy --network localhost
   ```

   With `UPDATE_FRONT_END=true` this automatically writes the deployed address
   and ABI into `../MedicoDocs-Nextjs/constants/`.

3. **(Optional) seed demo data** — register hospitals/doctors/patients:

   ```bash
   npx hardhat run scripts/addHospitals.js --network localhost
   npx hardhat run scripts/addDoctors.js --network localhost
   npx hardhat run scripts/registerPatients.js --network localhost
   ```

## Test

```bash
npm test          # unit tests on the in-process hardhat network
```

## Deploy to a testnet (optional)

Goerli is deprecated — use **Sepolia**. Fill the RPC + private keys in `.env`, then:

```bash
npx hardhat deploy --network sepolia
```

## Namely accounts

The config maps roles to the first four accounts: `deployer` (0), `hospital`
(1), `doctor` (2), `patient` (3).
