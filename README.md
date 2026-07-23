<div align="center">

![Banner](assets/AI_Job_Analysis.png)

# 💼 LinkedIn AI Job Finder & Smart Job Tracker

### 🚀 AI-Powered Job Search Automation using n8n

Automatically discover, analyze, score, store, and get notified about relevant job opportunities — no manual scrolling, no repeat searching, no copy-pasted applications.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/AI-OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

</div>

---

# 📌 Overview

**LinkedIn AI Job Finder & Smart Job Tracker** is an end-to-end automation built with **n8n**, split into three chained workflows that search for job postings, analyze each one with AI, score it against your skills, store everything in a database, and notify you the moment a strong match appears.

---

# ✨ Features

## 🔍 Smart Job Search
- Multi-keyword and multi-location search
- Employment type filter — Full Time / Contract / Remote
- Experience level filter — Entry / Mid / Senior
- Duplicate detection across runs

## 🤖 AI Job Analysis
- AI-generated job summary
- Required skills extraction
- Skill-gap detection (missing skills vs. your profile)
- Match score (0–100%) and priority ranking

## 📂 Database Support
- Airtable
- PostgreSQL

## 🔔 Notifications
- Gmail (styled HTML digest)
- Telegram
- WhatsApp (Meta Cloud API)

---

# ⚙ Workflow

![Workflow](docs/Workflow.png)

---

# 🏗 Architecture

![Architecture](docs/Architecture.png)

This project is split into **three independently importable n8n workflows**, chained together with n8n's **Execute Workflow** node:

1. **LinkedIn Job Search** — trigger, preferences, search, normalize, dedupe
2. **AI Job Analysis** — AI summary, skill matching, match score, categorization
3. **Notification Workflow** — Airtable/PostgreSQL storage, AI digest, Telegram/Gmail/WhatsApp notifications

Splitting this way lets each stage run, scale, and be debugged independently, and makes it easy to swap out or reuse a single stage (e.g. point a different trigger at "AI Job Analysis" directly).

---

# 🛠 Tech Stack

| Category | Technology |
|-----------|------------|
| Automation | n8n |
| AI | OpenAI |
| Backend Logic | JavaScript (Code nodes) |
| APIs | REST API |
| Database | PostgreSQL |
| Cloud Base | Airtable |
| Notifications | Gmail API |
| Messaging | Telegram Bot API |
| Messaging | WhatsApp Cloud API |
| Version Control | Git |

---

# 📂 Folder Structure

```
LinkedIn-AI-Job-Finder
│
├── workflows
│   ├── LinkedIn Job Search.json
│   ├── AI Job Analysis.json
│   ├── Notification Workflow.json
│
├── docs
│   ├── SETUP.md
│   ├── Architecture.png
│   ├── Workflow.png
│
├── assets
│   ├── Banner.png
│   ├── Dashboard.png
│
├── README.md
│
└── LICENSE
```

---

# 🚀 Workflow Capabilities

✅ AI Job Finder — ✅ Skill Matching & Match Score — ✅ Duplicate Detection
✅ AI Job Summary — ✅ Real-time Notifications — ✅ Airtable Integration
✅ PostgreSQL Storage — ✅ Retry & Error-Workflow Handling — ✅ Modular 3-workflow architecture

---

# 📈 Use Cases

AI/Automation Engineers · Software Developers · Freelancers · Students · Remote Job Seekers · Recruiters · Career Consultants

---

# 📖 Setup Guide

Full step-by-step setup (installing n8n, importing all three workflows, wiring the Execute Workflow handoffs, configuring every credential, and activating the schedule) lives in **[docs/SETUP.md](docs/SETUP.md)**.

Quick start:

1. Install n8n (Cloud, `npx n8n`, or Docker).
2. Import all three files from `workflows/` — **LinkedIn Job Search**, **AI Job Analysis**, **Notification Workflow**.
3. In each workflow's **"Hand Off to..."** Execute Workflow node, re-select the target workflow from the dropdown (the ID only resolves after import).
4. Replace the placeholder job-search API in **Search Jobs** with a real provider.
5. Set up credentials: OpenAI, Airtable, PostgreSQL, Telegram, Gmail, WhatsApp.
6. Edit **Load User Search Preferences** with your keywords, locations, and skills.
7. Run **LinkedIn Job Search** manually to test the full chain, then activate its schedule.

See [docs/SETUP.md](docs/SETUP.md) for the detailed walkthrough.

---

# 📷 Screenshots

### Dashboard Preview
![Dashboard](assets/AI_Job_Analysis.png)

---

# 🔮 Future Improvements

- Cover Letter Generator
- Resume Analyzer
- Company Research Agent
- Interview Preparation Agent
- Salary Insights & Normalization
- Multi-platform Job Search (Indeed, Wellfound, RemoteOK)
- Visa Sponsorship Detection
- Chrome Extension

---

# 👨‍💻 Developed By

**Sowmitro Halder Badhon**
*AI Automation Engineer & Founder and Ceo of NeuralFlow Technologies*

### Expertise
AI Automation · n8n Workflow Design · AI Agents · REST APIs & Webhooks · Business Process Automation

---

# 🌐 Connect With Me

<a>💼 LinkedIn :- https://www.linkedin.com/in/sowmitro-halder-badhon-ai-automation-engineer-85764325a/</a>
🐙 GitHub :- https://github.com/sowmitrohalderbadhon/sowmitrohalderbadhon
📧 Email :- sowmitro2235@gmail.com

---

<div align="center">

## ⭐ If you found this project useful, don't forget to Star this repository.

### Building Intelligent Automation Systems for the Future 🚀

</div>
