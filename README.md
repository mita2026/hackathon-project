# BizPulse AI | Smart SME Business Command Center

**BizPulse AI** is an all-in-one, offline-ready web application designed to help Small and Medium Enterprises (SMEs) manage daily operations with clarity. Built as a single-page application with automatic browser persistence (`localStorage`), it solves five critical business problems in one unified dashboard—without requiring complex setup or external API keys.

---

## 1. Who Faces Each of the Five Problems, and Why Is It Critical?

Small business owners, local retailers, e-commerce sellers, and growing startups face these five operational challenges daily:

1. **Cash Flow (Customers Pay Late):**
   * **Who faces it:** B2B suppliers, wholesalers, freelancers, and retail businesses selling on credit.
   * **Why it is critical:** Even profitable businesses fail if cash is stuck in unpaid invoices. Without tracking overdue dates, owners lose visibility into how much money is owed and run out of working capital to pay rent, salaries, or suppliers.

2. **Inventory (Stock Runs Out):**
   * **Who faces it:** E-commerce merchants, shopkeepers, and product-based SMEs.
   * **Why it is critical:** Running out of best-selling items leads to lost sales, disappointed customers, and damaged brand trust. Manual notebook tracking often fails to warn owners before stock hits zero.

3. **Pricing (Sales Do Not Cover Costs):**
   * **Who faces it:** New entrepreneurs, home-based businesses, and manufacturers.
   * **Why it is critical:** Many small businesses set prices based only on raw material costs, forgetting fixed monthly overheads (rent, utilities, salaries). As a result, they lose money on every sale without knowing their true break-even volume.

4. **Sales (Leads Are Forgotten):**
   * **Who faces it:** Sales teams, service providers, and social-commerce sellers handling inquiries across phone calls and messages.
   * **Why it is critical:** Most sales require timely follow-ups. When prospective leads are scattered across notebooks or chat histories, high-intent buyers are forgotten and lost to competitors.

5. **Customers (Complaints Are Missed):**
   * **Who faces it:** Customer-facing retail and online businesses receiving high volumes of messages in both English and Bangla.
   * **Why it is critical:** Delayed or ignored complaints escalate into negative reviews, refund disputes, and permanent customer churn.

---

## 2. How Does BizPulse AI Solve Each Problem?

BizPulse AI brings all five solutions into a single unified command center with real-time alerts and a composite **Business Health Index**:

1. **Cash Flow & Overdue Invoice Tracker:**
   * Records customer invoices with due dates and payment status (`Paid` / `Unpaid`).
   * Automatically compares due dates against the current date, flags late unpaid invoices with a red **`OVERDUE`** badge, calculates total overdue receivables, and lets owners filter overdue accounts in one click.

2. **Inventory & Reorder Alert System:**
   * Tracks product quantities, unit prices, and custom reorder thresholds per SKU.
   * Automatically triggers a **`LOW STOCK • REORDER`** alert whenever quantity reaches or drops below the reorder level, with `+1` / `-1` quick adjustment buttons for instant stock updates.

3. **Smart Pricing & Break-Even Calculator:**
   * Calculates a sustainable selling price that covers unit variable cost, monthly fixed overhead, and target gross margin using standard unit-economics formulas:
     * `Suggested Price = (Variable Cost + Fixed Cost per Unit) ÷ (1 − Target Margin)`
     * `Break-Even Point = Monthly Fixed Costs ÷ (Suggested Price − Variable Cost)`
   * Displays exact break-even units, projected monthly net profit, and a visual cost-vs-profit ratio bar.

4. **Sales Lead & Follow-Up Tracker:**
   * Logs prospective buyers, contact details, product interest, pipeline stages (`New`, `Contacted`, `Interested`, `Converted`), and scheduled follow-up dates.
   * Automatically highlights leads whose follow-up date is today or past due with a **`DUE NOW`** indicator.

5. **Bilingual Complaint Triage & Auto-Reply:**
   * Analyzes incoming customer messages in **both English and Bangla** using rule-based sentiment keyword detection.
   * Automatically classifies urgent complaints (`URGENT` vs. `Normal`) and generates an empathetic, editable response draft with a one-click copy button.

* **Bonus Operational Tools:** Includes a **Business Expense Tracker** (to calculate real Net Profit), a **Local Rule-Based Business Advisor** (to query live metrics via natural prompts), **CSV Report Export**, and **Dark Mode**.
## 3. Which Stack and AI Models or Tools Did You Use, and for What?

### Tech Stack
* **HTML5 & Semantic Markup:** Structured the multi-module dashboard, forms, and accessible data tables.
* **CSS3 (Custom Properties, Flexbox, CSS Grid):** Built a responsive, modern UI with light/dark theme switching, status badges, and visual progress bars—with zero external CSS frameworks.
* **Vanilla JavaScript (ES6+):** Implemented real-time financial calculations, date comparisons, bilingual text triage, dynamic DOM rendering, CSV export, and `localStorage` auto-saving.

### AI Models & Tools Used (Transparency Disclosure)
* **Development Assistance (Google Gemini):** Used during development to structure the responsive CSS layout, refine unit-economics formulas, and organize clean modular JavaScript functions.
* **In-App Intelligence (Local Rule-Based Engine):** The built-in **Bilingual Complaint Triage** and **BizPulse Business Advisor** use deterministic JavaScript keyword matching and live state aggregation rather than external LLM APIs. This ensures zero API key exposure, complete data privacy, and instant offline performance.

---

## 4. How Is the Website Run and Tested? (With Examples per Problem)

### How to Run
1. Download or clone the repository containing `index.html`.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Firefox, or Safari). No server, database, or installation is required.
3. Click **"⚡ Load Demo Data"** in the top bar at any time to populate realistic SME test records, or add your own entries directly.

### Testing Guide & Sample Test Cases (One Example per Problem)

1. **Test 1 — Cash Flow (Overdue Detection):**
   * **Input:** Go to **01. Cash Flow & Invoices** → Add Customer: `Padma Enterprise`, Due Date: `5 days ago`, Amount: `28500`, Status: `Unpaid`.
   * **Expected Output:** The invoice automatically displays an **`OVERDUE`** badge, and the **Overdue Receivables** KPI card on the Overview dashboard increases by `৳28,500`.

2. **Test 2 — Inventory (Low-Stock Warning):**
   * **Input:** Go to **02. Stock & Inventory** → Add Product: `Premium Cotton Panjabi`, Current Qty: `4`, Reorder Level: `10`, Unit Price: `1450`.
   * **Expected Output:** Status immediately flags **`LOW STOCK • REORDER`**, adds an alert to the Priority Alerts panel, and updates the sidebar badge count.

3. **Test 3 — Smart Pricing & Break-Even:**
   * **Input:** Go to **03. Smart Pricing** → Enter Variable Cost: `120`, Target Gross Margin: `30%`, Monthly Fixed Costs: `15000`, Expected Monthly Sales: `250`.
   * **Expected Output:** Calculates Suggested Selling Price = **`৳257`**, Break-Even Point = **`110 units`**, and Projected Monthly Net Profit = **`৳19,286`**.

4. **Test 4 — Sales & Leads (Follow-Up Reminder):**
   * **Input:** Go to **04. Sales & Leads** → Add Lead: `Farhana Yasmin`, Contact: `01711-223344`, Interest: `50 pcs Event T-Shirts`, Follow-Up Date: `Today or yesterday`.
   * **Expected Output:** The row highlights with a **`DUE NOW`** badge and appears in the Overview **Action Items Today** counter.

5. **Test 5 — Customer Support (Bilingual Complaint Triage):**
   * **Input:** Go to **05. Customer Support** → Enter Customer: `সুমাইয়া আক্তার` and Message: `"পণ্যটি নষ্ট এসেছে, দ্রুত টাকা ফেরত চাই।"` (or click **Test Urgent English**).
   * **Expected Output:** Automatically classifies priority as **`URGENT`** and drafts a polite Bangla apology and resolution message ready to edit and copy.

## 5. What Are Its Limitations, and What Would You Build Next?

### Current Limitations
1. **Browser-Local Storage Only:** Data is stored in the user's browser (`localStorage`), meaning records do not automatically sync across multiple devices or team members.
2. **Rule-Based Text Triage:** The complaint analyzer and business advisor rely on predefined English/Bangla keywords rather than deep contextual natural language understanding.
3. **Manual Data Entry:** Invoices, stock adjustments, and customer messages must currently be entered manually rather than imported automatically from POS systems or social media pages.

### What We Would Build Next (Future Roadmap)
1. **Cloud Database & Multi-User Authentication:** Migrate storage to Firebase or Supabase so business owners and staff can collaborate in real time across mobile and desktop devices.
2. **Direct WhatsApp, Facebook & Email Integration:** Automatically fetch customer inquiries and complaints from Facebook Messenger/WhatsApp Business APIs and send one-click payment reminders.
3. **LLM-Powered Contextual Copilot:** Integrate a lightweight AI API (with user-controlled privacy settings) for nuanced sentiment analysis, Bangla-English code-mixed replies, and predictive demand forecasting.
4. **PDF Invoice & Receipt Generator:** Allow one-click generation of branded PDF invoices with QR payment links (bKash/Nagad/Bank) to speed up cash collection.

---

### Credits & Compliance
* Built from scratch using standard HTML5, CSS3, and Vanilla JavaScript for **Hackathon Week 1**.
* Contains **zero** hardcoded API keys, passwords, or real personal customer data (all preloaded records are fictional demo entries).

