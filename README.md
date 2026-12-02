# 🎰 Decentralized Smart Contract Lottery (Raffle)

A provably fair, autonomous, and tamper-proof decentralized lottery built with **Solidity** and **Foundry**, powered by **Chainlink VRF v2.5** for verifiable randomness and **Chainlink Automation** for trustless winner selection.

---

## 📖 Overview

Traditional lotteries rely on centralized operators to manage ticket pools, execute draws, and distribute funds—introducing counterparty risk and opacity. This smart contract eliminates intermediaries by encoding the entire raffle lifecycle on-chain:

1. **Automated Entry:** Players enter the raffle by sending at least the minimum `entranceFee` in ETH.
2. **Time-Based Triggers:** **Chainlink Automation** continuously monitors the contract (`checkUpkeep`) and triggers the draw once the configured time `interval` has elapsed, players have joined, and the contract holds a positive ETH balance.
3. **Verifiable Randomness:** Upon upkeep execution (`performUpkeep`), the contract requests a cryptographic random number from **Chainlink VRF v2.5**.
4. **Instant Payout:** Once the VRF coordinator fulfills the request (`fulfillRandomWords`), a winner is deterministically selected using modulo arithmetic, the entire prize pool is transferred directly to the winner, and the raffle state resets for the next round.

---

## 🛠️ Tech Stack & Dependencies

- **Smart Contract Language:** Solidity (`^0.8.19`)
- **Development & Testing Framework:** [Foundry](https://book.getfoundry.sh/) (`forge`, `cast`, `anvil`)
- **Oracles & Middleware:**
  - [Chainlink VRF v2.5](https://docs.chain.link/vrf) — Cryptographically verifiable random number generation
  - [Chainlink Automation](https://docs.chain.link/chainlink-automation) — Decentralized, time-based smart contract execution
- **Utilities:** [Foundry DevOps Tools](https://github.com/Cyfrin/foundry-devops) & Solmate

---

## 📂 Project Structure

```text
foundry-smart-contract-lottery-f26/
├── .github/workflows/       # CI/CD automated testing workflows
├── img/                     # Architecture diagrams & project assets
├── lib/                     # Installed dependencies (chainlink, forge-std, etc.)
├── script/                  # Deployment and Chainlink interaction scripts
│   ├── DeployRaffle.s.sol
│   ├── HelperConfig.s.sol
│   └── Interactions.s.sol
├── src/                     # Core smart contracts
│   └── Raffle.sol
├── test/                    # Unit & staging test suites
│   ├── unit/
│   │   └── RaffleTest.t.sol
│   └── integration/
├── .env.example             # Environment variable template
├── foundry.toml             # Foundry configuration
└── Makefile                 # Shortcut commands for build, test, and deploy