
# BizPulse AI – Smart Business Management Dashboard

A responsive, browser-based business management dashboard designed to help small and medium-sized businesses solve five critical operational problems.

**Live Demo:** https://mita2026.github.io/hackathon-project/

**Repository:** https://github.com/mita2026/hackathon-project

---

## 1. Project Overview

Small and medium-sized businesses often struggle with cash flow, inventory management, pricing decisions, sales follow-ups, and customer complaints.

BizPulse AI brings five essential business management tools together in one website.

The goal is to help business owners monitor daily operations, identify problems early, and make better decisions.

### The five problems and our solutions

| Business Problem | BizPulse AI Solution |
|---|---|
| Late customer payments | Invoice tracking and overdue payment alerts |
| Unexpected stock shortages | Inventory monitoring and reorder warnings |
| Unprofitable selling prices | Selling price and break-even calculator |
| Forgotten sales leads | Lead tracking and follow-up reminders |
| Missed customer complaints | Complaint management and reply drafting |

---

## 2. Who Faces These Problems and Why Are They Critical?

### Problem 1: Cash Flow Management

**Who faces it?**

- Small business owners
- Freelancers
- Retail shops
- Wholesale suppliers
- Service providers

**Why is it critical?**

Customers sometimes pay invoices late. This creates cash shortages and makes it difficult to pay employees, suppliers, rent, and other expenses.

**Our solution:**

BizPulse AI provides an invoice management system that:

- Records customer invoices.
- Tracks invoice amounts.
- Stores payment deadlines.
- Automatically identifies overdue invoices.
- Calculates outstanding payments.
- Allows invoices to be marked as paid.

**Example:**

A business creates an invoice for ৳18,500 with a due date in the past.

The dashboard automatically identifies it as overdue and includes the amount in outstanding receivables.

### Problem 2: Inventory Management

**Who faces it?**

- Retail stores
- Clothing businesses
- Grocery shops
- E-commerce sellers
- Manufacturers

**Why is it critical?**

When popular products run out of stock, businesses can lose customers and sales opportunities.

Keeping too much stock can also tie up business money.

**Our solution:**

The inventory module:

- Records product names and SKUs.
- Tracks available stock.
- Stores reorder levels.
- Identifies products below their reorder levels.
- Calculates total inventory value.
- Allows stock adjustments.

**Example:**

A store has 8 T-shirts remaining and its reorder level is 15.

BizPulse AI displays a reorder warning.

### Problem 3: Pricing and Profitability

**Who faces it?**

- Manufacturers
- Online sellers
- Retailers
- Freelancers
- Product-based businesses

**Why is it critical?**

Businesses may sell products without properly considering production costs, operating expenses, and desired profit margins.

This can result in losses.

**Our solution:**

The pricing calculator accepts:

- Production cost per unit.
- Additional variable cost per unit.
- Monthly fixed costs.
- Expected monthly sales.
- Target profit margin.

It calculates:

- Recommended selling price.
- Estimated full cost per unit.
- Profit per unit.
- Break-even selling price.
- Break-even sales quantity.

**Example:**

Suppose:

- Production cost = ৳300
- Additional variable cost = ৳50
- Monthly fixed costs = ৳10,000
- Expected monthly sales = 100 units
- Target profit margin = 30%

Full cost per unit:

৳300 + ৳50 + (৳10,000 / 100)

= ৳450

Recommended selling price:

৳450 / (1 - 0.30)

= ৳642.86

The business should sell approximately 52 units to cover its fixed costs at this price.

### Problem 4: Sales Lead Management

**Who faces it?**

- Sales representatives
- Small business owners
- Marketing teams
- Real estate agents
- Service providers

**Why is it critical?**

Potential customers can lose interest when businesses forget to contact them.

Without organized follow-ups, sales opportunities disappear.

**Our solution:**

The lead tracker:

- Records customer names.
- Stores contact information.
- Tracks customer interests.
- Records estimated deal values.
- Stores follow-up dates.
- Identifies follow-ups that are due.
- Tracks converted leads.

**Example:**

A potential customer has a follow-up date of yesterday.

The system marks the lead as requiring attention.

### Problem 5: Customer Complaints

**Who faces it?**

- Online stores
- Retail businesses
- Restaurants
- Service providers
- Customer support teams

**Why is it critical?**

Unresolved complaints damage customer trust and can result in lost customers and negative reviews.

**Our solution:**

The customer care module:

- Records customer complaints.
- Stores complaint details.
- Assigns priority levels.
- Tracks resolution status.
- Generates editable professional reply drafts.
- Allows complaints to be marked as resolved.

**Example:**

A customer complains about delayed delivery.

The business records the complaint and generates a suggested apology and response.

The employee can review and edit the response before sending it.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Responsive design and styling |
| Vanilla JavaScript | Application logic and calculations |
| LocalStorage | Browser-based data persistence |
| GitHub | Source code hosting |
| GitHub Pages | Website deployment |
| ChatGPT | Development assistance, planning, and code generation |

### AI Usage

ChatGPT was used as a development assistant to help:

- Plan the five business modules.
- Generate and organize frontend code.
- Design user interfaces.
- Develop business calculations.
- Prepare documentation.
- Identify possible improvements.

**Important:** The current application does not connect to an external AI API. The complaint reply assistant uses predefined response templates. It is not a live generative AI integration.

---

## 4. How to Run the Website

### Option 1: Run Locally

1. Download or clone this repository.
2. Open the project folder.
3. Locate `index.html`.
4. Open it in Chrome, Firefox, Edge, or another modern browser.

No backend installation is required.

### Option 2: Deploy with GitHub Pages

1. Open your GitHub repository.
2. Upload `index.html` and `README.md`.
3. Commit and push the changes.
4. Open repository Settings.
5. Select Pages.
6. Choose Deploy from a branch.
7. Select the `main` branch and `/ (root)` directory.
8. Save your settings.

Your website will be available at:

https://mita2026.github.io/hackathon-project/

---

## 5. Testing Guide

The following test cases demonstrate the five main solutions.

### Test 1: Invoice Tracking

1. Open Cash Flow.
2. Click Add Invoice.
3. Enter a customer name.
4. Enter an amount.
5. Select a due date in the past.
6. Save the invoice.

**Expected result:** The invoice should automatically display an overdue status and update the dashboard.

### Test 2: Inventory Alerts

1. Open Inventory.
2. Click Add Product.
3. Enter product name: Test Product.
4. Enter stock: 5.
5. Enter reorder level: 10.
6. Save.

**Expected result:** The product should display a reorder warning.

### Test 3: Pricing Calculator

Enter:

- Production cost: 300
- Additional cost: 50
- Monthly fixed costs: 10,000
- Expected monthly sales: 100
- Target margin: 30%

**Expected result:**

- Full cost per unit: ৳450
- Recommended selling price: approximately ৳642.86
- Break-even quantity: 52 units

### Test 4: Sales Follow-up

1. Open Sales Leads.
2. Click Add Lead.
3. Enter a customer name.
4. Add contact information.
5. Enter estimated deal value.
6. Select a follow-up date in the past.
7. Save.

**Expected result:** The lead should be marked as requiring follow-up.

### Test 5: Customer Complaint

1. Open Customers.
2. Click Add Complaint.
3. Enter customer name.
4. Describe the complaint.
5. Select a priority.
6. Save.
7. Open Reply Assistant.
8. Enter the complaint details.
9. Click Generate Reply.

**Expected result:** The system should generate an editable professional response.

---

## 6. Limitations

The current version is a frontend demonstration.

Known limitations:

1. Data is stored in browser LocalStorage.
2. Data is not synchronized between different devices.
3. There is no user authentication.
4. There is no real payment gateway integration.
5. There are no automatic email or SMS reminders.
6. The complaint reply assistant uses predefined templates rather than a live AI model.
7. The language button is currently a mode indicator, not a complete translation system.
8. Financial calculations are estimates and do not include taxes or every possible business expense.

---

## 7. Future Improvements

Possible future development includes:

- AI-powered complaint analysis and response generation.
- Automatic payment reminder emails.
- Real-time inventory synchronization.
- Cloud database integration.
- User accounts and role-based access.
- Advanced sales analytics.
- Revenue and expense reports.
- Full English and Bangla translation.
- Invoice PDF generation.
- Mobile application support.

---

## 8. Privacy and Security

- No real customer information is included in the sample dataset.
- No passwords or API keys are stored in the source code.
- Demo records are saved locally in the browser.
- Users should avoid entering sensitive business or customer information into this demonstration.

---

## 9. Credits

- Project concept and implementation: BizPulse AI project team.
- Development assistance: ChatGPT.
- Technologies: HTML, CSS, JavaScript, and browser LocalStorage.
- No external paid templates or third-party datasets are required.

---

## 10. Conclusion

BizPulse AI combines five important business management solutions into one simple dashboard.

It helps business owners:

- Understand outstanding payments.
- Prevent stock shortages.
- Calculate profitable prices.
- Follow up with potential customers.
- Respond to customer complaints.

Our vision is to make business management simpler, smarter, and more accessible for small and medium-sized businesses.

**BizPulse AI — Manage Better. Grow Smarter.**
