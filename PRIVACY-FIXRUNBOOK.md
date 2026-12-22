# FixRunbook Privacy Policy

**Last Updated:** December 21, 2026  
**Application:** FixRunbook (Atlassian Forge App)  
**App ID:** `ari:cloud:ecosystem::app/c1fec285-1183-4873-96c0-90c4809910fb`

## 1. Overview
FixRunbook is a 100% native Atlassian Forge application (**Runs on Atlassian** eligible) for Jira Cloud / Jira Service Management, Confluence Cloud, Atlassian Compass, and Atlassian Rovo that analyzes resolved incident threads against live Confluence playbooks, quarantines failed commands (`DO NOT RUN`), publishes Post-Incident Reviews (PIRs), and detects repeat incidents ("Deja Vu").

## 2. Data Processed and Stored
FixRunbook runs exclusively on Atlassian Forge serverless compute (`nodejs22.x`) with zero external servers, zero external databases, and zero external network egress. All persisted state lives inside the customer tenant's Atlassian-hosted Forge Key-Value Storage (`@forge/kvs`).

- **Stored in Atlassian Forge Storage (`@forge/kvs`):**
  - **Project Configuration (`fr_config:{projectKey}`):** Confluence runbook space key/ID, optional PIR parent page ID, hourly downtime cost, Deja Vu similarity threshold, preventive task toggle, and administrator-configured service owner routing fields (`accountId` and `displayName` if configured in Project Settings).
  - **Incident Forensic & Diff Records (`fr_run:{issueKey}`):** Issue key, project key, summary, drift severity, Trust Scores, ROI calculations, root cause summary, timeline, verified fixes, quarantined `DO NOT RUN` commands, stale references, surgical diff hunks, XHTML patch preview, spawned preventive task keys, PIR URL, and matched Compass component metadata.
  - **Healed Index, Telemetry & Locks (`fr_index:healed_runs:{projectKey}`, `fr_runbook_health:{pageId}`, `fr_lock:{issueKey}`):** Up to 50 healed-run summary entries per project for Deja Vu matching and Leaderboard KPIs, runbook heal/warning counters, and 90-second anti-loop idempotency locks.
- **No External Server or Third-Party Data Storage:** FixRunbook does **not** transmit, copy, store, or cache Jira issues, Confluence pages, Compass data, or user information on any external server or database.
- **Transient Processing:** Jira issue fields, ADF comments, linked dev-status PRs/commits, Compass metadata, and Confluence runbook pages are read via official `@forge/api` endpoints strictly when triggered to compute diffs, execute human-approved Confluence patches, publish PIRs, or check repeat-incident similarity.

## 3. AI & Processing Architecture
FixRunbook performs all analysis natively within Atlassian Cloud with zero third-party AI API keys or external LLM egress:

- **Atlassian Rovo Agent (`rovo:agent` `@FixRunbook`):** When invoked via **Ask Rovo** or the Issue Panel (`rovo.open()`), cleaned incident signals and Confluence runbook excerpts are processed inside Atlassian's native Rovo infrastructure under the customer's site Rovo governance and credits.
- **Instant Deterministic Diff Engine:** Background Jira triggers (`avi:jira:created:issue`, `avi:jira:assigned:issue`) and one-click panel re-analysis execute locally inside Atlassian Forge compute (`nodejs22.x`) using deterministic rules with zero external network calls.

## 4. Data Retention & Deletion
All stored project configurations, incident forensic records, and leaderboard indexes remain isolated inside the customer tenant's Atlassian Forge Storage (`@forge/kvs`) and are governed directly by Atlassian Cloud app lifecycle and uninstallation policies.

## 5. Contact
For privacy questions or support regarding FixRunbook, please contact **Khyati Majmudar** at `khyati.ninad@gmail.com` or open an issue at https://github.com/KhyatiNinad/atlassian-forge.
