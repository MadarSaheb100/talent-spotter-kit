# Talent Spotter Kit (RecruitAI)

> Revolutionizing Talent Acquisition — an autonomous AI agent that sources, screens, and shortlists candidates end-to-end.

[![Status](https://img.shields.io/badge/status-Capstone%20Submission-blue)]()
[![Frontend](https://img.shields.io/badge/frontend-Lovable-ff69b4)]()
[![Workflow](https://img.shields.io/badge/workflow-n8n-EA4B71)]()
[![License](https://img.shields.io/badge/license-MIT-lightgrey)]()

---

## 🎯 The Vision

Hiring is broken: recruiters spend hours on repetitive sourcing, resume screening, and scheduling. **Talent Spotter Kit** is an agentic workflow that automates the entire top-of-funnel — from JD ingestion to candidate shortlist — so human recruiters can focus on the decisions that actually matter.

---

## 🚀 Live Demo & Links

| Asset | Link |
|---|---|
| 🎬 **Frontend Prototype (Lovable)** | [talent-spotter-kit.lovable.app](https://talent-spotter-kit.lovable.app/) |
| 📊 **Pitch Deck (Gamma)** | [View Deck](https://gamma.app/docs/Revolutionizing-Talent-Acquisition-The-Era-of-Autonomous-Recruiti-z7kashzd9ku9la5) |
| 🎨 **Wireframes (Figma)** | [Open Board](https://www.figma.com/board/cnx5heKpoJzxq0CUC1SV83/Recruit-AI-Agentic-Workflow-Wireframe?node-id=0-1) |
| 📝 **Problem Framing Doc** | [Google Doc](https://docs.google.com/document/d/1xHsw-9RVzt8Rno2r-Af8_DWfg0AB7M1MRDVPf1mWNys/edit?usp=sharing) |
| ⚙️ **Backend n8n Workflow** | [View on Drive](https://drive.google.com/file/d/1YJrHHnPWFlEHZ5XuyDfajvcdZTQVvszu/view?usp=sharing) |
| 📈 **Metrics & Roadmap** | [Google Doc](https://docs.google.com/document/d/1znqZ0LKaNjzbjuzD6GSnvmBDC_zE0t_fGO-4tuIQgts/edit?usp=sharing) |
| 🧪 **Process & Decision Log** | [Google Doc](https://docs.google.com/document/d/1zqWTT1GTF_S8uuVIR7-g02aISlkoIa6ua21tv285u_o/edit?usp=sharing) |
| 🎥 **5-Minute Video Pitch** | [Watch on Loom](https://www.loom.com/share/177417cb256e4d348d21d12dbc198039) |

---

## 🧩 The Problem

Talent acquisition teams face three compounding pains:

- ⏱️ **Time sink** — recruiters spend 13+ hrs/week screening resumes that will never convert
- 🔍 **Inconsistent evaluation** — subjective filtering introduces bias and misses strong candidates
- 🔗 **Tool sprawl** — JD postings, ATS, email, LinkedIn, and calendars don't talk to each other

---

## 💡 The Solution — Autonomous Recruiter

A multi-step AI agent orchestrated in **n8n**, triggered by a job description, that:

1. **Understands the role** — parses JD into skills, seniority, must-haves
2. **Sources candidates** — queries multiple channels based on the parsed criteria
3. **Screens resumes** — LLM-based scoring against the JD with reasoning
4. **Ranks & shortlists** — produces a ranked list with match justification
5. **Hands off to humans** — surfaces top N in a clean Lovable UI for recruiter review

---

## 🏗️ Architecture

┌───────────────────┐      ┌──────────────────────┐      ┌────────────────┐
│  Lovable Frontend │ ──▶  │    n8n Orchestrator  │ ──▶  │   LLM (Screen) │
│ (Recruiter Portal)│      │ (Agentic Workflow)   │      │ (JD × Resume)  │
└───────────────────┘      └──────────────────────┘      └────────────────┘
▲                          │      │                      │
│                          ▼      ▼                      ▼
│                ┌──────────┐  ┌──────────┐      ┌──────────────┐
└──────────────  │ Sourcing │  │ Parsing  │      │  Shortlist   │
│ (APIs)   │  │ (Resume) │      │  + Scoring   │
└──────────┘  └──────────┘      └──────────────┘



---

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Lovable (React-based no-code) |
| **Agent Orchestration** | n8n (visual workflow) |
| **LLM Layer** | OpenAI / Anthropic Claude |
| **Wireframes** | Figma |
| **Pitch Deck** | Gamma |
| **Demo Recording** | Loom |

---

## 📂 Repository Structure


---

## 🔑 Key Decisions (from Process Log)

- **Why n8n?** Visual, open-source, and self-hostable — avoids vendor lock-in while staying beginner-friendly.
- **Why Lovable?** Fastest path to a production-quality recruiter UI without hand-rolling React.
- **Agentic vs. prompted?** Agentic workflow beats single-shot prompting because sourcing + screening + ranking each need their own context and retries.

---

## 📈 Success Metrics (MVP Targets)

| Metric | Target | Why it matters |
|---|---|---|
| Time-to-Shortlist | **↓ 70%** vs manual | Proves the core speed value prop |
| Recruiter Satisfaction (NPS) | **8+ / 10** | Adoption signal |
| Shortlist Precision | **≥ 60%** top-5 accepted | Quality bar — not just fast, but right |
| Bias Audit | **<10%** demographic skew | Non-negotiable for hiring tools |

---

## 🗺️ Roadmap

- [x] Problem framing + persona research
- [x] Wireframes (Figma)
- [x] Lovable prototype
- [x] n8n agent workflow v1
- [x] 5-minute video pitch
- [ ] ATS integrations (Greenhouse, Lever)
- [ ] Interview scheduling agent
- [ ] Candidate communication automation
- [ ] Bias-audit dashboard
- [ ] Multi-tenant deployment

---

## 📄 Full Capstone Document

See [`RecruitAI.pdf`](./RecruitAI.pdf) for the complete submission package including all deliverable links.

---

## 👨‍💻 Author

**Mohammed Madar Saheb**
Capstone — Autonomous Talent Acquisition
🏫 Built as part of the AI Agents capstone program

---

## 📜 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.
