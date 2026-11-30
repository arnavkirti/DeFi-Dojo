# DeFi-Dojo

DeFi-Dojo is an interactive learning platform that teaches decentralized finance (DeFi) through games, simulations, and hands-on challenges.

Users can explore core DeFi concepts—including token swaps, staking, yield generation, flash loans, and DAO governance—without risking real funds.

## Features

- **Token swapping:** Simulate decentralized exchange (DEX) swaps and understand price impact, liquidity, and slippage.
- **Staking and yield:** Learn how staking works and how yield is generated.
- **Flash-loan simulation:** Explore flash-loan mechanics in a safe, educational environment.
- **DAO governance:** Participate in simulated governance proposals and voting.
- **Interactive challenges:** Reinforce DeFi concepts through problem-solving activities.

## Screenshots

![DeFi-Dojo application](frontend/public/Screenshot.png)

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS, OnchainKit |
| Smart contracts | Solidity, OpenZeppelin, ERC-20, ERC-721 |
| Blockchain | Base, Coinbase tools |
| Indexing | The Graph |
| AI / agents | AgentKit, Autonome |
| Development | Remix |

Update this table to include only the technologies actually integrated in the repository.

## Architecture

```text
User
 |
 v
Next.js frontend
 |
 +--> Wallet connection / OnchainKit
 |
 +--> Smart contracts on Base
 |
 +--> The Graph for indexed blockchain data
 |
 +--> AgentKit / Autonome for AI-assisted learning
```

1. The user connects a wallet and selects a DeFi learning module.
2. The frontend interacts with simulated or deployed smart contracts.
3. Transactions and protocol activity are indexed through The Graph.
4. Interactive challenges and AI assistance guide the user through DeFi concepts.

## Prerequisites

- Node.js 18 or later
- npm 9 or later
- A Web3 wallet such as MetaMask or Coinbase Wallet
- A Base testnet account funded with test ETH, if using onchain features

## Getting started

### 1. Clone the repository

```bash
git clone [https://github.com/arnavkirti/DeFi-Dojo.git](https://github.com/arnavkirti/DeFi-Dojo.git)
cd DeFi-Dojo/frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file:

```bash
cp .env.example .env.local
```

Add the required variables:

```env
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=your_walletconnect_project_id
NEXT_PUBLIC_ALCHEMY_API_KEY=your_alchemy_api_key
NEXT_PUBLIC_BASE_RPC_URL=[https://mainnet.base.org](https://mainnet.base.org)
NEXT_PUBLIC_CONTRACT_ADDRESS=your_deployed_contract_address
```

> Do not commit `.env.local`, private keys, RPC keys, or wallet credentials.

### 4. Start the development server

```bash
npm run dev
```

Open the app at:

```text
http://localhost:3000
```

## Smart contracts

If the repository includes contracts, document:

- Contract location, such as `contracts/` or `frontend/contracts/`
- Deployment network, such as Base Sepolia
- Deployment command
- Contract addresses
- How to verify contracts

Example:

```bash
npx hardhat compile
npx hardhat run scripts/deploy.ts --network base-sepolia
```

## Project structure

```text
.
└── frontend/
    ├── public/
    ├── src/
    ├── package.json
    └── README.md
```

Update this structure to match the repository.

## Learning modules

| Module | What users learn |
|---|---|
| Swapping | DEX mechanics, liquidity pools, price impact, and slippage |
| Staking | Staking rewards, lockups, and yield generation |
| Flash loans | Uncollateralized borrowing, repayment requirements, and risks |
| DAO governance | Proposals, voting power, quorum, and decentralized decision-making |

## Roadmap

- [ ] Add more DeFi learning modules
- [ ] Add progress tracking and quizzes
- [ ] Deploy contracts to Base Sepolia
- [ ] Add automated tests
- [ ] Add a production deployment guide
- [ ] Add accessibility improvements

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request with a clear description

## Authors

Built by [Arnav Kirti](https://github.com/arnavkirti), [Aviral Singh](https://github.com/Av1ralS1ngh), [Pushkar Singh](https://github.com/iitianpushkar), and [Mohammed Talha Ansari](https://github.com/amsorrytola).
