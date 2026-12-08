# Meridian ERP + FranchiseFlow WMS

A lightweight, single-file ERP and warehouse management system for a fictional company (**Meridian Trade Co.**), styled after the [Cal.com](https://cal.com) design system (monochrome palette, Inter + Roboto Mono, layered shadows).

Both apps are pure HTML/CSS/vanilla JS — no build step, no server, no dependencies. Open them in a browser and go.

## Apps

| File | App | Features |
|---|---|---|
| `erp_app.html` | **Meridian ERP** | Dashboard & analytics, inventory management (SKUs, stock, pricing), sales orders, purchasing/vendors, user directory with RBAC (Admin / Sales Manager / Warehouse Staff), audit logs, dark mode |
| `wms_app.html` | **FranchiseFlow WMS** | Branch ordering screen, payment proof upload (GCash / bank transfer), payment reconciliation workflow, ERP balances & credit view, in-app notifications, whitelisted AI chatbot |

## How the integration works

The **Meridian ERP database is the single source of truth** (`meridian_erp_db` in `localStorage`). The WMS owns only its workflow records (branch orders + notifications, `franchiseflow_wms_db`).

- The WMS reads **live** ERP inventory, prices, branch credit limits, and outstanding balances on every render — never a cached copy.
- **Placing a branch order** validates against real ERP stock and available credit, then writes the credit purchase back into the ERP (branch outstanding balance + audit log entry).
- **Verifying a payment** (reconciliation) writes back into the ERP core: warehouse stock is deducted, a completed sales order (`SO-8xxx`, customer = Branch #402) is created, the branch credit is settled, and the action is audit-logged.
- **Cross-tab sync**: both apps listen for `storage` events, so an ERP tab open in another browser tab re-renders the moment the WMS writes to the shared database (and vice versa).

## Demo accounts (ERP)

| Role | Permissions |
|---|---|
| Admin (Alex Mercer) | Full access — CRUD, users, config |
| Sales Manager (Sarah Connor) | Sales & orders, view-only inventory |
| Warehouse Staff (John Reese) | Inventory & stock operations only |

Switch roles from the ERP header dropdown to see RBAC in action.

## Try the full loop

1. Open **both** files (they communicate through `localStorage`, same folder = same origin).
2. In the WMS: **+ New Branch Order** → pick a SKU → the picker shows live ERP stock; try ordering more units than exist to see the stock guard.
3. Upload a payment proof for the order, then **Verify & Match** in Reconciliation.
4. Switch to the ERP tab: stock is deducted, a new sales order appears, and the audit log shows the WMS reconciliation — all without reloading.

## Notes

- Data persists in `localStorage` (browser-local; clear it to re-seed demo data).
- The "AI chatbot" is a whitelisted function interpreter over the real shared data — it answers from actual ERP state and hands off to a human when unsure.
