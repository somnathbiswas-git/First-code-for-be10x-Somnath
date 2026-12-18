# Retail Business Intelligence & Management Dashboard

A production-oriented Next.js + Supabase starter for a single-location books and stationery retailer. Currency is INR and the business timezone is Asia/Kolkata.

## What is implemented in this first build

- Responsive management workspace and persistent navigation.
- Executive dashboard with sales, gross profit, margin, expenses, net operating profit, inventory valuation, SKU count, low-stock count and average transaction value.
- Date-period filter (today, week, month, year, all time).
- Revenue and gross-profit trend chart; expense category chart.
- Product master create workflow and Excel/CSV product import.
- Sales transaction entry and Excel export.
- Expense entry.
- Live refresh subscriptions for sales, products and expenses.
- Supabase relational schema for products, sales, expenses, customers, suppliers, employees, inventory ledger, purchases, receipts, payments, attendance, payroll, targets, notifications and audit logs.
- No fabricated dashboard figures. Empty database = zero KPIs and empty-state messages.

## Important scope boundary

This is a working application foundation, not yet a fully production-certified ERP. The current sales-entry form records invoice-level revenue and COGS; it does **not** yet post item-level inventory movements. Purchase order/receipt workflows, receivables/payables allocation, employee and payroll screens, full role-claim enforcement, complete import mapping/error review, PDF reporting and AI forecasting are schema/planned next-phase work. Do not use the starter as the sole financial or stock ledger until those workflows are completed and tested.

## Requirements

- Node.js 20.9+
- A Supabase project
- npm

## Run locally

```bash
npm install
cp .env.example .env.local
```

Set the two environment variables in `.env.local` from Supabase Project Settings → API:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

In Supabase SQL Editor, run `supabase/schema.sql`. Then:

```bash
npm run dev
```

Open http://localhost:3000.

## Security setup before production

1. Enable Supabase Auth and invite named Admin and Management users.
2. Replace the starter authenticated-access policies with role-aware policies. The current schema policies require authentication but do not yet separate Admin from Management or protect payroll at row/column level.
3. Add server-side route handlers for privileged actions; never expose the Supabase service-role key in the browser.
4. Configure MFA, password policy, backups, PITR, monitoring and audit retention.
5. Restrict payroll, employee salary and personal customer data to authorised roles.
6. Add idempotency keys and transactional RPCs for invoice posting, inventory movement, purchase receipt and reversal.
7. Validate GST/tax treatment and accounting policies with the business accountant before using statutory reports.

## Data rules

- Store monetary amounts as numeric(14,2); quantities as numeric(14,3).
- Use append-only inventory movements. A correction should create a compensating movement, never silently rewrite history.
- `inventory_balance` is the stock reconciliation view. Keep product `current_stock` aligned only after a controlled migration to ledger-derived balances.
- COGS is captured per sale in the current starter. The complete implementation should calculate COGS from the selected costing policy (e.g. weighted average/FIFO) and line items.
- Configure Asia/Kolkata in database/client display settings and persist timestamps with timezone.

## Suggested next implementation sequence

1. Transactional invoice posting with line items and inventory movements.
2. Purchase orders + goods receipt + supplier payable/payment allocation.
3. Customer credit ledger and receivables.
4. Targets, alert rules and performance scorecard.
5. Employee attendance, payroll permissions and productivity.
6. Validated multi-sheet Excel import wizard with preview, duplicate resolution and rejected-row report.
7. PDF/monthly management reports.
8. AI insight service with provenance, minimum-data thresholds and forecast evaluation.
