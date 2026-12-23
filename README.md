<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero-dark.svg" width="100%" alt="Tarlan Baimyrza, AI / ML engineer in Astana. A message with an invoice is read by a model, calculated by code and becomes a structured record.">
</picture>

I'm a co-founder of [NEXCEL Solutions](https://nexcel.kz), where I handle the technical side of client projects, and a third-year Computer Science student at Astana IT University (GPA 3.65 / 4.0).

**I'm available for AI / ML and data engineering roles, and open to project collaborations with companies and teams.**

<p>
  <a href="https://www.linkedin.com/in/tarlan-baimyrza"><img src="assets/badge-linkedin.svg" alt="LinkedIn" height="34"></a>
  <a href="https://t.me/Baimyrzat"><img src="assets/badge-telegram.svg" alt="Telegram" height="34"></a>
  <a href="mailto:tarlan.b06@gmail.com"><img src="assets/badge-email.svg" alt="Email" height="34"></a>
  <a href="https://nexcel.kz"><img src="assets/badge-website.svg" alt="nexcel.kz" height="34"></a>
  <a href="https://doi.org/10.5281/zenodo.24141910"><img src="assets/badge-paper.svg" alt="Published paper" height="34"></a>
</p>

- **Now:** launching a WhatsApp expense bot for a client and running NEXCEL's automation servers
- **Focus:** LLM agents, document automation, data pipelines, applied machine learning
- **Languages:** Kazakh (native), Russian (fluent), English (B2)
- **Based in:** Astana, Kazakhstan

## Highlights

- **3rd place at Claude Code Build Day** in Astana, Delight track. [First Anthropic hackathon in Central Asia](https://timesca.com/anthropic-ai-hackathon-central-asia/), 1,500+ applications, 200+ participants
- **1st in my cohort by GPA** at Astana IT University, member of the Top 100 AITU Students program, studying on a state educational grant
- **Published conference paper** on [graph-assisted retrieval-augmented generation](https://doi.org/10.5281/zenodo.24141910) (CASJ-2026)
- **AI tools in client work**: a WhatsApp bot that turns invoices and receipts into records, and a pipeline with 117,000+ public budget observations
- **My own server setup**: Oracle Cloud VM, Docker, PostgreSQL, daily backups, monitoring and releases with rollback
- **HackAlem AI 2026**, energy track: built an AI agent that forecasts wind farm output at the largest agentic AI hackathon, [Guinness World Records title](https://www.guinnessworldrecords.com/world-records/778051-most-participants-in-an-agentic-ai-hackathon), 2,415 participants
- **2nd place in Engineering** at INSPO 2023, International Science Project Olympiad

## Featured projects

In most of my projects the model reads messy input and the code does the calculations and checks.

| Project | The model | The code | What came out |
|---|---|---|---|
| **WhatsApp Expense Bot**<br>client project, private | Reads purchase messages, invoices and receipt photos in Russian and Kazakh | Checks units, prices and totals, removes duplicates, writes to Google Sheets<br><sub>Python, Gemini, n8n, PostgreSQL, Docker</sub> | Right decision (record, ask or skip) in 45 of 45 and 45 of 48 cases on two test sets |
| **[GridAgent-Wind](https://github.com/Tarlan2006/GridAgent-Wind)**<br>HackAlem AI | Picks a tool and explains the forecast | LightGBM pipeline on ECMWF weather and turbine data, with physical limits<br><sub>Python, LightGBM, FastAPI, OpenAI</sub> | Hourly wind farm forecast for the next 24–48 hours |
| **[Cashier Guard](https://github.com/Tarlan2006/cashier-guard)**<br>ForteBank Datathon'26, team | RT-DETR and SigLIP find people and objects in cashier video | Builds tracks, roles and a timeline on a plain CPU<br><sub>Python, ONNX Runtime, FastAPI, Docker</sub> | Cashier candidate found in 39 of 40 videos. Violation rules are not enabled yet |
| **[AIdos](https://github.com/Tarlan2006/westcoded-business-cup)**<br>Business Cup 2.0 | Answers children's questions in Kazakh and English, behind safety limits | Runs the games, timer and progress<br><sub>React, TypeScript, Cloudflare Workers, Groq</sub> | [aidos.nexcel.kz](https://aidos.nexcel.kz) |
| **[Energy Imbalance Agent](https://github.com/Tarlan2006/energy-imbalance-agent)** | Chooses tools and explains deviations | Tests for bias, estimates imbalance cost, simulates a battery<br><sub>Python, smolagents, Gradio, pytest</sub> | Working prototype on synthetic data |
| **[Photo for Documents](https://github.com/Tarlan2006/photo-nexcel)** | Finds the face in a selfie | Crops to ID card or Green Card rules, all in the browser<br><sub>React, MediaPipe, Vite, Cloudflare Pages</sub> | [photo.nexcel.kz](https://photo.nexcel.kz) |

## Infrastructure

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/servers-light.svg">
  <img src="assets/servers-dark.svg" width="100%" alt="WhatsApp messages reach a Linux gateway, travel over Tailscale to an Oracle Cloud VM with n8n, a control panel, Python services and PostgreSQL, and results go to Google Sheets. Panel releases are built, health-checked and rolled back on failure.">
</picture>

I set up and maintain these servers myself. Database dumps run daily, archives are encrypted, and a script tests restoring them into a temporary database. Host metrics are collected every minute, and a status email arrives once a day.

## Experience

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/timeline-light.svg">
  <img src="assets/timeline-dark.svg" width="100%" alt="Timeline from September 2024 to December 2026 with study, work at Beyim, Yandex, NEXCEL Solutions and SHAI Pro, and results.">
</picture>

- **NEXCEL Solutions**, co-founder and developer, since February 2026. AI bots, data pipelines, document automation and web services for business clients. Examples: a bot that collects running events from 5+ sources, protocol generation for a meter calibration lab, and [nexcel.kz](https://nexcel.kz). I also run a 10-week Scrum program for 8 dual-education students.
- **SHAI Pro**, ML/AI engineer in a dual education program, September to November 2026. Mobile app under NDA.
- **Yandex**, data assessor, August 2025 to July 2026. Search relevance rating and data labeling.
- **Beyim**, math content specialist, April to August 2025. Learning materials in Kazakh, Russian and English.

## Education

- **Astana IT University**, BSc in Computer Science, Big Data Analysis track, 2024–2027. GPA 3.65 / 4.0, 1st in the cohort, state educational grant. Mentor at the SIAM Club: discrete mathematics, calculus and machine learning for younger students
- **Nazarbayev Intellectual School**, 2018–2024

## Hackathons

| Hackathon | What I did | Result |
|---|---|---|
| **Claude Code Build Day**, Dec 2026 | Travel guide to Kazakhstan. I built the guide character, his knowledge base and the engine that answers questions offline in three languages | **3rd place**, Delight track |
| **Business Cup 2.0**, Nov 2026 | [AIdos](https://github.com/Tarlan2006/westcoded-business-cup), voice-led learning games for children | [Live product](https://aidos.nexcel.kz) |
| **ForteBank Datathon'26**, Oct 2026 | [Cashier Guard](https://github.com/Tarlan2006/cashier-guard), local video analysis on a CPU | Participant |
| **HackAlem AI**, Sep 2026 | [GridAgent-Wind](https://github.com/Tarlan2006/GridAgent-Wind), wind power forecast with an LLM agent | Energy track, 2,415 participants, Guinness World Records title |
| **Astana Social Impact Hackathon**, Dec 2024 | Social entrepreneurship project | **Nomination** |
| **Decentrathon 2.0**, Oct 2024 | Telegram bot with learning materials | **Top 50** |
| **AIESEC × Higgsfield Case Championship** | Business case | **Top 20** |

## Research

**[Evidence Completeness and Answer Quality in Graph-Assisted Retrieval-Augmented Generation](https://doi.org/10.5281/zenodo.24141910)**<br>
CASJ-2026 conference proceedings, pp. 12–20, one of four co-authors. We compared three retrieval methods on 200 multi-hop questions with a local 7B model. Graph retrieval found complete evidence more often than dense retrieval (71% against 67%), but the gain in answer quality was not statistically resolved.

**Predicting meropenem resistance in *K. pneumoniae* from resistance genes**<br>
University project, team of three. Four models on 688 isolates, ROC-AUC from 0.943 to 0.966.

## Data projects

| Project | Result | Built with |
|---|---|---|
| **Budget Bulletin Pipeline**<br>client project, private | 14 tables of Kazakhstan's public budget bulletins since 2015 in one database: 142 releases, 117,000+ observations | Python, PostgreSQL, pytest |
| **[Personal Finance Tracker](https://github.com/Tarlan2006/personal-finance-tracker-pwa)** | Imports Kaspi, Halyk and Freedom statements without duplicates. [Open the app](https://qarjy.tarlan-b06.workers.dev) | React, TypeScript, Cloudflare D1 |
| **[Vacancy Digest Bot](https://github.com/Tarlan2006/Telegram_bot_for_vacancy)** | One filtered job digest a day from Telegram channels | Python, Telethon, Llama 3.3 |
| **[Student Performance](https://github.com/Tarlan2006/student-performance-ml)** | Plain linear regression (R² 0.893) beat tuned gradient boosting (R² 0.884) | scikit-learn |

<details>
<summary>Earlier SQL projects and other client work</summary>
<br>

- **[Customer Retention](https://github.com/Tarlan2006/customer-retention-cohort-sql)** and **[E-commerce Sales](https://github.com/Tarlan2006/ecommerce-sql-project)**: cohort, revenue and category analysis of the Olist dataset in PostgreSQL
- **[HR Workforce Analytics](https://github.com/Tarlan2006/HR-Workforce-Analytics-SQL-)**: salaries and turnover of 311 employees in 6 departments
- **Running Events Bot** (client, private): collects running events, drafts posts with an LLM, waits for admin approval
- **Meter Calibration Protocols** (client, private): a web form that fills protocols, exports DOCX and PDF and emails them

</details>

## Tech stack

<p align="center">
  <img src="assets/stack.svg" width="578" alt="Python, TypeScript, JavaScript, PostgreSQL, scikit-learn, pandas, Gemini, FastAPI, Docker, Linux, n8n, Cloudflare, React, Next.js, Supabase, Git">
</p>

| Area | Tools |
|---|---|
| **Languages** | Python, SQL, TypeScript, JavaScript, Java (basics) |
| **AI and ML** | Gemini, OpenAI, Groq, tool calling, smolagents, evaluation sets, scikit-learn, LightGBM, ONNX Runtime |
| **Data** | PostgreSQL, Supabase, pandas, NumPy, Power BI, ETL pipelines |
| **Servers** | Linux, Docker Compose, systemd, n8n, Cloudflare, Tailscale, Railway |
| **Web and bots** | FastAPI, React, Next.js, Tailwind CSS, aiogram, Telethon, Google Apps Script |

## Certifications

| Area | Courses |
|---|---|
| **Data and ML** | IBM: Machine Learning with Apache Spark, ETL with Airflow and Kafka, Relational Database Administration, Python |
| **Security and networks** | Cisco: Network Security, Linux Essentials, IT Essentials. ISC2: Access Control. Edureka: Penetration Testing and Vulnerability Scanning |
| **AI ethics** | Northeastern University: Ethics and AI |

## Contact

Have a project or a role in mind? Write to [tarlan.b06@gmail.com](mailto:tarlan.b06@gmail.com) or message me on [Telegram](https://t.me/Baimyrzat).
