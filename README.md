<div align="center">

![LYNQ Logo](./frontend/landing-v2/public/LYNQ.png)

# LYNQ

### Your Link to Onchain Credit

[![License](https://img.shields.io/badge/license-UNLICENSED-red.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![NestJS](https://img.shields.io/badge/NestJS-10.0+-E0234E.svg?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636.svg?logo=solidity&logoColor=white)](https://soliditylang.org/)
[![Mantle](https://img.shields.io/badge/Mantle-Sepolia-000000.svg?logo=ethereum&logoColor=white)](https://www.mantle.xyz/)
[![Railway](https://img.shields.io/badge/Railway-Deployed-0B0D0E.svg?logo=railway&logoColor=white)](https://railway.app/)
[![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000.svg?logo=vercel&logoColor=white)](https://lynq-mantle.vercel.app)

**A Mantle-native, AI-powered DeFi lending platform where credit is earned through onchain behavior, not just collateral.**


### What Makes LYNQ Different?

**Learn DeFi. Build Reputation. Unlock Credit.**

| Traditional DeFi | LYNQ |
|------------------|------|
| Over-collateralized only | Reputation + Collateral based |
| No credit history | Verifiable onchain reputation |
| High barriers to entry |  Learn-to-earn credit access |
|  Opaque risk models |  I-powered transparent scoring |
|  Single chain focus |  Multi-chain with Mantle core |

</div>

---

## 📑Table of Contents

- [Features](#-features)
- [Architecture](#️-architecture)
- [Smart Contracts](#-deployed-smart-contracts-mantle-sepolia-testnet)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Deployment](#-deployment)
- [ML Risk Scoring](#-ml-risk-scoring)
- [Testing](#-testing)
- [Contributing](#-contributing)

---

##  Why LYNQ?

<table>
<tr>
<td width="50%">

###  For Newcomers
- **Risk-Free Learning** with locked tokens
- **Step-by-step DeFi education** 
- **Build reputation safely** before real capital
- **Gamified progression** system
- **No prior experience needed**

</td>
<td width="50%">

###  For DeFi Veterans
- **Instant liquidity** via collateral
- **Lower interest rates** with reputation
- **AI-powered fair pricing**
- **Multi-chain flexibility**
- **Transparent risk assessment**

</td>
</tr>
</table>

---

## By The Numbers

<div align="center">

| Metric | Value | Description |
|--------|-------|-------------|
|  **Total Value Locked** | $0 (Testnet) | Production deployment pending |
|  **Active Users** | Growing | Early adopters testing |
|  **Loans Processed** | 50+ | On Mantle Sepolia testnet |
| **Avg. Gas Cost** | ~90% lower | vs. Ethereum mainnet |
| **Credit Score Accuracy** | 87%+ | ML model performance |
| **Transaction Speed** | <2s | Mantle L2 finality |

# LYNQ - Decentralized Finance Platform

<div align="center">
  <img src="public/logo.ico" alt="LYNQ Logo" width="100"/>
  
  **Borrow. Build. Belong.**
  
  *A comprehensive multi-chain DeFi platform*

  [![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
  [![Multi-Chain](https://img.shields.io/badge/Built%20on-Multi--Chain-00D4AA.svg)](https://aptos.dev)
  [![React](https://img.shields.io/badge/Frontend-React%2018-61DAFB.svg)](https://react.dev)
  [![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6.svg)](https://typescriptlang.org)
</div>

---

<div align="left">

## Features

### Product Capabilities

**Wallet Authentication:** Sign-in utilizing Ethereum wallet standard EIP-4361 (SIWE).

**AI Credit Scoring:** Machine learning-powered risk assessment integrating SHAP explainability for transparent loan approval and rejection criteria.

**On-Chain Loan Management:** Automated settlement and lifecycle execution via audited Solidity smart contracts.

**Multi-Chain Infrastructure:** Primary deployment on Mantle L2 achieving significant gas cost reductions, supported by Ethereum and Polygon testnets.

**Real-Time Notifications:** Telegram bot integration utilizing webhooks for instant operational alerts.

### System Architecture & Security

**Contract Security:** Baseline implementation of ReentrancyGuard, Pausable states, and strict Access Control.

**Model Management:** Versioning infrastructure via S3 supporting A/B testing and algorithmic rollbacks.

**Infrastructure Health:** Comprehensive telemetry and health monitoring across all service endpoints.

**Modular Design:** Decoupled system components to isolate dependencies and facilitate maintenance.

### Technical Stack

| Component | Technology | Implementation Details |
| :--- | :--- | :--- |
| **Backend API** | NestJS 10, TypeScript | Core business logic and routing |
| **Database** | Supabase PostgreSQL, Prisma ORM | Relational data persistence |
| **Machine Learning** | FastAPI, AWS EC2, S3 | Model execution and versioned storage |
| **Smart Contracts** | Solidity 0.8.20, Hardhat | On-chain logic and compilation |
| **Asynchronous Jobs** | BullMQ, Redis | Message queuing and task processing |
| **Deployment** | Railway, AWS, Mantle | Cloud and blockchain infrastructure |
| **Testing Suite** | Jest, Supertest, Hardhat | Unit, integration, and contract validation |

</div>


---

##  Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                    React Frontend (Vite + TailwindCSS)               │
│                    + ethers.js for Web3 interactions                 │
└────────────────────────────┬─────────────────────────────────────────┘
                             │ HTTPS/REST API + WebSocket
                             ▼
┌──────────────────────────────────────────────────────────────────────┐
│              NestJS Backend (Railway Hosted + Auto-Scale)            │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Modules: Auth • Loans • Risk • Blockchain • Telegram • Admin│   │
│  └──────────────────────────────────────────────────────────────┘   │
└──┬────────┬────────┬─────────┬─────────┬──────────┬────────┬────────┘
   │        │        │         │         │          │        │
   ▼        ▼        ▼         ▼         ▼          ▼        ▼
┌──────┐ ┌──────┐ ┌───────┐ ┌────────┐ ┌───────┐ ┌──────┐ ┌───────┐
│Supa- │ │FastAPI│ │Telegram│ │Smart   │ │Redis  │ │BullMQ│ │AWS S3 │
│base  │ │ML Svc │ │Bot API │ │Contracts│ │Cache  │ │Queues│ │Models │
│Auth+ │ │(AWS   │ │Webhooks│ │(Mantle │ │(Rail- │ │Jobs  │ │(Ver-  │
│DB    │ │EC2+   │ │        │ │Sepolia)│ │way)   │ │      │ │sioned)│
│(Pg)  │ │Lambda)│ │        │ │EVM     │ │       │ │      │ │       │
└──────┘ └───┬───┘ └───────┘ └────────┘ └───────┘ └──────┘ └───────┘
             │                     │
             │                     │
             ▼                     ▼
      ┌──────────────┐     ┌──────────────┐
      │ AWS S3 Bucket│     │Block Explorer│
      │ ML Models    │     │   Mantle     │
      │ (Versioned)  │     │   Sepolia    │
      └──────────────┘     └──────────────┘
```

### Data Flow

1. **User Authentication**: Wallet connects → Signs SIWE message → Backend verifies → JWT issued
2. **Loan Request**: Frontend → Backend validates → ML Service evaluates risk → Smart contract called
3. **Risk Assessment**: Wallet data analyzed → ML model predicts default probability → Interest rate calculated
4. **On-chain Settlement**: Loan created → Collateral locked → Funds transferred → Events emitted
5. **Monitoring**: Telegram notifications → Health checks → BullMQ jobs for async tasks

---

## Deployed Smart Contracts (Mantle Sepolia Testnet)

### Main Contract Suite (Production-Ready)

| Contract | Address | Explorer | Purpose |
|----------|---------|----------|---------|
| **LoanPlatform** | `0x2Ec5fD3E16e6fC4170010844969d2458fB192f9E` | [View →](https://explorer.sepolia.mantle.xyz/address/0x2Ec5fD3E16e6fC4170010844969d2458fB192f9E) | Main entry point for all loan operations |
| **TrustScore** | `0x15CAaA13e41937178F1B84eDB0193dc54230E27A` | [View →](https://explorer.sepolia.mantle.xyz/address/0x15CAaA13e41937178F1B84eDB0193dc54230E27A) | User credit score and reputation management |
| **CollateralManager** | `0x2074C5959f37CbF5fA2b1782E770B04bfbC93ebA` | [View →](https://explorer.sepolia.mantle.xyz/address/0x2074C5959f37CbF5fA2b1782E770B04bfbC93ebA) | Collateral deposits, liquidations, and seizure |
| **InterestRateModel** | `0x38d116a3Ed5104fEBB6f0455ce04A03172F28e45` | [View →](https://explorer.sepolia.mantle.xyz/address/0x38d116a3Ed5104fEBB6f0455ce04A03172F28e45) | Dynamic interest rate calculation |

### 🔄 Alternative Implementation (Lightweight)

| Contract | Address | Explorer | Use Case |
|----------|---------|----------|----------|
| **LoanCore** | `0x0E5419f4644afEdE849D24eeDebb9D491b821F9e` | [View →](https://explorer.sepolia.mantle.xyz/address/0x0E5419f4644afEdE849D24eeDebb9D491b821F9e) | Simplified loan management |
| **CollateralVault** | `0x1470b502711b080C7B9A061FD637A2514f362D10` | [View →](https://explorer.sepolia.mantle.xyz/address/0x1470b502711b080C7B9A061FD637A2514f362D10) | Basic collateral storage |

### 🌐 Network Details

```yaml
Network: Mantle Sepolia Testnet (L2)
Chain ID: 5003
RPC: https://rpc.sepolia.mantle.xyz
Explorer: https://explorer.sepolia.mantle.xyz
Faucet: https://faucet.sepolia.mantle.xyz
Currency: MNT (Test Tokens)
Deployer: 0xa025505514a057D9f7D9aA6992e0f30Fa5072071
```

### 📊 Contract Architecture

```
LoanPlatform (Main Entry Point)
├── TrustScore.sol         // Credit scoring & reputation
├── CollateralManager.sol  // Collateral handling
└── InterestRateModel.sol  // Interest calculation

Features:
✅ Ownable (Access Control)
✅ ReentrancyGuard (Security)
✅ Pausable (Emergency Stop)
✅ Event Logging (Transparency)
✅ Upgradeable Design (Future-proof)
```







 
