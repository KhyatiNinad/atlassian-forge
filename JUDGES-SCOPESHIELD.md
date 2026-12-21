# ScopeShield — Judge Setup, Installation & Testing Guide

This guide provides step-by-step instructions for installing, configuring, and verifying **ScopeShield** in a fresh Atlassian Cloud judging environment (**Jira Cloud + Confluence Cloud**).

---

## 1. Prerequisites & Required Integrations

Before setting up ScopeShield, ensure your judge environment includes:

1. **An Atlassian Cloud Site (`https://<your-site>.atlassian.net`)** with **both products active** on the same site:
   - **Jira Software / Jira Cloud** (Free, Standard, Premium, or Enterprise)
   - **Confluence Cloud** (Free, Standard, Premium, or Enterprise)
   - *Note:* ScopeShield runs natively on Atlassian Forge (`nodejs22.x`). On sites **with Atlassian Rovo enabled** (Standard/Premium/Enterprise or Atlassian Demo sites), the **ScopeShield SOW Auditor** Rovo Agent is also available automatically in Rovo Chat and Jira Automation. On **Free** sites without Rovo credits, ScopeShield still works 100% via its Jira Issue Panel, Project Settings, and background triggers.
2. **Site Administrator Permissions:** You must be a Jira & Confluence administrator on `<your-site>.atlassian.net` to install Forge apps and configure Project Settings.
3. *(Only if deploying from source instead of using an installation link)*:
   - **Node.js 22.x** and `npm`
   - **Atlassian Forge CLI** (`npm install -g @forge/cli` or `npx forge`), logged in via `forge login` with an Atlassian API token.

---

## 2. Installing ScopeShield (Choose Option A or Option B)

ScopeShield integrates across **Jira Cloud** and **Confluence Cloud**. It **must be installed on both products** on your site so Jira can read Confluence SOW pages and create nested Confluence Change Order pages.

### Option A: Install via Pre-Deployed Forge Distribution Link
1. Open the ScopeShield **Installation Link** provided on the hackathon submission page.
2. Select your Atlassian Cloud site (`https://<your-site>.atlassian.net`).
3. Ensure **both Jira and Confluence** are selected/authorized when prompted to grant app scopes.
4. Confirm installation. Verify ScopeShield appears under **Jira → Apps → Manage your apps** and **Confluence → Apps**.

### Option B: Deploy & Install from Source (`github.com/khyatim02/ScopeShield`)
1. **Clone & install dependencies:**
   ```bash
   git clone https://github.com/khyatim02/ScopeShield.git
   cd ScopeShield
   npm install
   npm install --prefix static/issue-panel
   npm install --prefix static/project-settings
   ```
2. **Build the React Custom UI bundles:**
   ```bash
   npm run build
   ```
   *(Builds `static/issue-panel/build` and `static/project-settings/build`.)*
3. **Register & Deploy to your Forge Developer Space:**
   *(Skip `forge register` if deploying under your own existing App ID in `manifest.yml`; otherwise run `forge register` first so `app.id` belongs to your Atlassian account.)*
   ```bash
   npx forge login
   npx forge deploy -e production --approve MAJOR_VERSION_RULE
   ```
   *(`--approve MAJOR_VERSION_RULE` acknowledges the `core:llm` module declared in `manifest.yml`.)*
4. **Install into BOTH Jira and Confluence on your test site:**
   ```bash
   npx forge install -e production -s <your-site>.atlassian.net -p jira --confirm-scopes
   npx forge install -e production -s <your-site>.atlassian.net -p confluence --confirm-scopes
   ```
5. **Run Local Automated Unit Verification (Optional Sanity Check):**
   ```bash
   node test/verifyScopeAnalyzer.js
   ```
   Expected result: `ALL UNIT TESTS PASSED SUCCESSFULLY! (100%)` (`7/7` checks pass, including unit verification for all 4 Rovo Actions and Rovo verdict preservation across Hold label updates).

### Permissions & Modules Used by ScopeShield (`manifest.yml`)
- **Eligibility:** **Runs on Atlassian** (zero external egress — all compute, storage, and AI stay inside Atlassian Cloud)
- **Jira:** `read:jira-work`, `write:jira-work`
- **Confluence:** `read:confluence-content.all`, `write:confluence-content`, `read:page:confluence`, `write:page:confluence`, `read:space:confluence`
- **Storage & Compute:** `storage:app` (`@forge/kvs`, zero external database), `nodejs22.x`
- **AI & Governance Modules:** `rovo:agent` (`ScopeShield SOW Auditor`) + 4 Forge `action` modules (`get-scope-context`, `save-scope-verdict`, `hold-issue-for-scope`, `draft-change-order`)

---

## 3. Zero-Egress Governance & Rovo Agent Integration

ScopeShield works **out of the box with zero API keys and zero external network calls**:
- **Automatic Background Core (`Runs on Atlassian`, `$0` Cost):** Background Jira triggers (`avi:jira:created:issue`, `avi:jira:updated:issue`) evaluate tickets deterministically against the linked Confluence SOW and compute exact dollar cost, utilization, and gross margin at zero token cost.
- **Atlassian Rovo Agent (`ScopeShield SOW Auditor` — Customer Site Rovo Credits):**
  - Available automatically on any site with **Atlassian Rovo** active (no API keys needed; billed strictly to the host site's Rovo credit pool).
  - **Interactive Rovo Chat:** Open any Jira issue, open **Ask Rovo / Rovo Chat**, select **`ScopeShield SOW Auditor (Jira)`**, and click *"Audit this Jira ticket against our Confluence SOW"*. Rovo reads the ticket & SOW via `get-scope-context`, reasons against exclusions, writes the verdict via `save-scope-verdict` (immediately refreshing the Issue Panel & Scope Radar), and can run `hold-issue-for-scope` or `draft-change-order`.
  - **Automated Jira Automation Rule (Optional):** Under **Project/Space Settings → Automation**, create a rule (*When Issue Created/Updated → Use Rovo agent: `ScopeShield SOW Auditor`*) for zero-touch Rovo AI triage on every new ticket.

---

## 4. Confluence & Jira Environment Configuration

Follow these three steps before testing tickets:

### Step 4.1: Create the Baseline SOW Page in Confluence
1. Go to `https://<your-site>.atlassian.net/wiki/home`.
2. Open or create a Confluence Space (e.g., `Software Development`).
3. Create and publish a new page titled:  
   **`Mobile Banking MVP — UPI Payments Only (SOW v1.0)`**
4. Paste the following sample Statement of Work content and click **Publish**:

   ```text
   Statement of Work (SOW v1.0): Mobile Banking MVP — UPI Payments Only
   Client: FinPay Digital Bank | Delivery Partner: ScopeShield Consulting

   Approved Project Budget: $40,000 USD
   Total Capacity Cap: 50 Story Points
   Blended Hourly Rate: $100 / hour (8 hrs/point = $800/point)
   Target Gross Margin: 35%

   Section 2 — Approved In-Scope Deliverables
   - Customer onboarding and VPA / UPI handle registration
   - Domestic UPI peer-to-peer and merchant QR code scanner payments
   - NPCI callback handling, transaction history, and digital receipts
   - User authentication and domestic bank transfers

   Section 3.1 — Explicit Out-of-Scope Exclusions
   - International payments, SWIFT wire transfers, cross-border FX settlement
   - Cryptocurrency wallets, Bitcoin/Ethereum/Web3 integrations
   - CRM sync integrations (Salesforce, HubSpot) and full UI/Flutter rewrites
   ```

5. Copy the **full page URL** (or numeric page ID after `/pages/<PAGE_ID>/...`) from your browser address bar.

---

### Step 4.2: Confirm Your Jira Project's Story Points Field ID
1. Create or open a Jira Software project (e.g., key `SCRUM` or `PAY`).
2. Ensure the **Story Points** (or **Story point estimate**) field is visible on the Issue Create/View layout (**Project Settings → Issue types / Layout**).
3. Identify the field ID:
   - **Company-managed Jira Software projects** typically use `customfield_10016` (ScopeShield's default).
   - **Team-managed projects** sometimes use a different ID (e.g., `customfield_10036` or `customfield_10028`).
   - *Quick check:* Open `https://<your-site>.atlassian.net/rest/api/3/field` in a logged-in tab and search (`Ctrl+F`) for `"Story point"` to confirm the exact `customfield_XXXXX` `id`.

---

### Step 4.3: Configure ScopeShield in Jira Project Settings
1. In your Jira project sidebar, navigate to **Project settings** (or **Space settings** in updated Jira navigation) → **ScopeShield Budget & SOW**.
2. On the **Baseline & SOW Configuration** tab, enter:
   - **Approved Project Budget ($ USD):** `40000`
   - **Capacity Cap (Story Points):** `50`
   - **Blended Hourly Rate ($/hr):** `100`
   - **Hours per Story Point:** `8`
   - **Target Gross Margin (%):** `35`
3. Under **2. Teamwork Graph & SOW Source-of-Truth**:
   - Paste your Confluence SOW **Page URL or Page ID** into **Confluence SOW Page ID or URL**.
   - Click **Test Connection**. Confirm you see a green success banner displaying the **Linked Title** and **Space ID**.
   - Confirm **Story Points Custom Field ID** (`customfield_10016` or the ID verified in Step 4.2).
   - Select **AI Engine Provider** (`Auto-Detect` works with zero external setup).
4. Click **Save Configuration**.

---

## 5. Judge Verification Walkthrough (End-to-End Test Plan)

Once configured, execute these four scenarios to verify every core ScopeShield feature:

### Scenario 1: In-Scope Ticket Verification (`IN_SCOPE`)
1. Click **+ Create** in Jira's top navigation bar.
2. Create a **Story** in your configured project:
   - **Summary:** `Implement QR code scanner for UPI payments`
   - **Description:** `Support VPA validation and merchant UPI QR code scanning per SOW Section 2.`
   - **Story Points:** `5`
3. Open the newly created Jira issue and expand **ScopeShield — Scope & Margin Guard** in the main issue view.
4. **Expected Result:**
   - Green **`In-Scope Deliverable`** verdict badge.
   - Ticket Impact = **`$4,000`** (`5 pts × 8 hrs × $100/hr`), healthy budget burn gauge, and SOW citation.

### Scenario 2: Live Scope Creep & Margin Breach Detection (`OUT_OF_SCOPE`)
1. Click **+ Create** in Jira.
2. Create a new **Story**:
   - **Summary:** `Add International SWIFT Wire Transfer`
   - **Description:** `Support cross-border international SWIFT wire transfers and multi-currency FX conversions.`
   - **Story Points:** `20` *(if created before setting points, open the ticket, set Story Points to `20`, and click the panel's refresh icon)*.
3. Open the issue and wait a few seconds for the automatic Forge `avi:jira:created:issue` / `updated:issue` trigger evaluation to complete.
4. **Expected Result:**
   - Red **`Scope Creep Detected (Out of Scope)`** alert (`95% Confidence`).
   - Ticket Impact = **`$16,000`** (`20 pts`), pushing total committed spend & budget utilization gauge cleanly past baseline (or showing exact updated project utilization/margin).
   - Cites **`Section 3.1 — Supported Payment Rails (Domestic UPI Only)`**.

### Scenario 3: 1-Click Connected Governance Actions
Inside the **ScopeShield — Scope & Margin Guard** panel on the `Add International SWIFT Wire Transfer` issue:
1. Click **Flag & Hold Ticket**.
   - **Expected Result:** Jira adds the **`scopeshield-hold`** label to the ticket, posts a ScopeShield Hold comment, and updates the panel button state to `✓ Ticket Held for Scope`.
2. Click **Draft Change Order in Confluence**.
   - **Expected Result:** ScopeShield creates a child page under your Confluence SOW titled `[Change Order] <KEY>: Add International SWIFT Wire Transfer` with pre-filled scope deviation analysis, dollar impact table, and sponsor sign-off lines, posts the Confluence link as a Jira comment, and turns the button into **View Change Order in Confluence →**.
3. Click **View Change Order in Confluence →** to confirm seamless cross-product navigation.

### Scenario 4: Portfolio Margin & Scope Radar
1. Return to **Project settings → ScopeShield Budget & SOW** and switch to the **Project Margin & Scope Radar** tab.
2. Click **Scan Project Backlog** (or **Refresh Radar**).
3. **Expected Result:**
   - KPI cards show **Approved Budget**, **Total Committed**, **Projected Gross Margin**, and **Out-of-Scope Caught** (`$16,000`).
   - The governance table lists evaluated tickets, showing `OUT OF SCOPE`, status `HELD`, and a clickable **View Confluence Page** link to the drafted Change Order.

### Scenario 5: Atlassian Rovo Agent Audit *(Sites with Rovo Enabled)*
1. On a Rovo-enabled site, open your Jira issue (`Add International SWIFT Wire Transfer`) and click **Ask Rovo** / **Rovo Chat** in the top navigation bar.
2. Switch agent to **`ScopeShield SOW Auditor`** and click **`Audit this Jira ticket against our Confluence SOW`**.
3. **Expected Result:**
   - Rovo calls **`get-scope-context`** to load the issue, financial metrics, and SOW excerpt, evaluates the ticket using **the site's Rovo credits**, and persists the verdict via **`save-scope-verdict`**.
   - Refreshing the Jira Issue Panel displays `Audited by: Atlassian Rovo Agent (Customer-Billed Rovo Credits)`.
   - Asking Rovo to hold the ticket or draft a Change Order invokes **`hold-issue-for-scope`** or **`draft-change-order`** cleanly.

---

## 6. Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| **`Test Connection` fails with HTTP 403 / 404** | App is not installed on Confluence or page is restricted | Ensure ScopeShield is installed on **both Jira and Confluence** (`forge install -p confluence`), and confirm the SOW page is published (not an unpublished draft) in a non-restricted space. |
| **Issue Panel shows `UNCONFIGURED`** | Baseline not saved in Project Settings | Open **Project settings → ScopeShield Budget & SOW**, run **Test Connection**, and click **Save Configuration**. |
| **Ticket Cost displays `$0` despite points entered** | Project uses a non-default Story Points custom field ID | Check `/rest/api/3/field` for your project's `"Story point"` field ID, update **Story Points Custom Field ID** in ScopeShield settings, save, and click re-analyze (`↻`). |
| **Panel stays on loading spinner after ticket creation** | Jira trigger ran before points were edited or took >2s | Wait 3–5 seconds or click the **Re-analyze (`↻`)** button in the top-right of the ScopeShield panel. |
| **`Draft Change Order` fails after manually moving SOW** | Missing `confluenceSpaceId` in saved config | Re-run **Test Connection** on the SOW URL and click **Save Configuration**. |
