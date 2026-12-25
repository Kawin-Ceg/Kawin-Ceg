<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1020,100:6d28d9&height=170&section=header&text=GET%20%2Fkawin&fontSize=52&fontColor=ffffff&fontAlignY=40&desc=Backend%20%26%20ML%20%C2%B7%20CEG%2C%20Anna%20University&descAlignY=62&descSize=17" width="100%"/>

**Backend & ML-focused developer. I like building things end to end: API, database, model, UI, and making sure they actually work.**

<a href="https://www.linkedin.com/in/kawin-an/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="https://leetcode.com/u/Kawin_code_catalyst/"><img src="https://img.shields.io/badge/LeetCode-550%2B-FFA116?style=flat-square&logo=leetcode&logoColor=black"/></a>
<img src="https://img.shields.io/badge/NatWest-Incoming%20SDE%20Intern%202027-42145F?style=flat-square"/>
<!-- Add once live: <a href="PORTFOLIO_URL"><img src="https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white"/></a> -->

</div>

---

## API Reference &nbsp;`v2027.1`

> **Base URL:** `github.com/Kawin-Ceg` &nbsp;·&nbsp; **Auth:** none required &nbsp;·&nbsp; **Status:** `200 OK`
> Scroll down to call each endpoint, or jump straight to one:

| Method | Endpoint | Returns |
|:--:|:--|:--|
| ![GET](https://img.shields.io/badge/GET-22c55e?style=flat-square) | [`/me`](#get-me) | Who I am |
| ![GET](https://img.shields.io/badge/GET-22c55e?style=flat-square) | [`/projects`](#get-projects) | What I've built |
| ![GET](https://img.shields.io/badge/GET-22c55e?style=flat-square) | [`/experience`](#get-experience) | Where I've worked and led |
| ![GET](https://img.shields.io/badge/GET-22c55e?style=flat-square) | [`/stack`](#get-stack) | What I build with |
| ![GET](https://img.shields.io/badge/GET-22c55e?style=flat-square) | [`/certifications`](#get-certifications) | Proof I finished the courses |
| ![POST](https://img.shields.io/badge/POST-f59e0b?style=flat-square) | [`/contact`](#post-contact) | Talk to me |

---

### GET /me

```json
{
  "name": "Kawin A N",
  "education": "B.Tech Information Technology, College of Engineering Guindy (Anna University), 2027",
  "cgpa": 9.37,
  "next": "SDE Intern @ NatWest, Summer 2027",
  "focus": ["backend engineering", "applied ML"],
  "leetcode_solved": "550+",
  "leadership": "Senior Coordinator, ACM Student Chapter CEG",
  "currently": "going deeper into system design and ML systems"
}
```

---

### GET /projects

<details open>
<summary><b>🏥 HealthNexus</b> &nbsp;·&nbsp; two-tier AI healthcare intelligence platform (team of 3)</summary>

<br/>

**Stack:** FastAPI · SQLAlchemy · PostgreSQL + PostGIS · React (Vite) · Gemini 2.5 Flash

- **Tier 1, personal:** Isolation Forest flags unusual patterns in an individual's health data.
- **Tier 2, community:** DBSCAN spots disease clusters across a region, backed by PostGIS.
- **SQL-grounded RAG chatbot** that answers from the user's own records instead of making things up.
- **Backend depth:** 124-table PostgreSQL schema, four-role RBAC (user, pending PHC, PHC worker, admin), JWT auth with rotating refresh tokens in httpOnly cookies, HMAC-SHA256 OTP verification, and an identity-verification flow for PHC workers.

</details>

<details>
<summary><b>⚖️ NyayaNet</b> &nbsp;·&nbsp; AI-powered legal platform, built for Technovation (team of 6)</summary>

<br/>

**Stack:** React · FastAPI

- Built the full-stack modules: JWT authentication, a case management dashboard, and **NyayaNet GPT**, a legal Q&A interface for Indian law.
- Scraped and preprocessed Indian legal statutes, then fine-tuned a language model to power the Q&A engine.
- Presented the architecture and AI pipeline to an industry jury at **Technovation**.

</details>

<details>
<summary><b>🎮 PlayWise 2.0</b> &nbsp;·&nbsp; gaming habit tracker with burnout-risk prediction</summary>

<br/>

**Stack:** FastAPI · PostgreSQL · XGBoost · SHAP · React · Chrome Extension (MV3)

A browser extension auto-logs play sessions across 45+ gaming sites. An XGBoost classifier estimates burnout risk, and SHAP explains each prediction. A chat assistant answers questions over the user's own data (SQL retrieval + Gemini, streamed over SSE).

</details>

<details>
<summary><b>💰 FinMate</b> &nbsp;·&nbsp; personal finance app</summary>

<br/>

**Stack:** React · FastAPI · SQLAlchemy · PostgreSQL

TF-IDF + XGBoost transaction categorization, rule-based anomaly detection (z-score, IQR, baseline deviation), budgeting and forecasting, JWT + OTP auth. Chat assistant "MATE" queries the user's transactions via SQL retrieval.

</details>

---

### GET /experience

**Senior Coordinator, Competitive Programming Wing** · ACM Student Chapter, CEG · `Jun 2026 → present`
- Led the second edition of **Prodigy** as **MindRush**, an auction-based challenge covering physics, chemistry and mathematics, for **250+ school students**.

**Junior Coordinator, Competitive Programming Wing** · ACM Student Chapter, CEG · `Aug 2025 → Jun 2026`
- **Prodigy:** designed **Synapse**, an auction-based challenge covering physics, chemistry and mathematics, played by **500+ school students**.
- **CodeX:** problem setting, test case validation and automated contest operations for a national-level contest with **250+ participants**.
- **CodHer:** coordinated a 24-hour women-centric hackathon with **500+ teams**; mentored participants and organised the presentation reviews.

**Project Developer** · CEG Tech Forum · `Dec 2025 → Mar 2026`
- Selected for the national-level **Technovation** event to build NyayaNet (see `/projects`).

**Software Development Intern** · Anna Oasis
- Worked on a live Android app on the Play Store, used by Anna University students and wardens.

---

### GET /stack

<p>
<img src="https://skillicons.dev/icons?i=cpp,python,java,ts,react,fastapi,nodejs,postgres,docker,aws,git&theme=dark" />
</p>

<sub>Also: scikit-learn · XGBoost · SHAP · Pandas · SQLAlchemy · PostGIS</sub>

---

### GET /certifications

- **NPTEL Data Mining, Elite** (91%, top 5% of ~2,769 participants)
- **IBM Data Science Professional Certificate** (Coursera)

---

### POST /contact

```http
POST /contact
Content-Type: application/json

{
  "from": "you",
  "about": "backend + ML, hackathon teams, or a good conversation"
}
```

```json
{
  "status": 202,
  "message": "Accepted. Find me on LinkedIn.",
  "linkedin": "https://www.linkedin.com/in/kawin-an/",
  "leetcode": "https://leetcode.com/u/Kawin_code_catalyst/"
}
```

---

<div align="center">

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Kawin-Ceg&layout=compact&theme=transparent&hide_border=true&title_color=A78BFA&text_color=9CA3AF&langs_count=6" height="150"/>

<sub>Returns 200 OK even on Mondays.</sub>

</div>
