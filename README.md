# BizPulse PRO — 5-in-1 Smart SME Operations Terminal

**Event:** Presidency University Programming Club — Hackathon Week 1  
**Live Demo:** `https://<your-github-username>.github.io/<your-repo-name>/` *(Update with your GitHub Pages link)*  
**Tech Stack:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+), Chart.js, Browser `localStorage`

---

## 1. Who Faces Each of the Five Problems, and Why Is It Critical?

Small and Medium Enterprises (SMEs), retail shopkeepers, wholesalers, and independent e-commerce founders across Bangladesh face these five daily operational bottlenecks:

1. **Cash Flow (Customers Pay Late):**  
   * **Who faces it:** B2B suppliers, local distributors, and retail shops selling goods on credit (*baki*).  
   * **Why it is critical:** Even profitable businesses collapse if cash is stuck in unpaid invoices. Without liquidity on hand, owners cannot pay rent, staff salaries, or restock suppliers on time.

2. **Inventory (Stock Runs Out):**  
   * **Who faces it:** Grocery stores, pharmacies, stationery shops, and online sellers tracking stock manually in notebooks.  
   * **Why it is critical:** When fast-moving items silently hit zero, customers walk away to competitors, causing immediate revenue loss and damaged customer trust.

3. **Pricing (Sales Do Not Cover Costs):**  
   * **Who faces it:** Manufacturers, food startups, and small retailers who price products based only on raw material cost while ignoring fixed monthly overheads (rent, utilities, salaries).  
   * **Why it is critical:** Selling high volumes below the true break-even price multiplies losses with every sale.

4. **Sales (Leads Are Forgotten):**  
   * **Who faces it:** Shop owners and social-commerce sellers who jot customer phone numbers and price inquiries on loose paper slips or chat threads.  
   * **Why it is critical:** Interested buyers rarely convert on the first interaction. Forgetting to follow up hands warm sales directly to competitors.

5. **Customers (Complaints Are Missed):**  
   * **Who faces it:** Growing retail and online businesses receiving dozens of daily messages across WhatsApp, Facebook, and phone calls.  
   * **Why it is critical:** Urgent complaints (broken or delayed orders) get buried under routine questions. An ignored angry customer leaves negative reviews and never returns.

---

## 2. How Does BizPulse PRO Solve Each Problem?

BizPulse PRO unifies all five solutions inside a single **Binance-inspired dark & gold operations terminal** with a live top ticker bar, an **SME Health Score (0–100)**, a real-time **AI Action Queue**, bilingual **English / বাংলা** support, and one-click **CSV report export**:

1. **01. Cash Flow — Invoice & Overdue Cash Tracker:**  
   Tracks every customer invoice, flags overdue payments in red with days delayed, calculates **Total Owed**, **Overdue**, and **Collected** balances in real time, and lets owners mark invoices paid in one click.

2. **02. Inventory — Real-Time Stock & Reorder Alerts:**  
   Monitors SKU quantities with visual stock bars, simulates live sales (`-1 Sale`) and restocks (`+10 Restock`), and triggers an immediate red **`REORDER`** alert badge whenever stock drops to or below the minimum threshold.

3. **03. Pricing — Smart Pricing & Break-Even Terminal:**  
   Calculates recommended selling prices from unit variable cost and target profit margin, computes exact **Net Profit/Unit**, **Break-Even Volume (units)**, and **Break-Even Revenue (Tk)**, warns against loss-making prices, and plots an interactive **Total Sales vs. Total Costs** intersection chart.

4. **04. Sales Leads — Customer Lead & Follow-Up Desk:**  
   Logs prospective buyers with phone numbers and product notes, pins uncontacted buyers under **`FOLLOW UP`**, and updates pipeline counts when marked **`CONTACTED`**.

5. **05. Support — Smart Complaint Finder & Draft Assistant:**  
   Scans incoming customer messages (in both **English and বাংলা**) using keyword sentiment triage to classify them as **`COMPLAINT`**, **`QUESTION`**, or **`PRAISE`**, pins complaints to the top, and generates a tailored, copy-ready reply draft.

---

## 3. Which Stack and AI Models or Tools Did You Use, and for What?

### Technology Stack
* **HTML5 & Vanilla JavaScript (ES6+):** Core single-page application logic, state management, sentiment triage engine, and CSV export.
* **Tailwind CSS (via CDN):** Responsive dark-mode financial terminal layout (`#0B0E11` obsidian & `#FCD535` gold palette).
* **Chart.js (via CDN):** Dynamic line-chart rendering for the Break-Even intersection graph.
* **Browser `localStorage`:** Zero-backend client-side persistence so user changes survive page refreshes, paired with a **Reset Demo** button.

### AI Assistance Disclosure & Third-Party Credits (Rules #3 & #4)
* **AI Tools Used:** Google Gemini was used to brainstorm the SME terminal architecture, structure the bilingual UI strings, and refine the Chart.js break-even visualization and CSS styling. All business formulas, state logic, and test cases were reviewed, tested, and verified by the author.
* **Third-Party Libraries & Fonts Credited:**
  * [Tailwind CSS](https://tailwindcss.com) (Utility styling framework)
  * [Chart.js](https://chartjs.org) (Break-even canvas visualization)
  * [Google Fonts](https://google.com) (`Inter`, `JetBrains Mono`, and `Hind Siliguri` for Bangla typography)
* **Data Privacy (Rule #5):** Zero API keys, passwords, or real customer personal data are included. All pre-loaded records use synthetic placeholder data (`Delta Traders (Demo)`, `01700-000001`, etc.).

---

## 4. How Is the Website Run and Tested?

### How to Run
1. **Option A (Live Link):** Open the deployed GitHub Pages URL in any modern web browser.
2. **Option B (Local):** Download or clone this repository and double-click `index.html` to open it directly in Chrome, Edge, Firefox, or Safari—no server or `npm install` required.

### End-to-End Test Examples (One Per Problem)

| Module | Test Input / Action | Expected & Verified Result |
| :--- | :--- | :--- |
| **1. Cash Flow** | Add invoice `"Metro Mart"` for `Tk 7,000` with status `OVERDUE`, then click **Mark Paid**. | **Overdue** increases by `Tk 7,000` and flags red; clicking **Mark Paid** moves `Tk 7,000` into **Collected** and updates the top KPI ticker. |
| **2. Inventory** | Select `"Notebooks (A4 Ruled)"` (Qty: `4`, Reorder ≤ `10`) and click **+10 Restock**. | Quantity updates to `14`, progress bar turns green, and status switches from **`REORDER`** to **`OK`**. |
| **3. Pricing** | Enter Unit Cost = `Tk 50`, Monthly Fixed Cost = `Tk 10,000`, Selling Price = `Tk 100`. | Displays **Net Profit/Unit = `Tk 50`**, **Break-Even Volume = `200 units`**, and plots the green Sales line crossing the red Cost line at `200u`. |
| **4. Sales Leads** | Record lead `"Buyer D"` (`01700-000004`, `"Bulk order inquiry"`), then click **Mark Contacted**. | Lead appears at the top with a gold **`FOLLOW UP`** badge; clicking **Mark Contacted** updates status to green **`CONTACTED`**. |
| **5. Support** | Submit message `"My order arrived broken and leaking!"` from `"Customer 1"`. | Auto-classified as **`COMPLAINT`**, pinned to top of inbox, and generates an apology + replacement draft in the reply panel. |

---

## 5. Limitations and What We Would Build Next

### Current Limitations
* **Local-Only Storage:** Data is stored in the browser's `localStorage`, meaning records do not sync automatically across multiple devices or staff members.
* **Rule-Based Triage:** Complaint detection uses curated English/Bangla keyword rules rather than a contextual Large Language Model (LLM), which can miss subtle sarcasm.
* **Manual Message Entry:** Customer messages and invoices are entered manually rather than pulled automatically from external channels.

### What We Would Build Next
1. **Cloud Multi-User Sync (Firebase / Supabase):** Enable real-time syncing across shop owner and staff mobile devices with role-based permissions.
2. **WhatsApp & Facebook Page API Integration:** Automatically ingest customer messages into the Support desk and send one-click payment/follow-up reminders via WhatsApp.
3. **LLM-Powered Bangla/English Copilot:** Connect a lightweight backend API proxy (keeping keys secure on the server) for context-aware complaint replies and cash-flow forecasting.
