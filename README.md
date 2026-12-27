# HisabKhata AI — Smart SME Operations Suite

**HisabKhata AI** is an all-in-one bilingual (English & Bengali) web application built for **Hackathon Week 1** to solve the five core operational challenges faced by small and medium-sized enterprises (SMEs).

* **Live Demo:** https://github.io
* **Source Repository:** https://github.com

---

## 1. Who Faces Each Problem & Why Is It Critical?

1. **Cash Flow (Late Customer Payments):**
   * **Who faces it:** Wholesalers, local distributors, freelancers, and service agencies selling on credit (*baki*).
   * **Why it is critical:** When cash remains locked in unpaid bills, profitable businesses run out of working capital to pay rent, staff wages, or suppliers.
2. **Inventory (Stockouts):**
   * **Who faces it:** Retail shops, pharmacies, online sellers, and cafes.
   * **Why it is critical:** Running out of high-demand items results in immediate lost revenue and drives loyal buyers to competitors.
3. **Pricing (Sales Fail to Cover Costs):**
   * **Who faces it:** New entrepreneurs, boutique manufacturers, and food businesses.
   * **Why it is critical:** Pricing products without accounting for both unit manufacturing costs and monthly fixed overhead causes silent losses on every sale.
4. **Sales (Forgotten Leads):**
   * **Who faces it:** B2B suppliers, consultants, real estate brokers, and local agencies.
   * **Why it is critical:** Relying on paper notes or memory leads to missed follow-ups and lost deals.
5. **Customer Support (Missed Complaints):**
   * **Who faces it:** E-commerce stores, delivery services, and subscription businesses.
   * **Why it is critical:** Urgent complaints buried inside everyday messages damage brand trust and cause permanent customer churn.

---

## 2. How HisabKhata AI Solves Each Problem

* **1. Invoice & Overdue Tracker (Cash Flow):** Tracks customer invoices in **Tk**, separates *Overdue*, *Pending*, and *Paid* statuses, and displays total overdue cash owed at the top of the dashboard.
* **2. Stock & Reorder Alert System (Inventory):** Monitors tracked items against minimum stock limits, lets owners simulate sales, and triggers instant low-stock warnings before shelves go empty.
* **3. Smart Price & Break-Even Calculator (Pricing):** Calculates recommended selling prices for any target profit margin alongside exact profit per unit, monthly break-even unit volume, and break-even revenue in **Tk**.
* **4. Customer Lead & Follow-Up Desk (Sales):** Stores buyer inquiries with scheduled follow-up dates and flags leads due today so no prospect is forgotten.
* **5. Smart Inbox & Complaint Triage Desk (Support):** Scans incoming messages to detect angry or urgent complaints, pins them to the top of the inbox, and generates a tailored reply ready to copy and mark resolved in one click.
* **Bilingual Accessibility:** Includes a one-click **বাংলায় দেখুন / English** toggle and a **Reset Demo** button for instant testing.

---

## 3. Tech Stack & AI Tools Used

* **Frontend:** HTML5, CSS3, and Vanilla JavaScript (ES6+) for zero-latency client-side calculations and state management.
* **Local Persistence:** Browser `localStorage` so records persist across refreshes without exposing backend credentials or API keys.
* **Where AI Helped:** AI assistance was used to design the unified 5-module SME workflow, structure the Bengali/English localization strings, and build the rule-based complaint triage and reply drafting templates. All code has been reviewed and verified by us.

---

## 4. How to Run & Test (One Example Per Problem)

### How to Run
1. Visit the live demo at https://github.io or open `index.html` directly in any modern browser.
2. Click **Reset Demo** in the top bar at any time to restore sample records.

### Test Examples (One Per Problem)
1. **Cash Flow:** Open **1. Cash Flow**, add an invoice for `Tk 5,000` with a past due date, and click **+ Add Invoice**. It is flagged as **Overdue** and updates the *Overdue Cash Alert* KPI card.
2. **Inventory:** Open **2. Inventory**, add a product with low stock (e.g., `5` units left with a `10`-unit reorder limit). The item immediately increments the **Need Reorder** counter.
3. **Pricing:** Open **3. Pricing**, set Unit Cost to `Tk 50`, Monthly Fixed Costs to `Tk 10,000`, and Selling Price to `Tk 100`. The calculator outputs **Profit / Unit: `Tk 50`**, **Break-Even: `200 units`**, and **Break-Even Revenue: `Tk 20,000`**.
4. **Sales Leads:** Open **4. Sales Leads**, save a buyer lead with today's follow-up date, and verify it increments **Follow Up Today**.
5. **Complaints:** Open **5. Support**, submit an urgent message (e.g., *"Damaged product delivered, need refund"*). It pins to the top of the inbox and generates a ready-to-copy apology response.

---

## 5. Limitations & What We Would Build Next

### Limitations
* **Single-Device Storage:** Uses browser `localStorage`, so data is not yet synced across multiple staff devices.
* **Keyword-Based Triage:** Complaint detection uses keyword rules rather than a live deep-learning model.

### What We Would Build Next
1. **Cloud Sync & Role-Based Login:** Add multi-user cloud storage so shop owners and managers can collaborate in real time.
2. **Automated SMS & WhatsApp Alerts:** Send automated payment reminders in Bengali and English for overdue invoices.
3. **Live LLM Integration:** Connect a secure server-side LLM API for nuanced Bengali/English sentiment scoring and custom reply drafting.
