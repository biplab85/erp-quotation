# SuperShop ERP — Proposal & User Guide

A single-page, bilingual (English / বাংলা) sales proposal and product walkthrough for **SuperShop ERP**, a custom-built retail management system aimed at supershops, grocery chains, and modern retail outlets in Bangladesh.

The whole document — markup, styles, scripts, copy in two languages — lives in `index.html`. Open it in any modern browser; no build step, no dependencies.

---

## What's in this repo

| File | Purpose |
|------|---------|
| `index.html` | The full proposal page (HTML + CSS + JS, ~2,400 lines, self-contained) |
| `Screenshot_*.png` | Reference screenshots of the proposal layout |
| `test-en-*.png` / `test-bn-*.png` | Visual snapshots of the English and Bengali variants |
| `README.md` | This file |

---

## What the page is

A long-form proposal that doubles as a feature catalog and price quote. It's structured as a left-hand sidebar (categorized navigation) plus a scrollable main column with collapsible "module" cards.

### Hero
- Headline pitch + 4 stat tiles (`25+ Modules`, `Fast POS`, `Multi Branch`, `24/7 Cloud`).
- Clicking the **Modules** stat opens a grid modal listing every module as a quick jump-link.

### Module sections (8 categories, 25+ modules)

1. **Getting Started** — Executive Overview, Secure Login & Multi-Branch Access, Smart Dashboard
2. **Sales & Customer** — POS & Sales, Sale Return, Quotation Entry, Customer & Loyalty, Customer Payments & Dues, Order Module, Discount & Offer Management
3. **Inventory & Purchase** — Purchase, Supplier Management, Stock & Inventory, Barcode System
4. **Operations** — Service & Warranty, Product Replacement, Address Book
5. **Finance** — Accounts, Expense Management, Bank & Cash, HR & Payroll
6. **Reports & Analytics** — Reports, Business Analytics
7. **System & Security** — Administration, User Access Control, SMS Notifications, Notification Center, Backup & Security, Mobile-Ready Access
8. **Investment & Package** — Pricing card

Each module is an accordion: header (icon + title + subtitle) and a body with a lead paragraph plus a bulleted feature list. All copy carries `data-en` and `data-bn` attributes so the language switcher can flip every visible string in place.

### Pricing
One-time package: **BDT 100,000** (vs. listed market value BDT 250,000). Includes 25+ modules, multi-branch support, custom branding, DB setup & migration, two training sessions, three months of free support, source-code ownership, and post-launch bug fixes. The **Approve & Begin Project** button opens the contact modal.

### Modals
- **Contact** — phone / WhatsApp (`01735 927 356`) and email (`biplab.cse.85@gmail.com`).
- **Modules grid** — full directory of modules with deep-links into the page.
- **Special Offer** — auto-opens after 2 minutes of browsing once per session, advertising a free business website + 1-year domain for clients who confirm this week. Also reachable from the contact modal flow.

---

## Interactive behavior (vanilla JS, no framework)

- **Language switcher** — `<select id="langSelect">` swaps every `data-en` / `data-bn` string and persists the choice to `localStorage` under the key `erp_lang`.
- **Sidebar accordion** — click a category to expand/collapse its links.
- **Module accordion** — click any module header to expand its body.
- **Active-link highlighting** — `scroll` listener marks the sidebar entry matching the section currently in view.
- **Smooth scroll + auto-open** — clicking a sidebar link scrolls to the section and opens its module if collapsed.
- **Modals** — open/close by button, backdrop click, or `Esc`. The offer modal fires once per session via a 120,000 ms `setTimeout` and won't appear if another modal is already open.

---

## Running it

```
# Just open the file
start index.html        # Windows
open  index.html        # macOS
xdg-open index.html     # Linux
```

Or drop the folder under any local web server (e.g. WAMP at `E:\wampserver\www\...`) and visit it through `http://localhost/...`.

---

## Customizing for a different client

- **Copy** — every translatable string lives twice on the same element: as `data-en="..."` and `data-bn="..."` (plus the default text node for the initial render). Update both to keep the languages in sync.
- **Pricing** — search for `price-amount` and `price-strike` in `index.html` (around the `<section id="pricing">` block) to change figures.
- **Contact info** — phone and email are hard-coded inside the contact modal (`<a href="tel:...">`, `<a href="mailto:...">`).
- **Modules** — each module is a `<section id="...">` containing a `.module` accordion. Add a new section, then mirror the entry inside the sidebar `<nav>` and inside the modules-grid modal so deep-links keep working.
- **Special offer** — the 2-minute trigger lives at the bottom of the `<script>` block (`setTimeout(..., 120000)`); change the delay or remove the call to disable.

---

## Contact

**Biplab Paul**
Phone / WhatsApp: 01735 927 356
Email: biplab.cse.85@gmail.com
