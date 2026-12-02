<p align="center">
  <img src="./banner.svg" alt="Reza Hedayati — Senior Full-Stack & Blockchain Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/reza-hedayati"><img src="https://img.shields.io/badge/LinkedIn-Reza_Hedayati-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:Hedayati.reza110@gmail.com"><img src="https://img.shields.io/badge/Email-Get_in_touch-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://hoopo.ir"><img src="https://img.shields.io/badge/Building-hoopo.ir-7C3AED?style=for-the-badge&logo=rocket&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Open_to-Remote_roles-22C55E?style=for-the-badge" />
</p>

---

## 👋 About me

I'm a software engineer who builds products **end to end** — from the first architecture sketch and database schema to the API, the UI, and production.

Over **8+ years** I've co-founded a software company, led engineering teams, shipped smart contracts for a regulated crypto service provider, and built full-stack platforms for real businesses. Today I'm building **[Hoopo](https://hoopo.ir)**, an AI-powered language-learning platform.

<table>
  <tr>
    <td align="center" width="25%"><b>8+ years</b><br/><sub>production software</sub></td>
    <td align="center" width="25%"><b>Full-stack</b><br/><sub>DB → API → UI → deploy</sub></td>
    <td align="center" width="25%"><b>Architect</b><br/><sub>system & database design</sub></td>
    <td align="center" width="25%"><b>Team lead</b><br/><sub>led 5–8 engineers</sub></td>
  </tr>
</table>

---

## 🚀 Featured work

### 🎓 [Hoopo](https://hoopo.ir) — AI-powered language learning
`Founder & Lead Engineer` · `TypeScript` `Node.js` `React` `LLMs`

A platform for live online language classes. I own the product architecture, backend, frontend, and infrastructure.
- **Agentic in-class AI assistant** — joins live classes to mentor learners and run conversation practice
- **AI tutor** — a self-study companion with learner memory and adaptive learning paths
- **Scalable domain model** — teachers, cohorts, enrollment, scheduling, and billing, built to grow from one school to a multi-teacher marketplace

### 💃 [ILK Dance Academy](https://ilkdance.ir) — academy management platform
`Full-Stack Engineer` · `NestJS` `Prisma` `PostgreSQL` `React` `Tailwind`

Designed and built the whole platform as the sole engineer: enrollment, classes, instructors, tuition, and financial reports.
- **Dynamic RBAC** — admins change who can access what at runtime, with no code changes or deploys
- **Secure auth** — short-lived in-memory access tokens + httpOnly refresh cookies

<details>
<summary><b>🏗️ See the RBAC data model</b></summary>
<br/>

```mermaid
erDiagram
    USER }o--|| ROLE : has
    ROLE ||--o{ ROLE_PERMISSION : grants
    PERMISSION ||--o{ ROLE_PERMISSION : "assigned via"
    PERMISSION ||--o{ NAV_ITEM : gates
    USER {
        uuid id
        string email
        enum role
    }
    ROLE {
        enum key
        string label
    }
    PERMISSION {
        string key "e.g. users.manage"
    }
    NAV_ITEM {
        string route
        string permissionKey
    }
```

Access is checked by permission keys only — no hard-coded roles in the code. Admins edit the role ↔ permission matrix from the dashboard.
</details>

### ⛓️ [Vaultera](https://vaultera.com) & [BITX](https://bitx.es) — DeFi infrastructure
`Senior Blockchain Engineer` · `Solidity` `Foundry` `TypeScript`

- Tokenized vault infrastructure (ERC-4626 / ERC-7540) on an Enzyme Finance fork
- ERC-4337 account abstraction with custom paymasters, ERC-6900 modular accounts, EIP-7702 gasless onboarding
- Four DEX aggregators integrated for institutional OTC liquidity at a regulated VASP (250+ assets, 100+ countries)

---

## 🧠 What I bring

| | |
|---|---|
| 🏗️ **Architecture first** | I design the system and the database before writing code — clear service boundaries, clean data models, APIs that last. |
| 🧩 **Real full-stack** | Comfortable across the whole stack, so I can take a feature from idea to production alone. |
| 🤖 **AI products** | Designing agentic LLM features that do real work inside a product, not just a chat box. |
| 🔒 **Security mindset** | Smart contract work taught me to think about failure and attack paths in every layer. |
| ⏱️ **Delivery** | Former co-founder — I plan, estimate, and ship on time. |

---

## 🛠️ Tech stack

**Frontend**<br/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />

**Backend & Data**<br/>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" />
<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />

**Blockchain**<br/>
<img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" />
<img src="https://img.shields.io/badge/Foundry-1C1C1C?style=flat-square" />
<img src="https://img.shields.io/badge/Hardhat-FFF100?style=flat-square&logoColor=black" />
<img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
<img src="https://img.shields.io/badge/Circom_(ZK)-4B0082?style=flat-square" />

**DevOps**<br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />

---

<p align="center">
  <b>Looking for an engineer who can own a product from architecture to production?</b><br/>
  Let's talk → <a href="mailto:Hedayati.reza110@gmail.com">Hedayati.reza110@gmail.com</a> · <a href="https://www.linkedin.com/in/reza-hedayati">LinkedIn</a><br/>
  <sub>🌍 Persian · Turkish · English</sub>
</p>
