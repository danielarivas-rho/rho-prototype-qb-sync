# Rho Accounting Prototype — Handoff

**Version:** June 2026 (updated)
**Author:** Daniela Rivas
**Prototype root:** `/Users/daniela.rivas/rho-prototype/`
**Dev server:** `python3 -m http.server 7890 --directory /Users/daniela.rivas/` → `http://localhost:7890/rho-prototype/`

---

## Pages

| File | URL | Description |
|------|-----|-------------|
| `accounting.html` | `/rho-prototype/accounting.html` | Accounting Dashboard — transaction list, drawer, sync states |
| `invoicing.html` | `/rho-prototype/invoicing.html` | Invoices list + accordion invoice detail modal |
| `invoicing-customers.html` | `/rho-prototype/invoicing-customers.html` | Customers list with QB sync status |
| `accounting-settings.html` | `/rho-prototype/accounting-settings.html` | Settings — General, Recurring Syncs, Memo & Date Syncs |
| `mapping-rules.html` | `/rho-prototype/mapping-rules.html` | Mapping Rules — Ledgers and Rules tabs |
| `error-states.html` | `/rho-prototype/error-states.html` | Reference page: all error states for invoice payment sync |
| `sync-statuses.html` | `/rho-prototype/sync-statuses.html` | **Component spec** — all sync status variants for invoice objects + invoice payments across badge, drawer sync card, and QB modal row surfaces |
| `qb-invoice-sync.html` | `/rho-prototype/qb-invoice-sync.html` | **E2E flow prototype** — 5-stage navigable flow with flow guide pill; self-contained, shareable |

**Shared assets:**
| File | Purpose |
|------|---------|
| `rho-shared.css` | Design system — all tokens, typography, shared components |
| `invoice-icon.svg` | Custom receipt/invoice icon (used in Invoice Payment type cells) |
| `fonts/` | Basier Circle + Degular (400/500/600/700) |

---

## What This Prototype Covers

A pixel-perfect interactive prototype of the Rho accounting product, extended to design and test the **Invoice Payment → QuickBooks sync** feature. Built against `app.rho-dev.co` for fidelity.

**Core feature being prototyped:** When an invoice is paid via Rho, a bank deposit reclassifies as an Invoice Payment record linked to the parent invoice. In QBO, this becomes two separate objects: an Invoice (synced at creation) and a Payment (synced when matched). The sync is one-way: Rho → QuickBooks.

---

## Design System

### Colors (from `rho-shared.css`)

```css
--fg-strong: #151716        /* Primary text */
--fg-standard: #454A48      /* Secondary text */
--fg-light: #737C78         /* Labels, subtext */
--fg-subdued: #CED4CE       /* Disabled */
--fg-brand: #06BC9A         /* Teal brand */
--fg-brand-dark: #048D73    /* Brand hover/links */
--fg-positive: #0D7764      /* Success */
--fg-negative: #C91829      /* Error */
--fg-warning: #996805       /* Warning */
--fg-info: #1C5F80          /* Info */
--fg-purple: #6B35A8        /* Invoice Payment accent */

--bg-white: #ffffff
--bg-page: #F4F6F5
--bg-subtle: #F7F9F8
--bg-muted: #F0F3F1
--bg-border: #E9EEEC
--bg-brand-light: #E6FDF9
--bg-brand-xlight: #F0FEFB
--bg-warn-light: #FFF9EB
--bg-error-light: #FFF1F2
--bg-info-light: #EFF6FB
--bg-purple-light: #F3EDFF
```

### Typography
- `--font-body`: Basier Circle — all UI text
- `--font-heading`: Degular — page titles, large amounts

### Spacing
Base unit 8px. Border radius tokens: `--r-xs` 3px → `--r-pill` 999px.

### Shadows
`--shadow-xs/sm/md/lg` — tinted with teal-dark, not black.

---

## Page 1: Accounting Dashboard (`accounting.html`)

### Column Structure

Current layout headers: Checkbox · Settled At · **To / From** · Amount · Transaction Type · Attachment · Sync Status · Memo · QB Account · QB Class · QB Entity · QB Property · Department

**Key design decisions:**
- "Vendor" renamed to "To / From" — accurate for all types (customers, vendors, merchants, employees, internal accounts)
- QB Customers + QB Vendors merged into **QB Entity** — mutually exclusive by type, no need for two columns
- Amount shows **+$X** (green) for Invoice Payments, **-$X** for outflows (bills, cards, reimb), neutral **$X** for transfers
- Type icons are all gray — no color coding by type

### Transaction Types

| `tk` | Label | Icon | Amount sign | Subtype (line 2) |
|------|-------|------|-------------|-----------------|
| `invoice` | Invoice Payment | Custom receipt SVG | +$X green | Invoice number |
| `banking` | Transfer | landmark | $X neutral | "Internal" |
| `bills` | Bill Payment | file-text | -$X | Bill ref number |
| `cards` | Card Expense | credit-card | -$X | Card number |
| `reimb` | Reimbursement | user-check | -$X | "Expense report" |

### Sync States

| State | Badge | When |
|-------|-------|------|
| `synced` | green "Synced" | Pushed to QB |
| `not-synced` | gray "Not synced" | Never pushed |
| `update-required` | amber "Update required" | Deposit reclassified → needs re-push as Payment |
| `error` | red "Sync error" | Push failed |
| `skipped` | blue "Sync skipped" | User skipped |

**Stat cards:** Sync error · Needs syncing (covers both `not-synced` and `update-required`) · Synced · Sync skipped

### Invoice Payment Rows (ROWS data, ids 16–18)

| id | Date | Customer | Amount | Sync state | Special |
|----|------|----------|--------|------------|---------|
| 16 | Jun 01 | Vertex Analytics LLC | +$500 | `update-required` | Reclassified from deposit; reclassDate set |
| 17 | May 29 | Luminary Group | +$21.23 | `synced` | Clean Invoice Payment |
| 18 | May 15 | Harbor Tech Inc | +$1,200 | `error` | `errType: 'closed-period'` |

### ROWS Data Schema

```js
{
  id, date, vendor, amount, tk, sub, attach, sync, memo,
  acct, cls, cust, prop, vend, dept,
  txType, txId, holder, routing,
  // Invoice payment specific:
  invoiceNum,      // e.g. 'INV-2026-0156'
  reclassified,    // bool — was a deposit before match
  reclassDate,     // date string
  errType          // null | 'closed-period'
}
```

### Transaction Drawer

Opens from right (400px). Structure:

1. **Header** — amount (green if inflow), subtype/invoice number, close ×
2. **Error banner** — shown when `sync === 'error'`
   - `errType === 'closed-period'`: specific message about reopening the accounting period in QB
   - Default: generic attribute error
3. **Reclassification note** — shown when `r.reclassified === true`. Gray info box: "Reclassified from Banking Deposit to Invoice Payment on [date] — matched to Invoice [link]."
4. **Sync card**:
   - Standard: badge + "Synced X ago" + "Sync now" + Skip Sync toggle
   - `update-required`: "Update required · Previously synced as Deposit" + **"Re-sync now"** (with tooltip on hover explaining deposit deletion) + "Auto-sync is on" note. No Skip toggle.
5. **Attachment** — chip if present, upload card if not
6. **Transaction Details** — collapsible section
7. **Rho Attributes** — collapsible
8. **Invoice section** — Invoice Payments only. Shows:
   - Invoice chip (invoice number + customer + amount) → links to `invoicing.html?open=INV-XXXX`
   - "View customer" link → `invoicing-customers.html?customer=NAME`
   - "View in QuickBooks" link (stub)
   - **"Unlink from invoice"** button (red) → inline confirmation explaining QB Payment deletion and return to unpaid
9. **QuickBooks Attributes** — GL Account (editable), Date, Amount, Customer (for invoice) or Vendor (for others), Class (editable)

### Deep Links

`accounting.html?open=INV-2026-0156` → auto-opens drawer for that invoice payment row (matches on `r.invoiceNum`).

`accounting.html?open=16` → opens drawer by row ID.

---

## Page 2: Invoices (`invoicing.html`)

### Invoice List

Stat cards: Confirm payment · Overdue · Unpaid · Paid

INV array has 19 invoices. Key fields: `id, num, customer, amt, rawAmt, status, dueDate, overdueBy, invDate, cadence, cadenceSub, item, qty, unitPrice, paidDate, custQbSync, paymentQbSynced`

### Invoice Modal (full-screen, accordion left panel)

Structure of left panel:

**Header** — amount (Degular bold) + "Paid on [date]" or "Due [date]"

**Customer detail panel** — overlays left panel when customer chip is clicked. Shows: QB sync badge, email, phone, open invoice count (linked), total outstanding, customer since date, "View all customers" button. Back button dismisses.

**Accordion sections:**

1. **Payment** — shown only when paid, open by default
   - Payment chip: amount + date + "View transaction" button → `accounting.html?open=INV-NUM`
   - "Wrong transaction? Unlink payment" → inline confirmation with consequences explained
   - Confirming shows success state: "Payment unlinked — will re-sync as bank deposit"

2. **Invoice details** — open by default
   - Customer chip (clickable → opens customer panel)
   - Invoice number, email, cadence, invoice date, due date, pay via, destination, payment link

3. **Rho attributes** — closed by default
   - Department, Labels, Note (all blank/—)

4. **QuickBooks** — closed by default, content depends on state:

| State | QB section shows |
|-------|-----------------|
| `!custQbSync` | Warning: Customer not in QB → links to Settings |
| `custQbSync` + unpaid | ✓ Invoice synced + info note: "Payment syncs when matched. If paid outside Rho, use Mark as paid." |
| `custQbSync` + paid + `paymentQbSynced` | ✓ Invoice synced + ✓ Payment synced + View in QB + 4 attribute fields |
| `custQbSync` + paid + `!paymentQbSynced` | ✓ Invoice synced + ⏳ Payment pending + 4 attribute fields |

**Actions footer:**
- "Send invoice" (primary) + "Mark as paid" / "Mark as unpaid"
- Below actions (unpaid only): contextual note about external payments: "Payment received outside Rho? Mark as paid to close the invoice in QuickBooks. No transaction will appear in the accounting dashboard."

**Right panel** — invoice document preview (unchanged from live product)

### Deep Links

`invoicing.html?open=INV-2026-0156` → auto-opens that invoice modal (matches on `r.num`).

---

## Page 3: Customers (`invoicing-customers.html`)

QB Sync chip: "Synced to QB" (green) or "Not synced" (gray)

Open Invoices count is linked → navigates to invoicing.html with customer filter.

Clicking a customer row → navigates to invoicing.html with customer filter.

Deep link: `invoicing-customers.html?customer=Vertex+Analytics+LLC` → highlights and scrolls to that customer row with teal outline.

### CUSTS Data

10 customers, 5 with `qbSync: true`, 5 with `qbSync: false`. Customers with false represent the "Customer Sync not enabled" gap.

---

## Page 4: Accounting Settings (`accounting-settings.html`)

### General Tab

- Rho Close (on)
- Auto-Create Vendors from Merchants (on, threshold: 3)
- Rho default reimbursement vendor (off)
- **Sync customers to QuickBooks** — the key new setting. Two prototype variants togglable via the bottom switcher:
  - **Current**: opt-in toggle (off by default) with description explaining the sync behavior
  - **Alternative**: auto-enabled when Invoicing is active, toggle locked, "Managed by Invoicing" label, "Manage invoicing settings →" link

**Prototype switcher** (floating pill at bottom): "Current — opt-in toggle" | "Alternative — auto-enabled"

### Recurring Syncs Tab

- Automatic sync frequency (select)
- Auto-sync on settlement (off)
- **Sync invoice payments immediately on match** (on) ← new

### Memo & Date Syncs Tab

- Sync memo (on)
- Use settlement date (on)
- **Invoice date in QuickBooks** (select: Send date / Creation date) ← new

---

## Page 5: Mapping Rules (`mapping-rules.html`)

### Ledgers Tab

Five ledger cards: Default (Required) · Checking · Credit Card · Bill Pay · **Accounts Receivable (New)**

**AR Ledger card** — white background (same as others). Explains: "Invoice payments land in your Rho checking account (mapped above). Rho pushes Invoice and Payment objects to QuickBooks — your checking ledger mapping handles the cash side, and QuickBooks applies your configured AR account to close the balance. No additional mapping needed here." Row: "Invoicing (AR) → Accounts Receivable (A/R)" with "Auto-configured" badge.

### Rules Tab

Rule rows: **AR Customers → QB Customers (New · Auto)** at top with status chips (5 synced · 5 not synced) + "View customers →". Then: Labels → QB Class, Vendors → QB Vendor, Merchants → QB Vendor, Cards → QB Class, Departments → QB Class.

### Advanced Rules Tab

Stub ("Coming soon").

---

## Page 6: Error States (`error-states.html`)

Reference/documentation page showing all error states side by side. Not part of the product UI — prototype reference only. Accessible via the "Error states" link (bottom-right floating button) on the accounting dashboard.

Three sections:

**Accounting dashboard / Transaction drawer** (5 states):
1. Closed accounting period — most critical; specific actionable copy
2. Parent invoice not in QuickBooks — upstream chain failure
3. QB connection broken — global, blocks all syncs
4. Invalid accounting attribute — GL account/class not found
5. Deposit needs reclassification — "Update required" action state (not an error)

**Invoicing product / Invoice modal** (2 states):
6. Customer not in QuickBooks — blocks invoice sync
7. Invoice paid externally — open question in tech spec; shows TBD warning state

**Silent in V1** (3 gaps):
8. Customer name collision — "(Rho)" suffix applied silently
9. Customer deactivation rejected — silently skipped
10. Invoice edited directly in QB — overwritten on next sync silently

---

## Key Business Logic

### Sync direction
One-way only: **Rho → QuickBooks**. Nothing syncs from QB back to Rho (customer 2-way sync was considered and rejected).

### Invoice timing
- Invoice created in Rho → Invoice object pushed to QB immediately (event-driven)
- Nothing appears in accounting dashboard yet (dashboard is cash basis)
- Payment received → bank deposit appears in accounting dashboard
- Payment matched to invoice → deposit reclassifies to Invoice Payment → syncs to QB as Payment object with `LinkedTxn` to the Invoice

### Reclassification states
| Prior deposit state | Resolution |
|---------------------|------------|
| Not yet synced | Push directly as QB Payment |
| Already synced as Deposit | Delete QB Deposit → push as QB Payment |
| Synced as Deposit + period closed | Error — cannot reclassify |

### Unlink (unmatch) flow
When a payment is unlinked from an invoice:
- QB Payment object is deleted
- `rho_invoice_payments` row deleted
- `AccountingPush` reset to `NOT_PUSHED`
- Next push cycle re-pushes transaction as a Deposit
- Invoice returns to unpaid status

### External payment
When an invoice is marked paid outside Rho (no matching transaction):
- Invoice status updates to PAID in QB
- No QB Payment object is created
- Nothing appears in accounting dashboard
- **Still an open question in the tech spec** — behavior TBD before GA

### "Update required" state
When a deposit was already synced to QB and then gets reclassified as an Invoice Payment, the sync state shows "Update required" (amber badge) rather than "Not synced." Re-syncing deletes the QB Deposit and creates a QB Payment. Tooltip on "Re-sync now" explains this. If auto-sync is on, re-sync happens automatically.

---

## Key Source References

| Source | Location |
|--------|----------|
| PRD: Invoice Payment Sync | https://www.notion.so/333db9eba4f080fda89fc9b33d88eec0 |
| Tech Spec | https://www.notion.so/3d1b19a2ae774a0082f1cbcc834a28b1 |
| QBO Integration Reference | https://www.notion.so/30bdb9eba4f08165aeb2f15154bdbdd9 |
| Live dev app | https://app.rho-dev.co (AP QBO org) |

## Related Linear Issues

| Ticket | Title | Status |
|--------|-------|--------|
| ACC-50 | Invoice sync tech spec | Done |
| ACC-57 | rho_invoice_payments DB table | Done |
| ACC-40 | QBO REST API migration | In Progress |
| ACC-99 | E2E test coverage | In Progress |
| ACC-138 | Create Customer on QBO | In Progress |
| INVO-39447 | Invoice wizard flow deepening | In Review |

---

## Running the Prototype

```bash
# Start the server
python3 -m http.server 7890 --directory /Users/daniela.rivas/

# Open pages
open http://localhost:7890/rho-prototype/accounting.html
open http://localhost:7890/rho-prototype/invoicing.html
open http://localhost:7890/rho-prototype/accounting-settings.html
open http://localhost:7890/rho-prototype/mapping-rules.html
open http://localhost:7890/rho-prototype/error-states.html
```

The `.claude/launch.json` at `/Users/daniela.rivas/.claude/launch.json` is configured for this server as `"rho-home"`.

---

*Last updated: Jun 2026*
