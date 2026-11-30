
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=transparent&height=140&text=Mohammed%20Abu%20Samra&fontSize=58&fontColor=38BDF8&fontAlignY=55" width="100%" alt="Mohammed Abu Samra" />

<h2>Backend Developer | Node.js & TypeScript</h2>

<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=800&color=E0F2FE&center=true&vCenter=true&width=680&lines=Computer+Systems+Engineering+Student;Backend+Developer+%7C+Node.js+%26+TypeScript;Building+DeployMe+%E2%9A%A1+PostgreSQL+%2B+Redis+%2B+AI;Competitive+Programmer+%26+Freelance+Engineer" alt="Typing SVG" />
</a>

<br/>

<img src="https://img.shields.io/badge/Computer%20Systems%20Engineering-0c2d48?style=for-the-badge&logo=academia&logoColor=38BDF8&labelColor=07111f" />
<img src="https://img.shields.io/badge/Location-Gaza%2C%20Palestine-0284c7?style=for-the-badge&logo=googlemaps&logoColor=white&labelColor=07111f" />

<br/><br/>

<a href="https://www.linkedin.com/in/mohammed-abu-samra-368251391/"><img src="https://img.shields.io/badge/LinkedIn-0284c7?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=07111f" /></a>
<a href="mailto:mohammedabosamra22@gmail.com"><img src="https://img.shields.io/badge/Email-0e7490?style=for-the-badge&logo=gmail&logoColor=white&labelColor=07111f" /></a>
<a href="https://github.com/mohammedabusamra04"><img src="https://img.shields.io/badge/GitHub-0c2d48?style=for-the-badge&logo=github&logoColor=38BDF8&labelColor=07111f" /></a>
<a href="https://t.me/DeployMeRadarBot"><img src="https://img.shields.io/badge/Telegram_Bot-@DeployMeRadarBot-0369a1?style=for-the-badge&logo=telegram&logoColor=white&labelColor=07111f" /></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=mohammedabusamra04&label=Profile%20Views&color=0284c7&style=for-the-badge" />
<img src="https://img.shields.io/github/followers/mohammedabusamra04?label=Followers&style=for-the-badge&color=0ea5e9&labelColor=07111f" />
<img src="https://img.shields.io/github/stars/mohammedabusamra04?label=Stars&style=for-the-badge&color=38bdf8&labelColor=07111f" />

</div>

---

## 👤 About Me

I'm a Computer Systems Engineering student and Backend & Automation Developer, focused on designing production-grade APIs, scalable data pipelines, and reliable server-side architectures.

My flagship live project is **DeployMe (@DeployMeRadarBot)**, an automated multi-user job aggregation and matching platform built with Node.js, TypeScript, PostgreSQL, Prisma ORM, Redis, and Google Gemini, aggregating 13 Arab and global job sources with advisory locks, equivalence-class matching, and crash-resilient Telegram delivery.

I also built **EventPulse** (a security-first event registration backend) and **CP-31 Offline Judge** (a FastAPI + C++ competitive programming judge).

I approach engineering with a product mindset — writing SOLID, test-backed code and reasoning about race conditions, query budgets, and real-world scale.

<br/>

<div align="center">

### 🎯 Open To

<img src="https://img.shields.io/badge/Remote%20Backend%20Roles-0284c7?style=flat-square&labelColor=07111f" />
<img src="https://img.shields.io/badge/AI%20%26%20Automation%20Engineering-0e7490?style=flat-square&labelColor=07111f" />
<img src="https://img.shields.io/badge/Freelance%20Projects-0369a1?style=flat-square&labelColor=07111f" />
<img src="https://img.shields.io/badge/Open%20Source%20Collaboration-0c2d48?style=flat-square&labelColor=07111f" />

</div>

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=ts,js,py,cpp,c,java&theme=dark" />

<br/><br/>

**Backend & Databases**

<img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,postgresql,prisma,sqlite,redis,mysql&theme=dark" />

<br/><br/>

**Frontend**

<img src="https://skillicons.dev/icons?i=html,css,react,tailwind&theme=dark" />

<br/><br/>

**DevOps, Testing & Tooling**

<img src="https://skillicons.dev/icons?i=git,github,docker,linux,vitest,postman,vscode&theme=dark" />

</div>

---

## 🚀 Featured Projects

<details open>
<summary><b>⚡ DeployMe — Automated Job Radar & Matching Bot</b></summary>

<br/>

A live multi-user Telegram job-aggregation and matching platform connecting Arab and global tech opportunities with personalized stack filtering and evening digests.

| Category | Details |
|:---|:---|
| **Stack** | Node.js 20, TypeScript, Express 5, PostgreSQL, Prisma ORM, Redis, Google Gemini, grammY, Vitest |
| **Scale** | Aggregates 13 Arab & global job sources; equivalence-class matching & chunked cursor dispatcher |
| **Performance** | Multi-tier deduplication, PostgreSQL advisory locks, and rate-limited batch delivery |
| **Reliability** | 1,078+ automated Vitest tests, circuit breakers, and live Render /health telemetry |
| **Live Bot** | [@DeployMeRadarBot](https://t.me/DeployMeRadarBot) · Production Health |

**Engineering Highlights**

Replaced paid scrapers with a zero-cost Gmail + Google Apps Script LinkedIn ingestor, unified evening digest scheduling under idempotent `DeliverySlot` records, and engineered a deterministic scoring pipeline isolating LLM calls to ambiguous titles only.

</details>

<br/>

<details>
<summary><b>🎟️ EventPulse — Event Registration System</b></summary>

<br/>

A production-grade event registration platform built with a security-first, schema-driven backend architecture, deployed live with a lightweight vanilla JS frontend.

| Category | Details |
|:---|:---|
| **Stack** | Node.js, Express 5, PostgreSQL, Sequelize, JWT, bcrypt, Helmet |
| **Scale** | Multi-role registration flow with ownership-scoped access control |
| **Performance** | Optimized query patterns via Sequelize with indexed relational schema |
| **Security** | JWT auth, bcrypt password hashing, Helmet-hardened headers, custom validation engine |
| **Impact** | Live production deployment on Render; used as freelance portfolio proof |
| **Repository** | Event-Registration-System |

**Engineering Highlights**

Identified and documented a TOCTOU race condition in the seat registration flow due to lack of atomic locking, and built a custom schema-driven validation engine from scratch rather than relying on Joi. Enforced verified-purchase logic for reviews and consolidated repeated ownership-check logic across controllers for SOLID compliance.

</details>

<br/>

<details>
<summary><b>⚖️ CP-31 Offline Judge — Competitive Programming Judge</b></summary>

<br/>

A fast local and web competitive programming judge with C++ execution sandboxing, custom checkers, stress testing, and virtual contests.

| Category | Details |
|:---|:---|
| **Stack** | Python, FastAPI, SQLite (WAL), C++ (g++), Docker, GitHub Codespaces |
| **Scale** | 361 curated problems (ratings 800–1900) backed by 338,000+ test cases |
| **Performance** | Tuned for 512 MB RAM environments with embedded worker and -O1 memory-capped compilation |
| **Features** | Custom C++ checkers (chk.cpp), Shrinker stress-testing, virtual contests, and offline math UI |

**Engineering Highlights**

Engineered an automated test-generation and mutation-verification pipeline (L4 coverage) alongside a low-memory embedded execution mode for free-tier cloud deployment.

</details>

---

## 💼 Experience

### Backend Developer Intern (Node.js) · Areisto

<sub>March 2026 — May 2026</sub>

- Completed a 90-hour intensive backend engineering internship building RESTful services with Node.js and relational databases.
- Collaborated on API design, debugging, and production-ready backend workflows.

<br/>

### Freelance Backend Developer · Independent

<sub>2025 — Present</sub>

Delivering backend engineering solutions to clients across international freelancing platforms, translating requirements into production-ready systems.

- Designed and implemented REST APIs with secure authentication and role-based access control.
- Built relational database schemas optimized for data integrity, query efficiency, and clean separation of concerns.
- Automated data ingestion and notification pipelines using Node.js, TypeScript, Python, and Google Apps Script.

<br/>

<div align="center">

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />

</div>

---

## 🏆 Achievements

<div align="center">

| Recognition | Details |
|:---|:---|
| ⚡ **Live Production Bot** | Shipped & maintain DeployMe (@DeployMeRadarBot) with 13 job sources & 1,078+ tests |
| 🚀 **Production Systems** | Deployed EventPulse & CP-31 Offline Judge on Render with hardened architectures |
| 🎓 **Computer Systems Engineering** | Final-year student at Al-Azhar University – Gaza specializing in backend systems |
| 🌍 **Multi-Platform Freelancer** | Active backend presence across Upwork, Mostaql, Khamsat, Freelancer, and LinkedIn |

</div>

---

## 📊 GitHub Analytics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=mohammedabusamra04&show_icons=true&theme=tokyonight&hide_border=true&bg_color=07111f&title_color=38BDF8&icon_color=0EA5E9&text_color=E0F2FE" />

<img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=mohammedabusamra04&theme=tokyonight&hide_border=true&background=07111f&stroke=38BDF8&ring=0EA5E9&fire=38BDF8&currStreakLabel=E0F2FE" />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=mohammedabusamra04&layout=compact&theme=tokyonight&hide_border=true&bg_color=07111f&title_color=38BDF8&text_color=E0F2FE" />

</div>

---

## 📈 Contribution Activity

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=mohammedabusamra04&theme=tokyo-night&bg_color=07111f&color=38BDF8&line=0284c7&point=E0F2FE&hide_border=true" width="100%" />

</div>

---

## 🐍 Contribution Snake

<div align="center">

<img src="https://raw.githubusercontent.com/mohammedabusamra04/mohammedabusamra04/output/github-contribution-grid-snake-dark.svg" width="100%" />

</div>

---

## 📫 Connect With Me

<div align="center">

<a href="mailto:mohammedabosamra22@gmail.com"><img src="https://img.shields.io/badge/Gmail-0e7490?style=for-the-badge&logo=gmail&logoColor=white&labelColor=07111f" /></a>
<a href="https://www.linkedin.com/in/mohammed-abu-samra-368251391/"><img src="https://img.shields.io/badge/LinkedIn-0284c7?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=07111f" /></a>
<a href="https://github.com/mohammedabusamra04"><img src="https://img.shields.io/badge/GitHub-0c2d48?style=for-the-badge&logo=github&logoColor=38BDF8&labelColor=07111f" /></a>
<a href="https://t.me/DeployMeRadarBot"><img src="https://img.shields.io/badge/Telegram-@DeployMeRadarBot-0369a1?style=for-the-badge&logo=telegram&logoColor=white&labelColor=07111f" /></a>

<br/><br/>

**"Creativity is born from struggle."**

</div>
