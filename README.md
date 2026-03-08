# 🎰 Lottery Smart Contract

> A provably fair, decentralized lottery protocol built with **Solidity** and **Foundry** — powered by **Chainlink VRF v2** for verifiable randomness and **Chainlink Automation** for trustless winner selection.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Solidity](https://img.shields.io/badge/Solidity-%5E0.8.20-blue)](https://soliditylang.org/)
[![Foundry](https://img.shields.io/badge/Built%20with-Foundry-orange)](https://book.getfoundry.sh/)
[![Network](https://img.shields.io/badge/Network-Sepolia%20Testnet-purple)](https://sepolia.etherscan.io/)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [How It Works](#-how-it-works)
- [Protocol Architecture](#-protocol-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Setup](#environment-setup)
- [Usage](#-usage)
  - [Build](#build)
  - [Test](#test)
  - [Gas Snapshots](#gas-snapshots)
  - [Deploy](#deploy)
  - [Interact via Cast](#interact-via-cast)
- [Deployed Contracts (Sepolia)](#-deployed-contracts-sepolia)
- [Security Considerations](#-security-considerations)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

**Lottery Smart Contract** is a fully on-chain, permissionless raffle system where anyone can enter by paying an entrance fee. At regular intervals, a winner is automatically selected using **Chainlink VRF v2** (for tamper-proof randomness) and **Chainlink Automation** (to trigger winner selection without any manual intervention). The entire prize pool is transferred to the winner instantly — no middlemen, no trust required.

Key properties:
- ✅ **Provably fair** — randomness sourced from Chainlink VRF, verifiable on-chain
- ✅ **Fully automated** — Chainlink Automation calls `performUpkeep` on schedule
- ✅ **Trustless** — no admin can interfere with the draw
- ✅ **Transparent** — all entries, draws, and winners are publicly visible on-chain

---

## ⚙️ How It Works

### 1. Enter the Lottery
Any user can enter by calling `enterRaffle()` and sending the required entrance fee in ETH. Their address is added to the players array.

### 2. Upkeep Check
Chainlink Automation periodically calls `checkUpkeep()`. The contract returns `true` (upkeep needed) when:
- Enough time has passed since the last draw
- There is at least one player
- The contract has a non-zero ETH balance
- The raffle is in an `OPEN` state

### 3. Request Randomness
When upkeep is needed, `performUpkeep()` is called. The contract transitions to a `CALCULATING` state (blocking new entries) and requests a random number from Chainlink VRF.

### 4. Winner Selection
Chainlink VRF fulfills the request by calling `fulfillRandomWords()`. The contract uses the random number to pick a winner from the players array using modulo arithmetic, resets the lottery, and sends the full ETH balance to the winner.

---

## 🏗 Protocol Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Raffle.sol                        │
│                                                     │
│  enterRaffle()        checkUpkeep()                 │
│  performUpkeep()      fulfillRandomWords()          │
│  getRecentWinner()    getRaffleState()              │
└──────┬───────────────────────┬──────────────────────┘
       │                       │
       ▼                       ▼
┌─────────────┐     ┌──────────────────────┐
│  Chainlink  │     │   Chainlink          │
│  VRF v2     │     │   Automation         │
│ (Randomness)│     │ (Auto performUpkeep) │
└─────────────┘     └──────────────────────┘
       │
       ▼
┌─────────────────┐
│  Winner gets    │
│  full ETH pool  │
└─────────────────┘
```

---

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| **Solidity ^0.8.20** | Smart contract language |
| **Foundry (Forge)** | Testing, building, deploying |
| **Anvil** | Local EVM node for development |
| **Cast** | CLI for contract interaction |
| **Chainlink VRF v2** | Verifiable on-chain randomness |
| **Chainlink Automation** | Trustless, scheduled upkeep execution |
| **OpenZeppelin** | Utility libraries |
| **Sepolia Testnet** | Deployment target |

---

## 📁 Project Structure

```
lottery-smart-contract/
├── .github/
│   └── workflows/          # CI/CD pipelines
├── lib/                    # Foundry dependencies (git submodules)
│   ├── forge-std/
│   ├── openzeppelin-contracts/
│   └── chainlink-brownie-contracts/
├── script/
│   ├── DeployRaffle.s.sol      # Main deployment script
│   ├── HelperConfig.s.sol      # Network config (local/testnet)
│   └── Interactions.s.sol      # Scripts to create subscriptions, fund, add consumers
├── src/
│   └── Raffle.sol              # Core lottery contract
├── test/
│   ├── unit/
│   │   └── RaffleTest.t.sol    # Unit tests
│   └── integration/            # Integration tests
├── foundry.toml                # Foundry configuration
├── foundry.lock
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Foundry](https://book.getfoundry.sh/getting-started/installation) — `curl -L https://foundry.paradigm.xyz | bash`
- [Git](https://git-scm.com/)
- A funded Sepolia wallet with test ETH and LINK tokens

Verify Foundry installation:
```bash
forge --version
cast --version
anvil --version
```

### Installation

```bash
# Clone the repository
git clone https://github.com/adityachotaliya9299-jpg/lottery-smart-contract.git
cd lottery-smart-contract

# Install dependencies (git submodules)
forge install
```

### Environment Setup

Create a `.env` file in the root directory:

```env
# Required for testnet deployment
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/<YOUR_ALCHEMY_KEY>
PRIVATE_KEY=0x<YOUR_WALLET_PRIVATE_KEY>

# Chainlink VRF (get from https://vrf.chain.link)
VRF_SUBSCRIPTION_ID=<YOUR_SUBSCRIPTION_ID>

# Optional: for contract verification on Etherscan
ETHERSCAN_API_KEY=<YOUR_ETHERSCAN_API_KEY>
```

> ⚠️ **Never commit your `.env` file.** It is already listed in `.gitignore`.

Load the environment:
```bash
source .env
```

---

## 🧪 Usage

### Build

Compile all contracts:
```bash
forge build
```

### Test

Run the full test suite:
```bash
forge test
```

Run with verbosity for detailed output:
```bash
forge test -vvvv
```

Run a specific test:
```bash
forge test --match-test testRaffleInitializesInOpenState -vvvv
```

Run only unit tests:
```bash
forge test --match-path test/unit/*
```

### Format

Auto-format Solidity code:
```bash
forge fmt
```

### Gas Snapshots

Generate gas usage report:
```bash
forge snapshot
```

### Local Node (Anvil)

Spin up a local Ethereum node:
```bash
anvil
```

> On a local Anvil network, the deploy script uses a **mock VRF Coordinator** and **mock Automation** so you can test without real Chainlink subscriptions.

### Deploy

**Local (Anvil):**
```bash
forge script script/DeployRaffle.s.sol:DeployRaffle \
  --rpc-url http://localhost:8545 \
  --private-key <anvil_private_key> \
  --broadcast
```

**Sepolia Testnet:**
```bash
forge script script/DeployRaffle.s.sol:DeployRaffle \
  --rpc-url $SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast \
  --verify \
  --etherscan-api-key $ETHERSCAN_API_KEY
```

> Before deploying to Sepolia, make sure you have:
> 1. Created a VRF subscription at [vrf.chain.link](https://vrf.chain.link)
> 2. Funded it with LINK tokens
> 3. Added the deployed `Raffle` contract address as a consumer

### Interact via Cast

Enter the raffle:
```bash
cast send <RAFFLE_ADDRESS> \
  "enterRaffle()" \
  --value 0.01ether \
  --private-key $PRIVATE_KEY \
  --rpc-url $SEPOLIA_RPC_URL
```

Check raffle state:
```bash
cast call <RAFFLE_ADDRESS> \
  "getRaffleState()(uint256)" \
  --rpc-url $SEPOLIA_RPC_URL
```

Get recent winner:
```bash
cast call <RAFFLE_ADDRESS> \
  "getRecentWinner()(address)" \
  --rpc-url $SEPOLIA_RPC_URL
```

Get current players count:
```bash
cast call <RAFFLE_ADDRESS> \
  "getNumberOfPlayers()(uint256)" \
  --rpc-url $SEPOLIA_RPC_URL
```

Get entrance fee:
```bash
cast call <RAFFLE_ADDRESS> \
  "getEntranceFee()(uint256)" \
  --rpc-url $SEPOLIA_RPC_URL
```

---

## 📜 Deployed Contracts (Sepolia)

| Contract | Address |
|----------|---------|
| Chainlink VRF Coordinator (Sepolia) | `0x8103B0A8A00be2DDC778e6e7eaa21791Cd364625` |
| LINK Token (Sepolia) | `0x779877A7B0D9E8603169DdbD7836e478b4624789` |

> After deploying, add your `Raffle` contract address as a consumer in your VRF subscription at [vrf.chain.link](https://vrf.chain.link), and register it with [automation.chain.link](https://automation.chain.link).

---

## 🔒 Security Considerations

- **VRF Fulfillment**: Only the Chainlink VRF Coordinator can call `fulfillRandomWords()`. Any direct call from an external account will revert.
- **Reentrancy**: The winner's ETH transfer happens after all state resets, following the Checks-Effects-Interactions pattern.
- **CALCULATING State**: The raffle locks new entries while a randomness request is in-flight, preventing manipulation between request and fulfillment.
- **Subscription Funding**: If the VRF subscription runs out of LINK, `performUpkeep` will revert. Ensure the subscription stays funded in production.
- **Automation Registration**: Without a registered Chainlink Automation upkeep, `performUpkeep` will never be called automatically. Always verify registration after deployment.

> **This project is for educational purposes.** It has not been formally audited. Do not use on mainnet with real funds without a professional security audit.

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Write tests for your changes
4. Run `forge test` and ensure all tests pass
5. Run `forge fmt` to format your code
6. Submit a pull request

Please follow the [Conventional Commits](https://www.conventionalcommits.org/) standard for commit messages.

---

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE](./LICENSE) for details.

---

Built with ❤️ using [Foundry](https://book.getfoundry.sh/) & [Chainlink](https://chain.link/)