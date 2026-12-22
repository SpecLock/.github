<div align="center">

<img src="https://raw.githubusercontent.com/SpecLock/.github/main/profile/banner.svg" alt="SpecLock — Building Sustainable Web3 Solutions" width="100%" />

# SpecLock · Specifications Locked

**Decentralized project management on Avalanche — once recorded, forever secured.** 🔐

[![Live App](https://img.shields.io/badge/Live_App-specklock.netlify.app-6366f1?style=for-the-badge&logo=netlify&logoColor=white)](https://specklock.netlify.app/)
[![Avalanche Fuji](https://img.shields.io/badge/Avalanche-Fuji_Testnet-e84142?style=for-the-badge&logo=avalanche&logoColor=white)](https://testnet.snowtrace.io/address/0x433e3B673B4Edf8D02A3b7A38600eBa1cD6C22C7)
[![Solidity](https://img.shields.io/badge/Solidity-Smart_Contracts-363636?style=for-the-badge&logo=solidity&logoColor=white)](https://github.com/SpecLock/ProjectFactory)
[![Open Source](https://img.shields.io/badge/Open_Source-MIT-22c55e?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](#-license)
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-f472b6?style=for-the-badge&logo=git&logoColor=white)](#-get-involved)

</div>

---

## 🔐 What is SpecLock?

**SpecLock** is a decentralized project management platform built on **Avalanche**. It lets clients and developers collaborate with full transparency: smart contracts manage **milestones, payments and deliverables**, so every agreement is recorded on-chain and cannot be altered afterward.

> **Specifications Locked** — once something is recorded, it remains permanently secured and unchangeable.

### How it works

1. **Create a project** — the client defines the project and its milestones with deliverables and budgets in AVAX.
2. **Complete milestones** — the developer submits proof of work for each milestone.
3. **Approve & release** — the owner approves the milestone and the smart contract handles the payment.
4. **Everything on-chain** — project state, milestone progress and transactions stay verifiable on Avalanche.

## 🧩 Project components

| Component | Role | Stack | Link |
| --- | --- | --- | --- |
| 🔐 **[SpeckLock](https://github.com/SpecLock/SpeckLock)** | Web app: MetaMask wallet connection, project dashboard, milestones, client/developer roles and dark mode. | React 18 · TypeScript · Tailwind CSS · ethers.js | [Live app](https://specklock.netlify.app/) |
| 🏭 **[ProjectFactory](https://github.com/SpecLock/ProjectFactory)** | Solidity contracts: `Project` manages milestones (`addMilestone`, `completeMilestone`, `approveMilestone`) and `ProjectFactory` creates projects using the factory pattern. | Solidity | [Contract on Snowtrace](https://testnet.snowtrace.io/address/0x433e3B673B4Edf8D02A3b7A38600eBa1cD6C22C7) · [Docs](https://github.com/SpecLock/ProjectFactory/blob/main/docs/ProjectFactory.md) |
| ⛓️ **[SpecificationsChains](https://github.com/SpecLock/SpecificationsChains)** | Fork of Avalanche's starter kit used to explore a custom subnet (Avalanche Academy). | Avalanche · Solidity | [Repo](https://github.com/SpecLock/SpecificationsChains) |

## ⚙️ Tech Stack

![Avalanche](https://img.shields.io/badge/Avalanche-E84142?style=flat-square&logo=avalanche&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![ethers.js](https://img.shields.io/badge/ethers.js-2535A0?style=flat-square&logo=ethereum&logoColor=white)
![MetaMask](https://img.shields.io/badge/MetaMask-F6851B?style=flat-square&logo=metamask&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![IPFS](https://img.shields.io/badge/IPFS-65C2CB?style=flat-square&logo=ipfs&logoColor=white)
![The Graph](https://img.shields.io/badge/The_Graph-6747ED?style=flat-square&logo=thegraph&logoColor=white)

## 🏢 About Specifications Locked

Specifications Locked is an **open-source, for-profit Web3 organization** building sustainable DApps and blockchain projects. We bridge the gap between **open-source transparency** and **profitable, scalable solutions** — starting with SpecLock.

| | Mission |
| --- | --- |
| 🌍 | Create **sustainable and decentralized** solutions. |
| 🔒 | Ensure **immutability, security, and transparency** in all projects. |
| ⚡ | Innovate in **blockchain, smart contracts, and DApps**. |
| 🤝 | Foster an **open-source and collaborative** development environment. |

## 🤝 Get Involved

We are always looking for contributors, developers and visionaries to help build SpecLock:

1. 🐛 **Pick an issue** — [SpeckLock issues](https://github.com/SpecLock/SpeckLock/issues) · [ProjectFactory issues](https://github.com/SpecLock/ProjectFactory/issues)
2. 🛠️ **Contribute** — fork the repo, create a branch, commit your changes and open a pull request.
3. 💬 **Discuss ideas** — join [Discussions](https://github.com/orgs/SpecLock/discussions).
4. ⭐ **Star & share** our repositories to support the project.

## 📄 License

All our open-source projects are released under the **MIT License**, unless stated otherwise.

---

<div align="center">

**Specifications Locked** — *Once recorded, forever secured.* 🔐

</div>
