# School Management System 

A modular smart contract ecosystem for managing educational institutions on-chain. This project facilitates decentralized management of teachers, students, assignments, and school fees using Solidity.

---

##  Architecture Overview

The system is composed of three core smart contracts that interact to provide a seamless school management experience:

### 1. `HybitToken` (ERC20) 
- **Purpose**: The utility token of the ecosystem (`HBT`).
- **Features**: 
  - Standard ERC20 functionality (Transfer, Approve, TransferFrom).
  - Minting capability controlled by the owner.
  - Used for fee payments within the school system.

### 2. `Teachers` 
- **Purpose**: Manages faculty records and academic activities.
- **Key Features**:
  - **Faculty Management**: Admin-only ability to add teacher profiles.
  - **Attendance**: Teachers can mark student presence.
  - **Academic Records**: Teachers can assign grades and distribute assignments to students.

### 3. `Students` 
- **Purpose**: Handles student registration and administrative interactions.
- **Key Features**:
  - **Managed Enrollment**: Only registered teachers can add new students.
  - **Fee Payments**: Supports dual payment methods (ETH or `HybitToken`).
  - **Academic Dashboard**: Students can view their grades and submit completed assignments.

---

##  Technical Stack

- **Language**: Solidity `^0.8.28`
- **Framework**: Hardhat
- **Library**: Ethers.js
- **Network Support**: Local Hardhat, Sepolia, Mainnet

---

##  Quick Start

### Installation
```bash
npm install
```

### Compilation
```bash
npm run compile
```

### Testing
```bash
npm run test
```

### Deployment
To deploy to the Sepolia testnet:
```bash
npm run deploy:sepolia
```

---

##  Commands

| Task | Command |
| :--- | :--- |
| Compile Contracts | `npm run compile` |
| Run Tests | `npm run test` |
| Deploy Local | `npm run deploy:local` |
| Deploy Sepolia | `npm run deploy:sepolia` |
| Verify Sepolia | `npm run verify:sepolia` |

---
