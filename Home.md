# 🚀 BD Leadership & GTM Engineering Framework

Welcome to the central documentation hub for the **bd-leadership** architecture. This repository hosts enterprise-grade RevOps infrastructure, automated signal decay pipelines, and outbound GTM execution strategies.

---

## 📌 Quick Navigation

### 1. Strategy & Architecture
* **[GTM Stack Data Flow & Sync Architecture](https://github.com/peytonbackus-spec/bd-leadership/blob/main/02-execution-and-workflows/12-stack-configuration/sync-architecture.md)** — Core CRM $\leftrightarrow$ Engagement $\leftrightarrow$ Dialer sync mapping, field specs, and loop prevention rules.
* **[First 90 Days Execution Blueprint](https://github.com/peytonbackus-spec/bd-leadership/blob/main/05-proof-and-tools/11-first-90-days/role-tailored-execution-plan.md)** — Structured onboarding, diagnostic, and automation rollout roadmap.

### 2. Operational Workflows
* **[Account Scoring & Signal Decay Pipeline](https://github.com/peytonbackus-spec/bd-leadership/tree/main/01-frameworks-and-strategy)** — Automated python workflows for score decay calculations.
* **[AI Prompt & Eval Suite](https://github.com/peytonbackus-spec/bd-leadership/tree/main/02-execution-and-workflows/08-ai-workflows)** — LLM account brief prompts and evaluation guardrails.

---

## 🔄 System Architecture At a Glance

```mermaid
flowchart LR
    CRM[Salesforce / HubSpot CRM] <-->|Accounts, Contacts & Deals| Engagement[Outreach / Salesloft]
    Engagement -->|Call Tasks & Contacts| Dialer[Parallel Dialer: Orum / Nooks]
    Dialer -->|Call Logs & Dispositions| CRM
    Enrichment[Clay / Apollo / Clearbit] -->|Enrichment & Signal Scoring| CRM
