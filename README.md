<div align="center">

<a href="https://chintanpatel.dev/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1200&color=0D9488&center=true&vCenter=true&width=900&lines=Applied+AI+Engineer;Full-Stack+AI+Systems;ML+%C2%B7+RAG+%C2%B7+Agents+%C2%B7+Cloud;Reviewable+%C2%B7+Evaluated+%C2%B7+Production-Minded" alt="Chintan Patel — Applied AI Engineer · Full-Stack AI Systems" />
</a>

# Chintan Patel

### Applied AI Engineer · Full-Stack AI Systems

I build **AI applications with Python, FastAPI, and React** for regulatory review, clinical intake, and policy search. I test how each system handles mistakes and missing evidence.

📍 Edmonton, Alberta, Canada &nbsp;·&nbsp; 🎯 Open to Applied AI Engineer, Machine Learning Engineer, and Full-Stack AI Engineer opportunities across Canada

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0D9488?style=for-the-badge&logo=google-chrome&logoColor=white)](https://chintanpatel.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chintan-patel-ai/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:patel.chintan380@gmail.com)

</div>

---

## Five End-to-End AI Projects

| Project | What it demonstrates | Evidence |
|---|---|---|
| **[RegImpact AI](https://github.com/chintan-02/regimpact-ai)** | Proposes control mappings for analyst review. Verified v0.5.0 on Azure staging. | [Release audit](https://github.com/chintan-02/regimpact-ai/blob/main/docs/release-audit-v0.5.md) |
| **[TriageAI / SympDirect](https://github.com/chintan-02/triageai-esi-care-routing)** | Evaluated intake predictions with clinician review. **70.37% macro F1** offline. | [Test metrics](https://github.com/chintan-02/triageai-esi-care-routing/blob/main/model_registry/esi_345_lightgbm_v2/reports/lightgbm_v2_test_metrics.json) |
| **[PolicyGPT Enterprise](https://github.com/chintan-02/policygpt-enterprise)** | Answers with page citations. Passed **23/24** local holdout cases, including **4/4** refusals. | [Evaluation results](https://github.com/chintan-02/policygpt-enterprise#evaluation-framework) |
| **[Product Finder AI Agent](https://github.com/chintan-02/product-finder-adk-agent)** | Carries shopper constraints across turns. Passed **5/5** scripted hosted walkthroughs. | [Live demo](https://product-finder-adk-chintan.netlify.app/) |
| **[ResumeIQ](https://github.com/chintan-02/resumeiq)** | Blocked **20/20** overstated drafts and flagged **3/20** accurate drafts on a synthetic holdout. | [Claim checks](https://github.com/chintan-02/resumeiq#readme) |

**Currently building** · [RegImpact Companion](#regimpact-companion) investigates regulatory changes using evidence the analyst has permission to see.

---

## Profile

Computer Science and Engineering graduate with more than three years of software-development and client-delivery experience, plus a completed **Post-Diploma Certificate in Integrated Artificial Intelligence from SAIT**.

In RegImpact AI, an analyst can trace a control mapping back to its source. In TriageAI, I measured how often the model assigned a lower urgency to an ESI 3 case. In PolicyGPT, I tested whether the system declined questions the handbook could not answer.

> **Primary role family:** Applied AI Engineer · Machine Learning Engineer · Full-Stack AI Engineer  
> **Supporting strengths:** Backend AI · RAG / Retrieval · AI Agents · Cloud / Reliability · Human-in-the-Loop Systems

---

## Featured Systems

### RegImpact AI

#### Regulatory Change Impact & Controls Assurance Platform · v0.5.0

When a regulation changes, analysts need to see which internal controls may need review. Hybrid search proposes matches. An authorized reviewer checks the source clause and records a rationale because similar wording alone cannot establish that a control covers the requirement.

[![Source clause beside a proposed incident-notification control and the analyst’s deferred decision](assets/regimpact-review.webp)](https://chintanpatel.dev/images/regimpact-walkthrough/viewer-review.png)

*Reviewer workflow, shown in read-only view. The analyst deferred the mapping pending confirmation that the control owner could meet the shorter reporting window.*

- FastAPI + Next.js application architecture
- PostgreSQL system of record with **pgvector + full-text hybrid retrieval**
- Versioned ingestion, SHA-256 identity, deterministic section-change detection, and evidence-linked obligation analysis
- Redis + Dramatiq asynchronous processing with transactional outbox, retries, leases, and dead-letter handling
- Tenant-aware RBAC, mandatory reviewer rationale, creator/approver separation, and append-only audit history
- Structured logs, metrics, W3C trace context, Application Insights, and Log Analytics
- **GitHub Actions + OIDC + Bicep + Azure Container Apps / Jobs**
- Verified **v0.5.0 Azure staging release** with migration-gated promotion and immutable deployment evidence
- Current staging lifecycle is **ephemeral by default** after validation and evidence capture to avoid unnecessary idle cost

`Python` `FastAPI` `Next.js` `PostgreSQL` `pgvector` `Redis` `Dramatiq` `Docker` `Bicep` `Azure`

[![Release audit](https://img.shields.io/badge/Release_audit-0D9488?style=flat-square)](https://github.com/chintan-02/regimpact-ai/blob/main/docs/release-audit-v0.5.md)
[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/chintan-02/regimpact-ai)
[![Case Study](https://img.shields.io/badge/Case_Study-0D9488?style=flat-square&logo=readme&logoColor=white)](https://chintanpatel.dev/case-studies/regimpact-ai)
[![Release](https://img.shields.io/badge/Release-v0.5.0-0078D4?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/chintan-02/regimpact-ai/releases/tag/v0.5.0)

> **Scope:** Historical Azure staging verification and a locally verified reviewer workflow. Analysts review proposed control mappings.

---

<a name="regimpact-companion"></a>

### RegImpact Companion — Regulatory Change Investigation Agent

**“What changed between two editions of AER Directive 060, and which linked controls should I review?”** I’m building Companion to help regulatory analysts answer that question using change records, source clauses, and control links from RegImpact AI. Companion is read-only. Analysts record their decisions in RegImpact AI.

**Current work.** The service foundation and threat model are in place. I’m testing how Companion validates the analyst’s identity. That work lays the foundation for retrieving only the evidence each analyst has permission to see.

**11-milestone plan.** I’ll build a fixed investigation workflow first, then use LangGraph to let the agent choose its next lookup from a small set of read-only MCP tools. When a control link is missing or sources disagree, the agent should cite the available clauses and explain what the analyst still needs to check. Later milestones cover privacy-aware tracing, tests for citation accuracy and tool failures, and deployment to an isolated Azure staging environment.

---

### 🩺 TriageAI / SympDirect

#### Review-First Clinical Intake & ESI Care-Routing Decision Support

TriageAI helps clinicians review educational intake predictions. I measured ESI 3→5 errors separately because an overall score hides cases where the model assigns a much lower urgency. In offline testing, that happened in 215 of 31,591 cases labeled ESI 3.

- **273-feature** LightGBM V2 model contract
- Clinical NLP with editable fields, evidence snippets, safety cues, and missing-data warnings
- Explicit safety escalation outside the classifier
- Clinician accept, override, and needs-review workflows
- React/TypeScript frontend, FastAPI backend, SQLAlchemy persistence
- Owner-scoped sessions, workflow roles and PostgreSQL/Alembic persistence
- Private GCS PDF snapshots, hourly demo cleanup and operational monitoring
- **160 Python tests passed** (1 PostgreSQL-only case skipped locally), **60 React tests passed**; PostgreSQL integration passed separately in CI

| Accuracy | Macro F1 | Weighted F1 | ESI 5 F1 | Actual ESI 3 predicted as ESI 5 |
|---:|---:|---:|---:|---:|
| **78.32%** | **70.37%** | **78.88%** | **54.70%** | **215 / 31,591 (0.68%)** |

`Python` `LightGBM` `FastAPI` `React` `TypeScript` `PostgreSQL` `Cloud Run` `GCS` `Docker`

[![Test metrics](https://img.shields.io/badge/Test_metrics-0D9488?style=flat-square)](https://github.com/chintan-02/triageai-esi-care-routing/blob/main/model_registry/esi_345_lightgbm_v2/reports/lightgbm_v2_test_metrics.json)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Open-0D9488?style=flat-square)](https://triageai-chintan-staging.netlify.app/)
[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/chintan-02/triageai-esi-care-routing)
[![Case Study](https://img.shields.io/badge/Case_Study-0D9488?style=flat-square&logo=readme&logoColor=white)](https://chintanpatel.dev/case-studies/triageai)

> **Scope:** Educational portfolio decision support. The denominator is all test cases labeled ESI 3. [Offline test metrics](https://github.com/chintan-02/triageai-esi-care-routing/blob/main/model_registry/esi_345_lightgbm_v2/reports/lightgbm_v2_test_metrics.json). The workflow requires clinician review.

---

### 📚 PolicyGPT Enterprise

#### Evidence-Gated Policy RAG System · v0.3.0

Employees can ask a policy question and inspect the cited handbook page. To test when the system should decline, I included questions the fictional handbook could not answer in the local holdout. It declined all four.

- SHA-256 duplicate prevention and PostgreSQL document lifecycle
- SentenceTransformers + persistent ChromaDB retrieval
- Evidence gating, answerability diagnostics, page-level citations, and citation-only fallback
- FastAPI + Next.js + SQLAlchemy + Alembic
- Structured logs, request IDs, liveness, and dependency readiness
- Final local holdout with generation enabled: **23/24 passed, 4/4 correct refusals, zero request errors**. One case missed an exact keyword check.

`Python` `FastAPI` `Next.js` `PostgreSQL` `SentenceTransformers` `ChromaDB` `Docker Compose`

[![Evaluation results](https://img.shields.io/badge/Evaluation_results-0D9488?style=flat-square)](https://github.com/chintan-02/policygpt-enterprise#evaluation-framework)
[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/chintan-02/policygpt-enterprise)
[![Case Study](https://img.shields.io/badge/Case_Study-0D9488?style=flat-square&logo=readme&logoColor=white)](https://chintanpatel.dev/case-studies/policygpt-enterprise)
[![Release](https://img.shields.io/badge/Release-v0.3.0-6D28D9?style=flat-square&logo=github&logoColor=white)](https://github.com/chintan-02/policygpt-enterprise/releases/tag/v0.3.0)

> **Scope:** Verified local Docker Compose release. The final holdout used a fictional handbook with generation enabled. Results apply to those 24 cases.

---

## More End-to-End AI Projects

### 🔎 Product Finder AI Agent
Grounded product-search agent using **Google ADK + Gemini** for intent interpretation while deterministic Python remains authoritative for category, price, product-name, and availability filtering.

- FastAPI backend packaged in a non-root Docker container
- Backend deployed to **Google Cloud Run**
- React frontend deployed to **Netlify**
- Gemini API key stored in **Google Secret Manager**
- Validated filters carry across turns. The paced hosted walkthrough passed **5/5 conversations and 25/25 turns**.

[![Live demo](https://img.shields.io/badge/Live_demo-0D9488?style=flat-square)](https://product-finder-adk-chintan.netlify.app/)
[![Repository](https://img.shields.io/badge/Repository-0D9488?style=flat-square)](https://github.com/chintan-02/product-finder-adk-agent)
[![Case study](https://img.shields.io/badge/Case_study-0D9488?style=flat-square)](https://chintanpatel.dev/case-studies/product-finder-ai-agent/)

### ResumeIQ v2

A candidate-facing Next.js and FastAPI app that links job requirements to exact resume passages, grades evidence strength, and checks draft claims before approval.

- Optional Claude drafting uses cited evidence. Edited bullets require rechecking before approval.
- Matcher v3 reached **0.77 macro-F1 on 34 synthetic held-out cases**.
- On a separate synthetic holdout, the checker blocked **20/20 overstated drafts** and incorrectly blocked **3/20 honest drafts**.

[![Live demo](https://img.shields.io/badge/Live_demo-0D9488?style=flat-square)](https://resumeiq-chintan.vercel.app/demo)
[![Repository](https://img.shields.io/badge/Repository-0D9488?style=flat-square)](https://github.com/chintan-02/resumeiq)
[![Case study](https://img.shields.io/badge/Case_study-0D9488?style=flat-square)](https://chintanpatel.dev/case-studies/resumeiq/)

---

## Client Delivery · Dreamview Technology

Alongside independent AI projects, I deliver client websites and business applications through **[Dreamview Technology](https://github.com/dreamviewtechnology)**.

- **[Hina’s Collection](https://hinascollection.netlify.app/):** handmade-brand ecommerce storefront and owner operations studio; direct UPI with owner receipt verification.
- **[Meet Sound & Events / DJ Meet](https://meet-sound-events.netlify.app/):** photography-led services website and reviewable event enquiry journey.

These are client delivery examples, separate from the independent AI portfolio projects. Client source remains private.

[Business website](https://dreamviewtechnology.com/) · [Dreamview work](https://dreamviewtechnology.com/work/)

---

## Current Engineering Stack

| Area | Demonstrated across completed projects |
|---|---|
| Applied ML and retrieval | LightGBM, scikit-learn, Pandas, NumPy, feature engineering, threshold evaluation, SentenceTransformers, ChromaDB, pgvector, hybrid search |
| LLM engineering | Claude API, Gemini, Google ADK, Groq and OpenAI-compatible generation, structured tool calls, evidence gates, deterministic claim checks |
| Backend and data | Python, FastAPI, Pydantic, PostgreSQL, SQLAlchemy, Alembic, Redis, Dramatiq, transactional outbox |
| Product engineering | React, Next.js, TypeScript, citations and evidence review, human approval workflows |
| Delivery and reliability | Docker Compose, GitHub Actions, OIDC, Bicep, Azure Container Apps staging, Google Cloud Run, Netlify, Vercel, structured logs and health checks |
| Testing and evaluation | pytest, Vitest, smoke tests, offline model evaluation, synthetic holdouts, scripted agent conversations |

---

## Roadmap

### AssetPulse AI — planned

An industrial asset intelligence and MLOps platform to help maintenance teams prioritize equipment inspections. The first workflow will replay historical sensor readings, flag risk, show the signals behind the alert, and record the reviewer’s decision.

I plan to evaluate how many useful warnings the model gives and how often it sends a reviewer to inspect a healthy asset.

---

## Education

| Credential | Institution | Completion |
|---|---|---|
| **Post-Diploma Certificate, Integrated Artificial Intelligence** | SAIT · Calgary, Canada | August 2026 |
| **Professional Development Certificate, Supply Chain Management & Logistics** | MacEwan University · Edmonton, Canada | December 2025 |
| **Bachelor of Engineering, Computer Science and Engineering** | Gujarat Technological University (ITM Universe) · India | August 2019 |

---

## Engineering Principles

- **Evidence before confidence** — evaluation, citations, metrics, and explicit uncertainty matter.
- **Ship the whole system** — model logic is only one part of APIs, data, product workflow, deployment, and reliability.
- **Keep people in consequential decisions** — automation should support authorized human judgment in high-impact workflows.
- **Separate implemented from planned** — roadmap technologies do not become resume skills until they are actually built and verified.

---

## Let's Connect

I am open to opportunities across Canada in **Applied AI Engineering, Machine Learning Engineering, Full-Stack AI Engineering, AI Software Development, and backend/platform-oriented AI roles**.

[![Portfolio](https://img.shields.io/badge/Portfolio-chintanpatel.dev-0D9488?style=flat-square&logo=google-chrome&logoColor=white)](https://chintanpatel.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chintan_Patel-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chintan-patel-ai/)
[![GitHub](https://img.shields.io/badge/GitHub-chintan--02-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/chintan-02)
[![Email](https://img.shields.io/badge/Email-patel.chintan380%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:patel.chintan380@gmail.com)

<div align="center">

---

<i>Explore the repositories for implementation details, release evidence, and evaluation results.</i>

</div>
