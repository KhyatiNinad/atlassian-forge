# ScopeShield — Judge Setup, Configuration & Testing Runbook (`JUDGES-SCOPESHIELD.md`)

This guide provides complete, step-by-step instructions to install, configure, integrate, and verify **ScopeShield (`v3.3.0`)** in a fresh Atlassian Cloud judging environment.

> **Architecture Highlights:**  
> * **100% *Runs on Atlassian* Eligible:** Serverless Forge runtime, zero external databases, zero external network egress, and zero third-party API keys.  
> * **Atlassian Teamwork Graph Integration (`requestTeamworkGraph`):** Queries Atlassian's Teamwork Graph GraphQL API directly on behalf of the active user (`read:graph:*` scopes) for **1-Click Recent SOW Discovery** (`atlassianUserRecentlyViewed`) and live **SOW Owner & Accountability Resolution** (`confluencePageOwners` / `confluencePageContributors`) across Jira Issue Panels, Project Settings, and Confluence Change Orders.
> * **Zero-Config AI Cost Model (`$0` Vendor Billing):** AI SOW audits run inside **Atlassian Rovo (`ScopeShield SOW Auditor`)** using your judging site's Rovo credits (`get-scope-context` → Rovo reasoning → `save-scope-verdict`), backed by an instant **`$0` deterministic governance engine** for automatic triggers and non-Rovo sites.

---

## 1. Environment Prerequisites

Before installing ScopeShield, verify your judging site meets the following requirements:

1. **Atlassian Cloud Site Admin Access:** You must be a **Site Administrator** on the target Atlassian Cloud site to install a shared Forge app.
2. **Products Active on the Same Site:**
   * **Jira Cloud** (Jira Software Scrum/Kanban project or Jira Work Management project).
   * **Confluence Cloud** (on the same Atlassian site).
3. **Atlassian Rovo Enabled (Recommended for Full AI Flow):**
   * Confirm the **Ask Rovo** button appears in the top Jira/Confluence navigation bar so **`ScopeShield SOW Auditor`** can run Rovo-powered semantic SOW audits.
   * *Fallback Guarantee:* Even on **Free** sites without Rovo credits, ScopeShield works completely via its automatic Jira triggers, Issue Panel, financial burn gauges, deterministic SOW scope classifier, `Flag & Hold`, `Draft Change Order in Confluence`, and `Portfolio Margin & Scope Radar`.

---

## 2. Step 1 — Install ScopeShield on Your Atlassian Site

### Using the Hackathon Forge Installation Link
1. Open the **Forge Installation Link** provided in the Devpost submission.
2. Select your Atlassian Cloud judging site from the dropdown.
3. Authorize the requested Forge scopes (Jira read/write, Confluence read/write/page/space, **Teamwork Graph `read:graph:*` scopes**, and Forge App Storage) for **both Jira and Confluence** on your site.
   * *Important:* ScopeShield must be installed into **both Jira and Confluence** on the same site so Jira tickets can read Confluence Statements of Work and create nested Confluence Change Order pages.
4. Confirm installation and verify **ScopeShield** appears under **Jira → Apps → Manage your apps** and **Confluence → Apps**.

---

## 3. Step 2 — Set Up the Sample Confluence SOW

ScopeShield evaluates live Jira tickets against a signed Statement of Work (SOW) stored in Confluence. Create one baseline SOW page to test In-Scope, Out-of-Scope, and Change Order workflows immediately:

1. Go to `https://<your-site>.atlassian.net/wiki/home`.
2. Open or create a Confluence Space (e.g., Space Name: `MobileBanking SOW`, Space Key: `MBSOW` or `SD`).
3. Create and publish a new page titled:  
   **`Mobile Banking MVP — UPI Payments Only (SOW v1.0)`**
4. Add the following body content and click **Publish**:

   ```text
   Statement of Work (SOW v1.0): Mobile Banking MVP — UPI Payments Only
   Client: FinPay Digital Bank | Delivery Partner: ScopeShield Consulting

   Contract Baseline:
   - Approved Project Budget: $40,000 USD
   - Total Capacity Cap: 50 Story Points
   - Blended Hourly Rate: $100 / hour (8 hrs/point = $800/point)
   - Target Gross Margin: 35%

   Section 2 — Approved In-Scope Deliverables:
   - Customer onboarding and VPA / UPI handle registration
   - Domestic UPI peer-to-peer and merchant QR code scanner payments
   - NPCI callback handling, transaction history, and digital receipts
   - User authentication and domestic bank transfers

   Section 3.1 — Explicit Out-of-Scope Exclusions:
   - International payments, SWIFT wire transfers, cross-border FX settlement
   - Cryptocurrency wallets, Bitcoin/Ethereum/Web3 integrations
   - CRM sync integrations (Salesforce, HubSpot) and full UI/Flutter rewrites
   ```

5. Copy the **full page URL** (or numeric page ID after `/pages/<PAGE_ID>/...`) from your browser address bar.

---

## 4. Step 3 — Configure ScopeShield Project Settings

Every Jira project stores its contract baseline independently inside Forge storage.

### Verify Your Jira Story Points Custom Field ID
1. Create or open a Jira Software project (e.g., key `SCOPE` or `SCRUM`).
2. Ensure **Story Points** (or **Story point estimate**) is enabled on the project's Story Issue Screen/Layout (**Project Settings → Issue types / Layout**).
3. Confirm the custom field ID:
   * **Company-managed projects** typically use `customfield_10016` (ScopeShield's default).
   * **Team-managed projects** or custom sites may use another ID (e.g., `customfield_10031`).
   * *Quick check:* Open `https://<your-site>.atlassian.net/rest/api/3/field` in a logged-in browser tab and search (`Ctrl+F`) for `"Story point"` to verify the exact `customfield_XXXXX` `id`.

### Save ScopeShield Baseline Configuration
1. Open your Jira project and navigate in the left sidebar to **Project settings** (or **Space settings** → **Apps**) → **ScopeShield Budget & SOW**.
2. On the **Baseline & SOW Configuration** tab, enter:
   * **Approved Project Budget ($ USD):** `40000`
   * **Capacity Cap (Story Points):** `50`
   * **Blended Hourly Rate ($/hr):** `100`
   * **Hours per Story Point:** `8`
   * **Target Gross Margin (%):** `35`
3. Under **2. Teamwork Graph & SOW Source-of-Truth**:
   * **Optional 1-Click Teamwork Graph Picker:** If you recently opened your Confluence SOW page, click its pill directly under **Recent SOW / Confluence Pages via Teamwork Graph** (`atlassianUserRecentlyViewed`) to auto-fill the Page ID, or paste the Confluence SOW **Page URL or Page ID** into **Confluence SOW Page ID or URL**.
   * Click **Test Connection** — verify a green banner displays the **Linked Title**, **Space ID**, and **TWG Graph Owners** resolved via Teamwork Graph.
   * Confirm **Story Points Custom Field ID** (`customfield_10016` or the ID verified above).
   * Keep **Governance & AI Engine Mode** on **`Runs on Atlassian ($0 Deterministic Core + Customer Rovo Agent)`**.
4. Click **Save Configuration**.

---

## 5. Step 4 — Optional Integrations & Automation Setup

ScopeShield works immediately after Step 3 with no API keys required. On Rovo-enabled sites, the following capabilities are also available:

1. **Interactive Atlassian Rovo Agent (`ScopeShield SOW Auditor`):**
   * Automatically registered upon Forge installation (`ScopeShield SOW Auditor` with 4 Forge Actions: `Get Scope Context & SOW`, `Save Scope Verdict`, `Flag & Hold Jira Issue`, and `Draft Confluence Change Order`).
   * Open **Ask Rovo** from Jira's top navigation bar and select **`ScopeShield SOW Auditor (Jira)`** in the agent switcher.
2. **Optional Zero-Click Jira Automation Rule (Rovo Credits):**
   * To auto-trigger Rovo SOW audits on every new or updated ticket using your site's Rovo credits:
     1. Open **Project Settings → Automation → Create rule**.
     2. **Trigger:** `Issue created` (or `Field value changed` on Story Points).
     3. **Action:** `Use Rovo agent` → select **`ScopeShield SOW Auditor (Jira)`**, prompt:
        `Audit Jira issue {{issue.key}} against the linked Confluence SOW using get-scope-context, and persist your verdict, reasoning, confidence, and SOW citation via save-scope-verdict.`

---

## 6. Step 5 — End-to-End Verification Walkthrough for Judges

### Test 1: In-Scope Ticket Verification (`IN_SCOPE`)
1. Click **+ Create** in Jira and create a **Story** in your configured project:
   * **Summary:** `Domestic UPI Payment Rails Integration`
   * **Description:** `Integrate domestic UPI real-time peer-to-peer and merchant payment rails per SOW Section 2.`
   * **Story Points:** `13` *(if not shown on the Create modal, set it in the right-hand Details panel after opening the ticket)*.
2. Open the issue and view **ScopeShield — Scope & Margin Guard** (under **View app actions** or expanded inline).
3. Verify:
   * Green **`In-Scope Deliverable`** verdict badge.
   * **Ticket Impact:** **`$10,400`** (`13 Story Pts`), healthy budget utilization bar, positive projected margin, SOW deliverables citation, and the **`Teamwork Graph SOW Context` (`TWG GRAPHQL`)** card listing the Confluence **SOW Owner(s)**.

### Test 2: Live Scope Creep & Margin Breach Detection (`OUT_OF_SCOPE`)
1. Click **+ Create** in Jira and create a new **Story**:
   * **Summary:** `Add International SWIFT Wire Transfer`
   * **Description:** `Support cross-border international SWIFT wire transfers and multi-currency FX conversions to US and European bank accounts.`
   * **Story Points:** `20`
2. Open the ticket and wait ~3–5 seconds for ScopeShield's automatic trigger evaluation (or click the **Re-run (`🔄`)** icon if Story Points were added right after creation).
3. Verify:
   * Red **`Scope Creep Detected (Out of Scope)`** alert (`95% Confidence`).
   * **Ticket Impact:** **`$16,000`** (`20 Story Pts`), updated **Total Committed** and **Budget Utilization** bar, margin breach warning, and SOW boundary citation (`Section 3.1`).

### Test 3: Atlassian Rovo Agent Live Audit *(Sites with Rovo Enabled)*
1. On your `Add International SWIFT Wire Transfer` ticket, click **Ask Rovo** / **Open Rovo Chat**.
2. Switch the agent to **`ScopeShield SOW Auditor (Jira)`** and select or send:
   `Audit this Jira ticket against our Confluence SOW`
3. Verify:
   * Rovo invokes **Get Scope Context & SOW**, inspects the ticket against SOW Section 3.1, and presents a confirmation card for **Save Scope Verdict** (`OUT_OF_SCOPE`, SOW citation `Section 3.1 — Explicit Out-of-Scope Exclusions`, and detailed audit reasoning).
   * Click **Confirm selected** and refresh the Jira ticket.
   * Confirm the **ScopeShield — Scope & Margin Guard** panel now displays **`100% Confidence`**, Rovo's exact SOW citation, and **`Audited by: Atlassian Rovo Agent (Customer-Billed Rovo Credits)`**.

### Test 4: 1-Click Connected Governance (`Flag & Hold` + `Draft Change Order`)
Inside the **ScopeShield — Scope & Margin Guard** panel on the out-of-scope ticket:
1. Click **Flag & Hold Ticket**:
   * Verify Jira applies the **`scopeshield-hold`** label, posts a ScopeShield Governance Hold comment, and updates the panel badge to **`ON HOLD`** / **`✓ Ticket Held for Scope`** (preserving Rovo's verdict and citation).
2. Click **Draft Change Order in Confluence**:
   * Verify ScopeShield generates a child page nested under your Confluence SOW titled `[Change Order] <KEY>: Add International SWIFT Wire Transfer` with pre-populated **Scope Deviation Analysis**, **Financial & Capacity Impact** table, and Section 3 **Governance, SOW Owners & Sign-Off** (pre-filled with Teamwork Graph SOW Owner accountability + sign-off lines), and posts the link in Jira comments.
3. Click **View Change Order in Confluence →** to inspect the live Confluence page.

### Test 5: Portfolio Margin & Scope Radar
1. Return to **Project settings → ScopeShield Budget & SOW** and switch to the **Project Margin & Scope Radar** tab.
2. Click **Scan Project Backlog** (or **Refresh Radar**).
3. Verify:
   * Top KPI cards show **Approved Budget**, **Total Committed**, **Projected Gross Margin**, and **Out-of-Scope Caught** (`$16,000`).
   * The governance table shows the evaluated backlog, displaying `OUT OF SCOPE`, status `HELD`, and a clickable **View Confluence Page** link to the drafted Change Order.

---

## 7. Troubleshooting for Judges

| Symptom | Cause & Fix |
| :--- | :--- |
| **Test Connection** fails with HTTP 403 / 404 | ScopeShield must be installed into **both Confluence and Jira** on the same site via the installation link, and the SOW page must be **published** (not an unpublished draft) in a non-restricted space. |
| Issue Panel shows **UNCONFIGURED** | Open **Project settings → ScopeShield Budget & SOW**, paste your SOW URL/ID, click **Test Connection**, and click **Save Configuration**. |
| Ticket Cost displays **`$0`** despite Story Points entered | Your project may use a different custom field ID for Story Points (e.g., `customfield_10031` instead of `customfield_10016`). Verify the ID at `/rest/api/3/field`, update **Story Points Custom Field ID** in ScopeShield settings, save, and click **Re-run (`🔄`)**. |
| Issue Panel stays on loading spinner after ticket creation | The background trigger may have run before Story Points were saved. Wait ~3–5 seconds or click the **Re-run (`🔄`)** button in the top-right of the ScopeShield panel. |
| **`Ask Rovo`** doesn't show **`ScopeShield SOW Auditor`** | Ensure Rovo is active on your site (Standard/Premium/Enterprise or demo sandbox with Rovo credits) and click **Change agent** in the Rovo drawer to switch from the default Rovo assistant to **`ScopeShield SOW Auditor (Jira)`**. |
| **`Draft Change Order`** fails after moving the SOW page | Re-run **Test Connection** in Project Settings so `confluenceSpaceId` updates cleanly, then click **Save Configuration**. |
