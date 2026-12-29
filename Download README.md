# BizPulse: SME Business Control Center

**Hackathon Week 1 submission** | One responsive website | Five working business workflows | Optional expense ledger and business advisor

BizPulse helps a small retail or service business see overdue payments, low stock, unsafe pricing, missed follow-ups, and customer complaints in one place. It is a local-first demo: no registration, external API, or API key. The application starts with **fictional sample records** so judges can test it immediately.

## 1. Who faces each problem and why is it critical?

| Problem | Who faces it | Why critical |
| --- | --- | --- |
| Cash flow | Small-business owners, bookkeepers | Late invoice payments can delay rent, wages, and supplier payments. |
| Inventory | Retailers, shopkeepers, stock managers | Unexpected stockouts lose orders and damage trust. |
| Pricing | Owners, product managers | A selling price that fails to cover costs creates losses. |
| Sales | Salespeople, founders | Forgotten leads and late follow-ups waste opportunities. |
| Customers | Customer support and shop owners | Unanswered complaints damage loyalty and reputation. |

## 2. How does the website solve each?

1. **Cash Flow:** Add an invoice with customer, amount, due date and payment status. Unpaid invoices due **before today** show an **OVERDUE** badge. Filter by overdue/unpaid/paid, mark paid, delete, or copy a polite reminder to send manually. Dashboard sums overdue amounts.
2. **Inventory:** Add product, current quantity, reorder threshold and unit cost. When `quantity <= threshold`, it shows **REORDER**. Sell one, restock one or five, and see the stock value update.
3. **Pricing:** Enter variable cost/unit, fixed costs per period, expected unit sales and target margin on selling price. See the suggested price, contribution/unit, break-even quantity, estimated profit, and a revenue-versus-cost chart. Input validation prevents negative costs, invalid margin, and zero expected units.
4. **Sales:** Add a lead, contact, interest and follow-up date. Any active lead whose follow-up date is **today or earlier** is flagged **DUE**. Change stages (`New`, `Contacted`, `Interested`, `Converted`, `Not Interested`) or reschedule. Converted and not-interested leads are no longer due.
5. **Customers:** Add a customer name and message. A bilingual English/Bangla keyword list flags urgent complaints, generates a draft in the detected language, allows editing and copying, and tracks whether a ticket is resolved. Replies are **not automatically sent**.

**Extra features:** Action-oriented dashboard, expense ledger, CSV report, JSON backup/restore with validation, three selectable themes (Light, Dark, Midnight) and English/Bangla UI mode, responsive layout, fictional demo reset, and a local rule-based business advisor.

## 3. Stack, AI and attribution

- **Stack:** HTML5, CSS3, vanilla JavaScript, browser `localStorage` for persistence, native SVG for the break-even chart, browser Blob download for CSV/JSON.
- **AI disclosure:** Microsoft Copilot assisted with rebuilding, coding, review and README preparation. **No AI model is called at runtime.** The customer classifier, response templates and business advisor use transparent JavaScript rules and are **not generative AI**. This distinction is intentional and should be explained during judging.
- **Sources/credits:** Rebuilt from the participant-provided `index (9).html` concept and requirements in the Week 1 rulebook. No external UI library, image asset, paid dataset, or template is bundled. Sample businesses and contacts are fictional. The submitter should credit any additional help used during their own final edits.

## 4. How to run

**Simplest:** Extract the ZIP and open `index.html` in Chrome, Edge or Firefox. The browser's storage policy for `file://` pages can vary; for consistent persistence, use a local server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. There is no installation or build step. If Python is unavailable, VS Code's Live Server extension is another option. Use **Demo data** to reset the example records (this replaces your current local data). Use **Backup** before resetting if needed.

### Publish a working demo

Create a GitHub repository with `index.html` and `README.md`, enable GitHub Pages from the main branch root, and use the published Pages URL as the demo link. The site does not require server-side credentials. Verify the published URL yourself before submission.

## 5. Test plan: one example per problem

| Test | Steps | Expected result |
| --- | --- | --- |
| Cash flow | Add an unpaid invoice for ৳1,000 due yesterday, then mark it paid. | Initially **OVERDUE** and included in dashboard total; after marking paid, no longer overdue. |
| Inventory | Add `Notebook`, quantity `3`, threshold `5`, unit cost `50`. Press `+5`. | Initially **REORDER**; after restock quantity `8`, **Healthy**. |
| Pricing | Set variable `100`, fixed `1000`, units `100`, margin `20%`. | Suggested price **৳138**; contribution **৳38**; break-even **27 units**; projected profit **৳2,800**. |
| Sales | Add a lead with follow-up yesterday. Change stage to `Converted`. | Initially **DUE**; then due flag disappears. |
| Customers | Add `The item is broken` for a fictional customer. Edit response and click **Mark resolved**. | Classified **Urgent**; editable reply; resolved ticket no longer counted as urgent open. |

**Appearance and language:** Use the theme selector for Light, Dark or Midnight. Press the বাংলা/English button to switch the main interface language; selections are saved in the browser. Some generated explanations and technical text remain in English.

**Additional checks:** Reload page to verify persistence; export CSV and open it; download a JSON backup and restore it; try invalid negative costs and zero expected sales; test navigation on a phone-sized screen. Use only fictional details in demos.

### Pricing calculation explained

Let `V = variable cost per unit`, `F = fixed costs`, `U = expected units`, and `m = target margin fraction`:

- Suggested price `P = ceil((V + F/U) / (1-m))`, rounded **up to the nearest whole taka**.
- Contribution per unit `C = P - V`.
- Break-even units `B = ceil(F/C)` if `C > 0`; otherwise break-even is not reachable.
- Estimated period profit `= U × (P-V) - F`.

These are simplified planning calculations, not tax or accounting advice. The margin is on the selling price **after allocating fixed costs at expected volume**, so it is not identical to a simple gross margin based on variable cost alone.

## 6. Limitations and what comes next

**Current limitations:**
- Local browser storage only; no shared multi-user database or login, and deleting browser storage may remove records. JSON backup helps with manual recovery.
- Invoice status is fully paid/unpaid, with no partial payments or multi-currency support.
- Reminder and customer replies are copied for human review; no actual SMS, WhatsApp, or email is sent.
- Keyword triage may misclassify nuance, sarcasm, or unfamiliar phrases. The business advisor only recognizes a few categories.
- Expense ledger and paid invoice totals are not a complete profit-and-loss statement.
- No inventory purchase orders, taxes, shipping costs, payment integrations, or audit log.

**Next build:** Optional hosted database and authentication, partial invoice payments, notifications with user consent, purchase-order generation, audit trails, stronger localization/accessibility, automated tests, and optional real AI with clear disclosure and privacy controls.

## Submission checklist

- [x] Source code: `index.html`
- [x] README answering all five rulebook questions
- [x] Run steps and manual test cases
- [x] All five modules integrated into one site
- [x] AI assistance and limitations disclosed
- [x] No passwords, API keys, or real personal data in the bundled demo
- [ ] Publish a live demo URL if desired (or submit the run steps above)
- [ ] Perform final hands-on browser tests and verify the announced submission deadline

**Competition information:** The provided rulebook left deadline, team size and submission destination blank. Confirm these with the organizer; do not invent them.
