# ScopeShield Privacy Policy

**Last Updated:** December 22, 2026  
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
- **Transient Processing:** Jira issue fields, linked Confluence SOW page content, and Atlassian Teamwork Graph queries (`requestTeamworkGraph` using `read:graph:*` scopes executed strictly as the active logged-in user) are processed transiently in memory to surface recent SOW suggestions, SOW page owners, scope evaluations, and Change Order drafts when triggered. Resolved user display names in generated Confluence Change Order pages reside strictly inside the customer's own Confluence instance.

## 3. Zero-Egress Architecture & AI Processing (`Runs on Atlassian`)
ScopeShield has **zero external network egress** and qualifies for Atlassian's **Runs on Atlassian** program. No Jira or Confluence data is ever sent to third-party servers or external AI endpoints:
- **Deterministic Governance Engine (`nodejs22.x`):** Evaluates ticket scope, cost impact, and margin burn strictly inside Atlassian Forge serverless compute with zero external network calls.
- **Atlassian Rovo Agent (`ScopeShield SOW Auditor`):** When invoked on Rovo-enabled Atlassian sites via Rovo Chat or Jira Automation, AI SOW reasoning runs natively inside Atlassian Rovo infrastructure using the customer organization's Rovo credits, and writes verdicts solely to the tenant's Atlassian Forge Storage (`@forge/kvs`).

## 4. Data Retention & Deletion
All stored project configurations and scope assessments remain inside the customer tenant's Atlassian Forge Storage (`@forge/kvs`) and are automatically governed by Atlassian Cloud app lifecycle and uninstallation policies.

## 5. Contact
For privacy questions or support regarding ScopeShield, please contact **Khyati Majmudar** at `khyati.ninad@gmail.com` or open an issue at https://github.com/KhyatiNinad/atlassian-forge.
