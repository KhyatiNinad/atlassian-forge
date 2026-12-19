# ScopeShield Privacy Policy

**Last Updated:** December 19, 2026  
**Application:** ScopeShield (Atlassian Forge App)  
**App ID:** `ari:cloud:ecosystem::app/5e6f8bcb-287b-489b-ae71-b185f6c88986`

## 1. Overview
ScopeShield is an Atlassian Forge application for Jira Cloud and Confluence Cloud that helps project teams evaluate Jira issue scope against Statement of Work (SOW) documents, monitor project budgets and margins, and draft Confluence Change Orders.

## 2. Data Processed and Stored
ScopeShield runs on Atlassian Forge serverless compute (`nodejs22.x`) and uses Atlassian-hosted Forge Key-Value Storage (`@forge/kvs`).

- **Stored in Atlassian Forge Storage (`@forge/kvs`):**
  - Project configuration (budget caps, hourly rates, story point field ID, linked Confluence SOW page ID/title, and selected AI provider preference).
  - Issue scope assessment records (issue key, issue summary, project key, scope verdict, reasoning, SOW citation, story points, and financial impact calculations).
  - Project evaluated issue key indexes.
- **No External Personal Data Storage:** ScopeShield does **not** copy, store, or cache personal data (such as Atlassian `accountId`, email addresses, or user profiles) on external servers or databases, nor does it cache user data longer than 24 hours.
- **Transient Processing:** Jira issue fields and linked Confluence SOW page content are read via Atlassian Forge APIs strictly to perform scope evaluations and generate Change Order drafts when triggered.

## 3. AI & Third-Party Processing Options
Project administrators can select the AI evaluation engine in ScopeShield Project Settings:
- **Atlassian Forge LLM (`@forge/llm`):** Processes ticket summaries/descriptions and SOW excerpts entirely within Atlassian's hosted Forge LLM infrastructure.
- **Deterministic Fallback Engine:** Evaluates scope locally inside Atlassian Forge compute with zero external network calls.
- **Optional External Providers (Google Gemini / OpenAI):** Only used if explicitly configured with an administrator-provided API key (`GEMINI_API_KEY` or `OPENAI_API_KEY`). When active, only the Jira ticket summary/description and SOW text excerpt are transmitted per evaluation request to `generativelanguage.googleapis.com` or `api.openai.com` under the workspace's API key.

## 4. Data Retention & Deletion
All stored project configurations and scope assessments remain inside the customer tenant's Atlassian Forge Storage (`@forge/kvs`) and are automatically governed by Atlassian Cloud app lifecycle and uninstallation policies.

## 5. Contact
For privacy questions or support regarding ScopeShield, please contact **Khyati Majmudar** at `khyati.ninad@gmail.com` or open an issue at https://github.com/KhyatiNinad/atlassian-forge.
