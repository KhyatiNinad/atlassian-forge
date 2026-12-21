# FixRunbook — Judge Setup, Configuration & Testing Runbook (`JUDGES-FIXRUNBOOK.MD`)

This guide provides complete, step-by-step instructions to install, configure, integrate, and verify **FixRunbook (`v2.3.0`)** in a fresh Atlassian Cloud judging environment.

> **Architecture Highlights:**  
> * **100% *Runs on Atlassian* Eligible:** Serverless Forge `nodejs22.x`, zero external databases (`@forge/kvs`), zero external network egress, zero third-party API keys.  
> * **Zero-Config AI Cost Model (`$0` Developer LLM Billing):** Semantic AI analysis runs inside **Atlassian Rovo (`rovo:agent` `@FixRunbook`)** using your judging site's Rovo credits (`fetch-incident-forensics-context` → Rovo LLM → `analyze-incident-and-diff-runbook`), backed by an instant **`$0` deterministic diff engine** for triggers and one-click panel re-analysis.

---

## 1. Environment Prerequisites

Before installing FixRunbook, verify your judging site meets the following requirements:

1. **Atlassian Cloud Site Admin Access:** You must be a **Site Administrator** on the target Atlassian Cloud site to install a shared Forge app.
2. **Products Active on the Same Site:**
   * **Jira Cloud** (Jira Service Management project or Jira Software project with `Incident` / `Bug` issue types).
   * **Confluence Cloud** (on the same Atlassian site).
3. **Atlassian Rovo Enabled (Recommended for Full AI Flow):**
   * Confirm the **Ask Rovo** button appears in the top Jira/Confluence navigation bar so **`@FixRunbook`** can execute Rovo-powered semantic forensics.
   * *Fallback Guarantee:* Even if Rovo is disabled on a test site, clicking **Run Deterministic Diff ($0)** / **Re-Analyze Incident** inside the Jira Issue Panel executes full CLI extraction, Trust Scoring, Red/Green diffing, `DO NOT RUN` quarantine macros, Jira preventive task creation, and Deja Vu early warnings deterministically.

---

## 2. Step 1 — Install FixRunbook on Your Atlassian Site

### Option A: Using the Hackathon Forge Installation Link (Fastest)
1. Open the **Forge Installation Link** provided in the Devpost submission.
2. Select your Atlassian Cloud judging site from the dropdown.
3. Authorize the requested Forge scopes (Jira read/write/user, Confluence search/read/write, Compass read, Forge App Storage) for **both Jira and Confluence** on your site.
   * *Important:* Install into **both Jira and Confluence** on the same site so FixRunbook can search, diff, and patch Confluence playbooks from Jira incidents.

### Option B: Deploying from Source (Developer / Local CLI)
If evaluating directly from the Git repository:

```bash
cd fixrunbook-forge

# 1. Install backend and Custom UI dependencies
npm install
npm --prefix static/issue-panel install
npm --prefix static/project-settings install

# 2. Run unit tests (7/7) and build React Custom UI bundles
npm test
npm run build:ui

# 3. Register your own app ID in manifest.yml (only required when deploying a copy)
forge register

# 4. Validate, deploy & install onto BOTH Jira and Confluence
forge lint
forge deploy -e production
forge install -e production -p jira -s <your-site>.atlassian.net
forge install -e production -p confluence -s <your-site>.atlassian.net
```

---

## 3. Step 2 — Set Up the Sample Confluence Playbook

FixRunbook diffs live Jira incidents against existing Confluence SOPs/Runbooks. Create one outdated runbook to see `CRITICAL_DRIFT` and `DO NOT RUN` quarantine behavior immediately:

1. In **Confluence Cloud**, create a space (e.g., Space Name: `Runbooks`, Space Key: `RUNBOOKS` or `Runbooks`).
2. Inside that space, create and publish a page titled:
   `Runbook: Payment Gateway 504 Timeouts`
3. Add the following body content and publish (`v1`):

   ```text
   Service: payment-gateway-api
   Owner: Platform Operations

   Step 2 — Immediate Mitigation:
   kubectl rollout restart deployment/legacy-billing-pod
   ```

4. *(Optional)* Note any parent page ID from the Confluence URL (`/wiki/spaces/.../pages/<PAGE_ID>/...`) if you want Executive Post-Mortem (PIR) pages nested under a specific parent page.

---

## 4. Step 3 — Configure FixRunbook Project Settings (`jira:projectSettingsPage`)

Every Jira / JSM project stores its settings independently in `@forge/kvs` (`fr_config:{PROJECT_KEY}`):

1. Open your Jira / JSM project (e.g., `ITO` or `OPS`).
2. In the left sidebar, navigate to **Project Settings** → **Apps** → **FixRunbook Settings & Health**.
3. On the **Agent & Space Configuration** tab, fill in:
   * **Confluence Runbook Space Key:** Enter the exact Space Key created in Step 2 (e.g., `RUNBOOKS` or `Runbooks`).
   * Click **Test Space Connection** — verify a green confirmation banner displays the resolved `spaceName` and numeric `spaceId`.
   * **Post-Mortem Parent Page ID (optional):** Leave blank to publish PIRs at the space root, or paste a Confluence page ID.
   * **Hourly Downtime Cost (USD):** `1500` (used to calculate `$` downtime protected ROI).
   * **Deja Vu Similarity Threshold:** `0.65` (range `0.30`–`0.95`; triggers proactive repeat-incident warnings when a newly opened incident matches a healed incident at or above this score).
   * **Default Service Owner Account ID & Display Name:** Paste your Atlassian Account ID (visible in your Atlassian profile URL `/jira/people/<accountId>`) and name so FixRunbook can assign or tag an owner if Compass is unconfigured.
   * **Domain-to-Owner Fallback Roster (optional):** Add keyword rows (e.g., keyword `payment` + Account ID + Display Name) for automatic domain-based routing.
   * **Auto-spawn Preventive Jira Tasks on Incident Audit:** Leave checked (`true`) if you want FixRunbook to create 1–2 linked preventive tasks automatically during audits.
4. Click **Save Configuration**.

---

## 5. Step 4 — Optional Integrations (No Extra Setup Required for Core Flow)

FixRunbook discovers and gracefully uses the following Atlassian integrations automatically when present on your site:

1. **Atlassian Rovo (`rovo:agent` `@FixRunbook`):**
   * Automatically registered upon Forge installation (`fixrunbook-agent` with 4 actions).
   * Appears inside the **Ask Rovo** agent picker and opens directly from the Jira Issue Panel **Analyze with `@FixRunbook` (Rovo AI)** button (`@forge/bridge` `rovo.open()`).
   * *Note on Jira Assignee vs. Ask Rovo:* In Jira Service Management projects, Forge Rovo bots do not always appear inside the native `Assignee` user-picker dropdown; invoke **`@FixRunbook`** via the **Analyze with `@FixRunbook` (Rovo AI)** panel button or the top-bar **Ask Rovo** chat drawer.
2. **Atlassian Compass (`read:component:compass`):**
   * If Compass components exist on your site (e.g., `payment-gateway-api`), FixRunbook queries Compass GraphQL automatically to detect stale deployment names (`legacy-billing-pod` vs. `payment-gateway-api`) and resolve component owners.
   * If Compass is not populated on your test site, FixRunbook falls back automatically to Jira Project Components and your **Owner Roster** in Project Settings.
3. **Linked GitHub / Bitbucket PRs & Commits (`/rest/dev-status/1.0/issue/detail`):**
   * If your Jira project connects to a Git integration, FixRunbook automatically reads linked PR titles and commit messages as forensic signals.
4. **Optional Zero-Click Jira Automation Rule:**
   * To auto-trigger `@FixRunbook` on ticket transition/resolution using Rovo credits:
     1. Open **Project Settings → Automation → Create rule**.
     2. **Trigger:** `Issue transitioned` (e.g., To `Resolved` / `Done`).
     3. **Action:** `Use Rovo agent` → select **`FixRunbook`**, prompt:
        `Analyze incident {{issue.key}} using fetch-incident-forensics-context, extract verified fixes and DO NOT RUN failed commands, and save the surgical runbook diff with analyze-incident-and-diff-runbook.`

---

## 6. Step 5 — End-to-End Verification Walkthrough for Judges

### Test 1: Rovo Agent AI Forensics & Git-Style Runbook Diff
1. Create a new Jira **Incident** (or **Bug** / **Task**) in your configured project:
   * **Summary:** `EU Checkout 504 Spike`
   * **Description:** `Customer checkout requests returning 504 Gateway Timeout.`
2. Add two comments simulating a live escalation thread (notice the conversational noise mixed with real signals):
   * Comment 1: `looking into it`
   * Comment 2:
     `Responder ran kubectl rollout restart deployment/legacy-billing-pod which spiked 504 errors from 12% to 68% due to cold-start storm. Applied redis-cli -h $REDIS_HOST FLUSHDB_POOL && kubectl scale deploy/payment-gateway-api --replicas=6 and error rate dropped to 0% (resolved).`
3. Open the **FixRunbook — Runbook Diff & Drift Guard** panel on the right/center of the issue view.
4. Click **Analyze with `@FixRunbook` (Rovo AI)**:
   * **Ask Rovo** opens automatically with **`FixRunbook`** selected and the issue attached.
   * `@FixRunbook` invokes **`Fetch Incident & Runbook Context`** (`fetch-incident-forensics-context`), reasons over the thread using your site's Rovo credits, and prepares **`Analyze Incident & Diff Runbook`** (`analyze-incident-and-diff-runbook`).
   * Click **Confirm selected** when Rovo shows the structured findings confirmation card.
5. Reload/re-open the issue panel and verify:
   * Engine chip reads **`Rovo Agent AI`** alongside **`CRITICAL_DRIFT`**.
   * **Trust Score & ROI** displays a Before → After score increase and estimated downtime cost protected.
   * **Git-Style Surgical Runbook Diff** highlights `- kubectl rollout restart deployment/legacy-billing-pod` and `+ redis-cli -h $REDIS_HOST FLUSHDB_POOL && kubectl scale deploy/payment-gateway-api --replicas=6`.
   * **DO NOT RUN — Quarantined Negative Knowledge** flags `kubectl rollout restart deployment/legacy-billing-pod`.
   * **Preventive Engineering Tasks** links 1–2 newly spawned Jira tasks (and an audit comment appears on the issue).
6. *(Optional)* Click **Re-Analyze Incident** in the panel to confirm the instant **`$0` Deterministic Engine** mode also works locally without invoking Rovo.

### Test 2: 1-Click Live Confluence Surgical Patch & `DO NOT RUN` Macro
1. Inside the FixRunbook Issue Panel, click **Approve & Apply Surgical Patch** (or confirm inside `@FixRunbook` chat).
2. Confirm the panel updates to **`Patched Live (v2)`**.
3. Click the Confluence runbook link at the top of the panel to open Confluence — verify the live page updated in place (`v2`) with the verified fix and a native red/yellow **Confluence Warning Macro** (`DO NOT RUN`).

### Test 3: 1-Click Executive Post-Mortem (PIR)
1. Click **Publish Executive Post-Mortem** inside the Issue Panel (or ask `@FixRunbook` to publish the PIR).
2. Click **Open PIR in Confluence** to view the formatted blameless Post-Incident Review page. Clicking it again updates the same PIR page idempotently without duplicate-title errors.

### Test 4: Proactive "Deja Vu" Repeat-Incident Early Warning (`avi:jira:created:issue`)
1. Create a **brand-new** Incident or Bug in the same project:
   * **Summary:** `Checkout 504 Gateway Timeout after EU traffic spike`
   * **Description:** `EU customers seeing 504 gateway timeouts on checkout API.`
2. Wait ~5–10 seconds and refresh the new ticket's comments.
3. Verify FixRunbook automatically posted a **Deja Vu Early Warning** comment showing the `% symptom match` to your earlier healed incident, the link to the patched Confluence runbook, the verified fix, and the `DO NOT RUN` command warning.

### Test 5: Runbook Health & ROI Leaderboard
1. Return to **Project Settings → Apps → FixRunbook Settings & Health**.
2. Switch to the **Runbook Health & ROI Leaderboard** tab.
3. Verify live KPI cards (**Total Runbooks Healed**, **Dangerous Commands Quarantined**, **Preventive Tasks Created**, **Deja Vu Warnings**, **Est. Downtime Protected**) and the sortable incident table.

---

## 7. Troubleshooting for Judges

| Symptom | Cause & Fix |
| :--- | :--- |
| **Test Space Connection** returns space not found | Ensure FixRunbook is installed on **both Confluence and Jira** on the same site, and enter the Confluence **Space Key** (case-sensitive in some Confluence URLs, e.g. `RUNBOOKS` vs `Runbooks`). |
| **Approve & Apply Surgical Patch** is disabled | No Confluence page matched the incident title/keywords in your configured space. Ensure the page titled `Runbook: Payment Gateway 504 Timeouts` exists in that space and click **Re-Analyze Incident**. |
| **`@FixRunbook` missing in Jira Assignee dropdown** | Expected on some Jira Service Management configurations for Forge Rovo agents. Use the **Analyze with `@FixRunbook` (Rovo AI)** button in the Issue Panel or open **Ask Rovo** from the top nav bar. |
| **Deja Vu comment didn't trigger on new ticket** | Confirm the first incident was analyzed & saved in `fr_index:healed_runs:{PROJECT_KEY}`, the new ticket isn't a `[Preventive]` follow-up task, and the similarity meets your configured threshold (try lowering from `0.65` to `0.50` in Project Settings). |
| **Preventive task creation notes fallback** | If your Jira project enforces custom required fields on `Task`/`Sub-task`, FixRunbook automatically handles create-screen fallbacks safely without failing the diff pipeline. |
