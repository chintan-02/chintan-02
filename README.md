# Chintan Patel

**Applied AI Engineer | Edmonton, Canada**

I build AI applications with Python, FastAPI, and React. My projects help analysts review regulatory changes, clinicians explore intake predictions in an educational demo, and employees find answers in policy documents. I test what happens when a model makes a mistake or the available evidence falls short.

I bring more than three years of software development and client delivery experience. I’m open to applied AI and full-stack AI engineering roles across Canada.

[Portfolio](https://chintanpatel.dev/) · [LinkedIn](https://www.linkedin.com/in/chintan-patel-ai/) · [Email](mailto:patel.chintan380@gmail.com)

## Selected Projects

| Project | What it does |
| --- | --- |
| [RegImpact AI](https://github.com/chintan-02/regimpact-ai) | Compares regulatory editions, proposes control mappings for changed obligations, and records who reviewed each mapping and why. Verified v0.5.0 on Azure staging. |
| [TriageAI / SympDirect](https://github.com/chintan-02/triageai-esi-care-routing) | Educational intake-routing demo with clinician review. The LightGBM model achieved **70.37% macro F1** in offline testing. |
| [PolicyGPT Enterprise](https://github.com/chintan-02/policygpt-enterprise) | Answers policy questions with page citations. Passed **23 of 24** local holdout cases, including **all four** that called for a refusal. |
| [Product Finder AI Agent](https://github.com/chintan-02/product-finder-adk-agent) | Gemini interprets shopper requests and Python enforces price and availability filters across follow-ups. A scripted hosted walkthrough passed **five of five runs**. [Demo](https://product-finder-adk-chintan.netlify.app/) · [Case study](https://chintanpatel.dev/case-studies/product-finder-ai-agent/) |
| [ResumeIQ](https://github.com/chintan-02/resumeiq) | Checks draft résumé claims against the candidate’s evidence. On a synthetic holdout, it blocked **20 of 20 overstated drafts** and incorrectly blocked **3 of 20 accurate drafts**. [Demo](https://resumeiq-chintan.vercel.app/demo) · [Case study](https://chintanpatel.dev/case-studies/resumeiq/) |

## Featured Systems

### RegImpact AI

When a regulation changes, an analyst needs to see which requirement changed, which internal control might cover it, and why the match makes sense. RegImpact AI compares source sections across editions and uses PostgreSQL full-text search and pgvector to retrieve candidate controls. A reviewer can inspect the source evidence and must record a rationale for the decision. The audit history preserves that reasoning for the next review.

FastAPI and Next.js serve the reviewer workflow. Redis and Dramatiq handle background jobs. I verified the v0.5.0 release on Azure Container Apps using GitHub Actions, OIDC, and Bicep, then retired the staging resources after validation.

[Case study](https://chintanpatel.dev/case-studies/regimpact-ai) · [v0.5.0 release](https://github.com/chintan-02/regimpact-ai/releases/tag/v0.5.0)

### RegImpact Companion — Regulatory Change Investigation Agent

**“What changed between two editions of AER Directive 060, and which linked controls should I review?”** I’m building Companion to help regulatory analysts answer that question using change records, source clauses, and control links from RegImpact AI. Companion is read-only. Analysts record their decisions in RegImpact AI.

**What I’m working on now.** The service foundation and threat model are in place. I’m testing how Companion validates the analyst’s identity. That work lays the foundation for retrieving only the evidence each analyst has permission to see.

**Where the 11-milestone plan leads.** I’ll build a fixed investigation workflow first, then use LangGraph to let the agent choose its next lookup from a small set of read-only MCP tools. When a control link is missing or sources disagree, the agent should cite the available clauses and explain what the analyst still needs to check. Later milestones cover privacy-aware tracing, tests for citation accuracy and tool failures, and deployment to an isolated Azure staging environment.

### TriageAI / SympDirect

The educational demo combines a LightGBM prediction with separate safety escalation rules and clinician review. In offline testing, the model predicted ESI 5 for **215 of 31,591 cases labeled ESI 3 (0.68%)**. Tracking this error makes a consequential under-triage outcome visible alongside the overall score.

[Demo](https://triageai-chintan-staging.netlify.app/) · [Case study](https://chintanpatel.dev/case-studies/triageai) · [Test metrics](https://github.com/chintan-02/triageai-esi-care-routing/blob/main/model_registry/esi_345_lightgbm_v2/reports/lightgbm_v2_test_metrics.json)

### PolicyGPT Enterprise

PolicyGPT retrieves handbook passages with SentenceTransformers and ChromaDB, checks whether the evidence supports an answer, and cites the relevant pages. I tested the local Docker Compose release on a fictional handbook with generation enabled. The single failed holdout case missed an exact keyword check.

[Case study](https://chintanpatel.dev/case-studies/policygpt-enterprise) · [v0.3.0 release](https://github.com/chintan-02/policygpt-enterprise/releases/tag/v0.3.0)

## Client Delivery

Through [Dreamview Technology](https://dreamviewtechnology.com/), I build websites and business applications for clients.

- [Hina’s Collection](https://hinascollection.netlify.app/) pairs a handmade jewellery storefront with an owner dashboard for managing products and verifying UPI payments.
- [Meet Sound & Events / DJ Meet](https://meet-sound-events.netlify.app/) showcases event services and gives prospective clients a way to send booking enquiries.

## Core Tools

Python, FastAPI, PostgreSQL, React, Next.js, TypeScript, Docker, GitHub Actions, Azure Container Apps, and Google Cloud Run.

## Education

| Credential | Institution | Completion |
|---|---|---|
| **Post-Diploma Certificate, Integrated Artificial Intelligence** | SAIT · Calgary, Canada | August 2026 |
| **Professional Development Certificate, Supply Chain Management & Logistics** | MacEwan University · Edmonton, Canada | December 2025 |
| **Bachelor of Engineering, Computer Science and Engineering** | Gujarat Technological University (ITM Universe) · India | August 2019 |

Reach me on [LinkedIn](https://www.linkedin.com/in/chintan-patel-ai/) or by [email](mailto:patel.chintan380@gmail.com).
