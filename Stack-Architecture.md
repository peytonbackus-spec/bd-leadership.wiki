# GTM Stack Data Flow & Sync Architecture

Details core CRM <-> Engagement <-> Parallel Dialer integration rules, field mappings, and loop prevention.

For full code, visit the [Main Repo Architecture Spec](https://github.com/peytonbackus-spec/bd-leadership/blob/main/02-execution-and-workflows/12-stack-configuration/sync-architecture.md).

```mermaid
flowchart LR
    CRM[Salesforce / HubSpot CRM] <-->|Accounts, Contacts & Deals| Engagement[Outreach / Salesloft]
    Engagement -->|Call Tasks & Contacts| Dialer[Parallel Dialer: Orum / Nooks]
    Dialer -->|Call Logs & Dispositions| CRM
    Enrichment[Clay / Apollo / Clearbit] -->|Enrichment & Signal Scoring| CRM
```
