```text
> boot sequence initiated
> signal detected :: kawin_a_n

██╗  ██╗ █████╗ ██╗    ██╗██╗███╗   ██╗     █████╗     ███╗   ██╗
██║ ██╔╝██╔══██╗██║    ██║██║████╗  ██║    ██╔══██╗    ████╗  ██║
█████╔╝ ███████║██║ █╗ ██║██║██╔██╗ ██║    ███████║    ██╔██╗ ██║
██╔═██╗ ██╔══██║██║███╗██║██║██║╚██╗██║    ██╔══██║    ██║╚██╗██║
██║  ██╗██║  ██║╚███╔███╔╝██║██║ ╚████║    ██║  ██║    ██║ ╚████║
╚═╝  ╚═╝╚═╝  ╚═╝ ╚══╝╚══╝ ╚═╝╚═╝  ╚═══╝    ╚═╝  ╚═╝    ╚═╝  ╚═══╝


  backend systems  /  applied ML  /  class of 2027

> status: building_
```

<div align="center">

<br/>

<a href="#about"><code>about</code></a> &nbsp;/&nbsp;
<a href="#projects"><code>projects</code></a> &nbsp;/&nbsp;
<a href="#events"><code>events</code></a> &nbsp;/&nbsp;
<a href="#stack"><code>stack</code></a> &nbsp;/&nbsp;
<a href="#contact"><code>contact</code></a>

<br/><br/>

<a href="https://www.linkedin.com/in/kawin-an/"><img src="https://img.shields.io/badge/LinkedIn-0b0f0d?style=flat-square&logo=linkedin&logoColor=7dffb2&labelColor=0b0f0d"/></a>
<a href="https://leetcode.com/u/Kawin_code_catalyst/"><img src="https://img.shields.io/badge/LeetCode-550%2B%20solved-0b0f0d?style=flat-square&logo=leetcode&logoColor=7dffb2&labelColor=0b0f0d"/></a>
<img src="https://img.shields.io/badge/NatWest-SDE%20Intern%202027-0b0f0d?style=flat-square&labelColor=0b0f0d&color=0b0f0d"/>

</div>

<br/>

## about

I build backend systems and the ML that runs inside them.

- B.Tech IT at **College of Engineering, Guindy**, class of 2027
- Joining **NatWest** as an SDE Intern in Summer 2027
- Senior Coordinator, Competitive Programming wing, **ACM Student Chapter CEG**
- Currently going deeper into system design and ML systems

<sub>Everything below opens on click.</sub>

---

## projects

<details>
<summary><b><code>$ open healthnexus</code></b> &nbsp; two-tier AI healthcare platform</summary>

<br/>

Health data exists at two scales: one person's body, and a community's spread of disease. HealthNexus handles both on one platform. Team of three.

- **Tier 1, personal:** Isolation Forest flags unusual patterns in an individual's health data.
- **Tier 2, community:** DBSCAN finds disease clusters across a region, backed by PostGIS.
- **Assistant:** SQL-grounded RAG. It retrieves real rows from the user's own records before Gemini answers.
- **Backend:** 124-table PostgreSQL schema, four-role RBAC, JWT with rotating refresh tokens in httpOnly cookies, HMAC-SHA256 OTP verification, identity verification for PHC workers.

**Why these choices**
- *Isolation Forest:* there are no labelled anomalies per user, so an unsupervised method fits.
- *DBSCAN:* clusters are spatial and irregular, so no preset cluster count and noise points stay noise.
- *Rotating refresh tokens:* a stolen token stops working after the next rotation.

`FastAPI` `SQLAlchemy` `PostgreSQL + PostGIS` `React (Vite)` `Gemini 2.5 Flash`

</details>

<details>
<summary><b><code>$ open nyayanet</code></b> &nbsp; legal platform, built for Technovation</summary>

<br/>

Team of six, national-level event. I built the JWT authentication, the case management dashboard, and **NyayaNet GPT**, a legal Q&A interface for Indian law. I scraped and preprocessed Indian legal statutes and fine-tuned a language model to power the Q&A engine, then presented the architecture and AI pipeline to an industry jury.

`React` `FastAPI`

</details>

<details>
<summary><b><code>$ open playwise</code></b> &nbsp; gaming habit tracker with burnout-risk prediction</summary>

<br/>

A Chrome extension (MV3) logs play sessions across 45+ gaming sites. An XGBoost classifier estimates burnout risk and SHAP explains each prediction. A chat assistant answers questions over the user's own data, using SQL retrieval and Gemini streamed over SSE.

`FastAPI` `PostgreSQL` `XGBoost` `SHAP` `React`

</details>

<details>
<summary><b><code>$ open finmate</code></b> &nbsp; personal finance app</summary>

<br/>

TF-IDF and XGBoost transaction categorization, rule-based anomaly detection (z-score, IQR, baseline deviation), budgeting and forecasting, JWT and OTP auth. The assistant, "MATE", answers from the user's transactions through SQL retrieval.

`React` `FastAPI` `SQLAlchemy` `PostgreSQL`

</details>

---

## events

<details>
<summary><b><code>$ cat events.log</code></b> &nbsp; what I've run at ACM CEG</summary>

<br/>

| Event | What I did | Scale |
|:--|:--|:--|
| **MindRush** (Prodigy, 2nd edition) | Led it | 250+ school students |
| **Synapse** (Prodigy) | Designed an auction-based challenge across physics, chemistry and mathematics | 500+ school students |
| **CodeX** | Problem setting, test validation, automated contest operations | 250+ participants, national level |
| **CodHer** | Coordinated a 24-hour women-centric hackathon, mentored teams | 500+ teams |

</details>

---

## stack

![Python](https://img.shields.io/badge/Python-0b0f0d?style=flat-square&logo=python&logoColor=7dffb2&labelColor=0b0f0d)
![Java](https://img.shields.io/badge/Java-0b0f0d?style=flat-square&logo=openjdk&logoColor=7dffb2&labelColor=0b0f0d)
![C++](https://img.shields.io/badge/C++-0b0f0d?style=flat-square&logo=cplusplus&logoColor=7dffb2&labelColor=0b0f0d)
![TypeScript](https://img.shields.io/badge/TypeScript-0b0f0d?style=flat-square&logo=typescript&logoColor=7dffb2&labelColor=0b0f0d)
![FastAPI](https://img.shields.io/badge/FastAPI-0b0f0d?style=flat-square&logo=fastapi&logoColor=7dffb2&labelColor=0b0f0d)
![Node.js](https://img.shields.io/badge/Node.js-0b0f0d?style=flat-square&logo=nodedotjs&logoColor=7dffb2&labelColor=0b0f0d)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0b0f0d?style=flat-square&logo=postgresql&logoColor=7dffb2&labelColor=0b0f0d)
![React](https://img.shields.io/badge/React-0b0f0d?style=flat-square&logo=react&logoColor=7dffb2&labelColor=0b0f0d)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0b0f0d?style=flat-square&logo=scikitlearn&logoColor=7dffb2&labelColor=0b0f0d)
![Docker](https://img.shields.io/badge/Docker-0b0f0d?style=flat-square&logo=docker&logoColor=7dffb2&labelColor=0b0f0d)
![Git](https://img.shields.io/badge/Git-0b0f0d?style=flat-square&logo=git&logoColor=7dffb2&labelColor=0b0f0d)

<sub>Also: XGBoost, SHAP, Pandas, SQLAlchemy, PostGIS.</sub>

**Certifications:** NPTEL Data Mining, Elite (91%, top 5% of about 2,769) &nbsp;·&nbsp; IBM Data Science Professional Certificate

---

## contact

<details>
<summary><b><code>$ ping kawin</code></b></summary>

<br/>

Open to backend and applied ML conversations, hackathon teams, and good technical discussion.

- [LinkedIn](https://www.linkedin.com/in/kawin-an/)
- [LeetCode](https://leetcode.com/u/Kawin_code_catalyst/)

</details>

<br/>

<div align="center"><sub>end of transmission.</sub></div>
