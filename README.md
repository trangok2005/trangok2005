# 👋 Hi there, I'm Tran Van Trang!

<div align="center">

**Software Engineer Intern candidate** · Backend & AI-integrated apps · Python · Django · PostgreSQL · TypeScript

[![Email](https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:trangok005@gmail.com)
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-111827?style=for-the-badge&logo=githubpages&logoColor=white)](https://trangok2005.github.io/)

</div>

---

## 🚀 About Me

I am a **fourth-year Information Technology student** at **Ho Chi Minh City Open University**, looking for a **Software Engineer internship**. I build software end to end: REST APIs with role-based access control, asynchronous processing and AI-integrated apps, from database design and backend services to web interfaces and deployment. I like shipping things that real people actually use, and I want to join a team where I can learn professional engineering practices and contribute to real-world products.

- 📍 **Location:** Ho Chi Minh City, Vietnam
- 🎓 **Expected Graduation:** 2027 · **GPA:** 3.41 / 4.0
- 🌱 **Currently exploring:** event-driven architecture, semantic search, AI integration

---

## 🛠️ Tech Stack & Skills

<table>
<tr>
<td valign="top" width="50%">

**Languages & Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-EB5424?style=flat-square&logo=auth0&logoColor=white)

</td>
<td valign="top" width="50%">

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

</td>
</tr>
<tr>
<td valign="top">

**AI & Async**

![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![QStash](https://img.shields.io/badge/Upstash_QStash-00E9A3?style=flat-square&logo=upstash&logoColor=black)
![Django Channels](https://img.shields.io/badge/Django_Channels-092E20?style=flat-square&logo=django&logoColor=white)

</td>
<td valign="top">

**Testing & Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

</td>
</tr>
</table>

**Also used:** Next.js · React · React Native (Expo) · Tailwind CSS · Vitest

---

## 📂 Featured Projects

### 💼 [Semantic Job Platform](https://github.com/trangok2005/Semantic-Job-Platform)
A full-stack job portal with AI-powered CV and job matching.

- **Stack:** Django REST Framework · PostgreSQL + pgvector · Next.js · Gemini API · Upstash QStash
- Designed the backend with a **service–selector–view** pattern to separate business logic, data queries, and the HTTP layer.
- Used Gemini to extract structured data from CVs and job descriptions and generate embeddings; built a **Match Score** that blends vector similarity, skills, experience, and education with configurable weights.
- Implemented **semantic job search** on pgvector with a keyword-search fallback; modeled the application workflow as a **state machine** that sends emails on status changes.
- Moved parsing, embedding, matching, and email sending to **background jobs** (QStash) with authenticated callbacks; added JWT and Google OAuth.
- Wrote unit, API, and integration tests and automated them in **GitHub Actions CI**.
- 🔗 [Live demo](https://it-job-portal-xi.vercel.app) · [Source code](https://github.com/trangok2005/Semantic-Job-Platform)

### 🥟 [Hoành Thánh Counter](https://github.com/trangok2005/hoanh-thanh-counter) · *in real use*
A mobile-first web app I built for my **part-time job** to close out each sales shift: count items sold, enter revenue by payment channel, record expenses and cancellations, generate a standard report text to send via Zalo, save the shift to the cloud, and view a full-day summary. Used by 11 staff.

- **Stack:** Next.js 16 · React 19 · TypeScript (strict) · Supabase (PostgreSQL, RLS, RPC) · Zustand · Tailwind CSS 4 · Vercel
- **Auth & access control:** Google OAuth (PKCE) with an email allowlist checked through a database RPC; Row Level Security separates owner and member permissions on every table.
- **Data integrity:** shift reports are saved through an RPC with **optimistic concurrency** (versioning) and a conflict dialog; on network failure the draft stays on the device and the UI clearly says it is *not* saved yet.
- **AI order scanning:** photo of an order → server route validates the image (magic bytes, size limit) → vision model extracts items → user reviews and applies. Per-user **daily quota** enforced by atomic RPCs and only consumed after a successful parse; API key stays server-side.
- **Clean architecture:** business logic (calculation, aggregation, report formatting, close-shift validation) lives in a pure TypeScript domain layer, covered by Vitest.
- 🔒 The live app is **invite-only** (Google sign-in with a staff allowlist), so it cannot be opened without an invited account. Happy to walk through it live.
- 🔗 [Live app](https://hoanh-thanh-counter.vercel.app/) · [Source code](https://github.com/trangok2005/hoanh-thanh-counter)

### 🛡️ [AI Code Reviewer](https://github.com/kimnganvvv/Toolit_AI-Code-Reviewer) · *Team project*
A Python code-review tool that combines static analysis (**Bandit**, **Ruff**, custom AST detectors) with an LLM to find, verify and suggest fixes for bugs and security issues. It ships as a FastAPI backend, a web UI and a Chrome extension. **My part: the benchmark suite and the Chrome extension.**

- **Stack (my part):** JavaScript · Chrome Extension (Manifest V3) · Playwright · Python · pytest
- **Chrome extension:** built without a bundler on Manifest V3. Review selected code from a right-click menu or a side panel, load the full file when viewing a GitHub file page, pick the review mode, cancel in-flight requests and handle timeouts. Covered by Playwright UI tests.
- **Benchmark:** 30 labeled Python samples (security, bug, quality, clean, prompt-injection) run against the live API in all five review modes. One-to-one matching with line tolerance reports **precision, recall, F1** and the **false-positive rate** on clean files; prompt-injection handling is scored separately. Generates summary JSON and charts, and flags runs that fail because of API or LLM errors as invalid.
- **How the tool works (team):** a three-layer pipeline where static tools find candidates, an LLM filters them, and a last layer looks for a few bug classes the tools miss, with guardrails that validate line numbers, evidence and suggested patches.
- 🔗 [Source code](https://github.com/kimnganvvv/Toolit_AI-Code-Reviewer)

---

## 🎓 Education

**Ho Chi Minh City Open University** · B.Sc. Information Technology · 2023 – 2027
Strong foundation in OOP, data structures and algorithms, and databases.

---

## 📫 Contact

I am open to **Software Engineer internship** opportunities (backend-focused, full-stack capable). Feel free to reach out.

📧 **trangok005@gmail.com**