# ⚡ BizPulse AI — SME Business Command Center

**Live Demo:** [https://github.io](https://github.io)  
**Currency & Context:** Bangladeshi Taka (`৳` BDT) • Bilingual (`English` & `বাংলা`)

BizPulse AI is an all-in-one, offline-ready web command center built for small and medium enterprises (SMEs) in Bangladesh. It solves five critical operational bottlenecks—late invoice payments, unexpected stockouts, underpriced products, forgotten sales leads, and missed customer complaints—inside a single responsive dashboard.

---

## 1. Who Faces Each Problem & Why It Is Critical

Small retail shops, wholesalers, e-commerce sellers, and local distributors (such as neighborhood grocery suppliers, boutique stores, and wholesale traders in Dhaka) manage daily operations using scattered notebooks (*khata*), memory, or disconnected spreadsheets.

1. **Cash Flow (Customers Pay Late):** Wholesale and B2B SMEs frequently sell goods on credit. Without automated due-date tracking, owners lose visibility into who owes money and for how long, causing severe working-capital shortages even when sales look profitable on paper.
2. **Inventory (Stock Runs Out):** Fast-moving items often sell out before owners realize stock is low. Stockouts directly result in lost daily revenue and push loyal buyers toward competitors.
3. **Pricing (Sales Do Not Cover Costs):** Many small business owners set prices by adding a flat markup to raw material cost while forgetting monthly fixed overhead (shop rent, staff salaries, electricity, delivery packaging). As a result, they lose money on every unit sold without noticing until month-end.
4. **Sales (Leads Are Forgotten):** Inquiries arriving via phone calls, WhatsApp, or walk-ins are rarely logged with follow-up dates. High-intent buyers slip through the cracks simply because no one called them back on time.
5. **Customers (Complaints Are Missed):** Angry messages about late deliveries or damaged items get buried in busy inboxes. Delayed or poorly worded responses lead to refund disputes, negative word-of-mouth, and lost repeat business.

---

## 2. How BizPulse AI Solves Each Problem

All five modules live on a single screen and feed into a real-time **Business Health Score (`0–100`)** and **Priority Alert Banner** at the top of the dashboard:

* **Module 1 — Cash Flow & Overdue Payment Tracker:** Records customer invoices with due dates and BDT (`৳`) amounts. Any unpaid invoice whose due date is earlier than today's system date is automatically flagged in red as **OVERDUE**, with instant filtering (`All`, `Overdue Only`, `Unpaid`) and one-click settlement (`Mark Paid`).
* **Module 2 — Stock & Reorder Alert System:** Tracks current stock quantity, unit price, and a custom reorder threshold per SKU. Whenever stock drops to or below the threshold, a **REORDER NOW** alert triggers automatically. Includes `-1 Sale` and `+5` buttons to simulate live inventory movement.
* **Module 3 — Smart Pricing & Break-Even Calculator:** Computes a sustainable selling price that covers both variable unit costs and monthly fixed overhead while preserving the target gross margin:
  $$\text{Suggested Selling Price} = \frac{\text{Variable Cost} + (\text{Monthly Fixed Costs} \div \text{Expected Monthly Units})}{1 - \text{Target Margin \%}}$$
  $$\text{Break-Even Units} = \left\lceil \frac{\text{Monthly Fixed Costs}}{\text{Suggested Selling Price} - \text{Variable Cost}} \right\rceil$$
  It also visualizes break-even progress and projected monthly net profit in real time.
* **Module 4 — Sales Lead & Follow-Up Tracker:** Logs prospects with phone numbers, product interest, estimated deal value (`৳`), and scheduled follow-up dates. Leads due today or earlier are highlighted with a **DUE NOW** badge until marked `Converted`.
* **Module 5 — Bilingual Complaint Triage & Auto-Reply:** Uses bilingual keyword pattern matching (English and বাংলা) to detect urgent complaints (`late`, `broken`, `refund`, `নষ্ট`, `দেরি`, `ফেরত`, etc.), prioritizes them as **URGENT COMPLAINT**, and generates an editable, empathetic response ready to copy in one click.
* **Local Rule-Based Business Advisor:** Answers operational questions (e.g., *"Which invoices are overdue?"*, *"Which products need reorder?"*) by querying live browser records directly without requiring external API keys.

---

## 3. Tech Stack & AI Disclosure

* **Frontend Stack:** Semantic HTML5, CSS3 (Custom Properties, CSS Grid/Flexbox, responsive light/dark themes), and Vanilla JavaScript (ES6+).
* **Data Persistence & Export:** Browser `localStorage` for instant auto-save across sessions, plus client-side CSV report generation (`Export CSV`) and one-click `Reset Demo`.
* **AI & Automation Used:**
  * **In-App Intelligence:** The Complaint Triage engine and BizPulse Business Advisor use deterministic, local rule-based natural language matching (regex keyword detection + Unicode Bangla script detection) so the app works 100% offline with zero exposed API keys.
  * **AI Development Assistance (Rule 3 Disclosure):** An AI coding assistant (Google Gemini) was used to help structure the single-file CSS/JavaScript architecture, refine bilingual (`English`/`বাংলা`) UI copy, and verify edge-case handling in the break-even formulas. All code logic, data models, and UI workflows were reviewed, tested, and customized by the author.

---

## 4. How to Run & Test (With Examples)

### Running Locally or Online
1. **Online:** Open [https://github.io](https://github.io) in any modern web browser.
2. **Locally:** Clone or download this repository and open `index.html` directly in Chrome, Edge, or Firefox (no build step, server, or `npm install` required).

### Verification Test Cases (One Per Problem)

| Problem Module | Test Input / Action | Expected Result |
| :--- | :--- | :--- |
| **1. Cash Flow** | Add invoice for `"Dhaka Mart"`, Amount `৳15000`, Due Date = **yesterday**, Status = `Unpaid`. | Automatically displays a red **`OVERDUE`** badge and adds `৳15,000` to the top **Overdue Amount** KPI card. |
| **2. Inventory** | On `"Premium Miniket Rice"` (`6` in stock, limit `12`), or on any healthy SKU, click **`-1 Sale`** until stock `<=` limit. | Stock status changes from `HEALTHY` to **`REORDER NOW`** and increments **Low Stock Items** in the top KPI bar. |
| **3. Pricing** | Enter Variable Cost = `৳120`, Target Margin = `30%`, Fixed Costs = `৳15,000`, Expected Units = `250`. | Outputs **Suggested Sell Price: `৳257`**, **Break-Even Point: `110 units`**, and **Est. Monthly Profit: `৳19,286`**. |
| **4. Sales Leads** | Add lead `"Nadia Sultana"`, Value `৳20000`, Follow-Up Date = **today's date**. | Flagged immediately with a red **`DUE NOW`** badge and increments **Follow-Ups Due** in the overview. |
| **5. Support** | Click **`😡 জরুরি বাংলা অভিযোগ টেস্ট`** and click **`🔍 Analyze & Draft Reply`**. | Classified as **`URGENT COMPLAINT`** and generates a polite Bangla apology/replacement draft ready to copy. |

---

## 5. Limitations & Future Roadmap

### Current Limitations
* **Single-Browser Storage:** Records are stored in the user's local browser (`localStorage`), meaning data does not automatically sync across multiple devices or staff members.
* **Rule-Based Triage:** The complaint detector relies on keyword patterns rather than contextual sentiment embeddings, so subtle sarcasm may be classified as a general inquiry.
* **Simulated Demo Records:** Preloaded entries use fictional placeholder names and numbers in compliance with hackathon privacy rules.

### What We Would Build Next
1. **Cloud Sync & Multi-User Roles:** Connect to a lightweight backend (e.g., Supabase or Firebase) with owner/staff login roles so shop managers and delivery riders update stock and invoices in real time.
2. **bKash / Nagad & WhatsApp Integration:** Generate one-click WhatsApp payment links and automatic SMS/WhatsApp reminders for overdue invoices and scheduled lead follow-ups.
3. **Thermal Receipt & Barcode Scanning:** Add mobile camera barcode scanning for faster inventory stock-in/stock-out and PDF invoice generation.
