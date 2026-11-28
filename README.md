# 👋 Hi there, I'm Tran Van Trang!

<div align="center">

**Backend Developer Intern candidate** · Python · Django REST Framework · PostgreSQL

[![Email](https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:trangok005@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/)
[![portfolio](https://img.shields.io/badge/portfolio-111827?style=for-the-badge&logo=workplace&logoColor=white)](https://it-job-portal-xi.vercel.app)

</div>

---

## 🚀 About Me

I am a **fourth-year Information Technology student** at **Ho Chi Minh City Open University**, aiming for a career in **Backend Development**. I build REST APIs with role-based access control, asynchronous processing, and AI integration, and I like shipping things that real people actually use. I am looking for a **Backend Developer internship** where I can learn professional software development processes and contribute to real-world products.

- 📍 **Location:** Ho Chi Minh City, Vietnam
- 🎓 **Expected Graduation:** 2027 · **GPA:** 3.42 / 4.0
- 🌱 **Currently exploring:** event-driven architecture, semantic search, AI integration

---

## 🛠️ Tech Stack & Skills

<table>
<tr>
<td valign="top" width="50%">

**Language & Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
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

</td>
</tr>
</table>

**Also used:** TypeScript · Next.js · React · React Native (Expo) · Tailwind CSS · Vitest

---

## 📂 Featured Projects

### 🥟 [Hoành Thánh Counter](https://github.com/trangok2005/[ten-repo-hoanh-thanh]) · *in real use*
A mobile-first web app I built for my **part-time job** to close out each sales shift: count items sold, enter revenue by payment channel, record expenses and cancellations, generate a standard report text to send via Zalo, save the shift to the cloud, and view a full-day summary. Used by **[số người] staff** to close **[số] shifts** so far.

- **Stack:** Next.js 16 · React 19 · TypeScript (strict) · Supabase (PostgreSQL, RLS, RPC) · Zustand · Tailwind CSS 4 · Vercel
- **Auth & access control:** Google OAuth (PKCE) with an email allowlist checked through a database RPC; Row Level Security separates owner and member permissions on every table.
- **Data integrity:** shift reports are saved through an RPC with **optimistic concurrency** (versioning) and a conflict dialog; on network failure the draft stays on the device and the UI clearly says it is *not* saved yet.
- **AI order scanning:** photo of an order → server route validates the image (magic bytes, size limit) → vision model extracts items → user reviews and applies. Per-user **daily quota** enforced by atomic RPCs and only consumed after a successful parse; API key stays server-side.
- **Clean architecture:** business logic (calculation, aggregation, report formatting, close-shift validation) lives in a pure TypeScript domain layer, covered by Vitest.
- 🔗 [Live app]([link-demo-neu-co]) · [Source code](https://github.com/trangok2005/[ten-repo-hoanh-thanh])

### 💼 [Semantic Job Platform](https://github.com/trangok2005/Semantic-Job-Platform)
A full-stack job portal with AI-powered CV and job matching.

- **Stack:** Django REST Framework · PostgreSQL + pgvector · Next.js · Gemini API · Upstash QStash
- Designed the backend with a **service–selector–view** pattern to separate business logic, data queries, and the HTTP layer.
- Used Gemini to extract structured data from CVs and job descriptions and generate embeddings; built a **Match Score** that blends vector similarity, skills, experience, and education with configurable weights.
- Implemented **semantic job search** on pgvector with a keyword-search fallback; modeled the application workflow as a **state machine** that sends emails on status changes.
- Moved parsing, embedding, matching, and email sending to **background jobs** (QStash) with authenticated callbacks; added JWT and Google OAuth.
- Wrote unit, API, and integration tests and automated them in **GitHub Actions CI**.
- 🔗 [Live demo](https://it-job-portal-xi.vercel.app) · [Source code](https://github.com/trangok2005/Semantic-Job-Platform)

### 🎓 [Learning Management System](https://github.com/trangok2005/lms) · *Team Leader (team of 2)*
Backend for an online learning platform with a React Native (Expo) mobile app.

- **Stack:** Django REST Framework · MySQL · Django Channels · React Native
- Built **RBAC for 3 roles** (Admin, Teacher, Student) covering courses, materials, tests, payments, enrollment, and forums.
- Delivered **real-time notifications** with Django Channels; applied AI to analyze test results and suggest personalized learning paths.
- Documented APIs with Swagger and coordinated team progress through GitHub.
- 🔗 [Source code](https://github.com/trangok2005/lms)

---

## 🎓 Education

**Ho Chi Minh City Open University** · B.Sc. Information Technology · 2023 – 2027
Strong foundation in OOP, data structures and algorithms, and databases.

---

## 📫 Contact

I am open to **Backend Developer internship** opportunities. Feel free to reach out.

📧 **trangok005@gmail.com** · 💼 [LinkedIn](https://linkedin.com/in/[linkedin-cua-ban])
