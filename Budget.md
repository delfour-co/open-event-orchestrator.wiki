# Budget Module

The budget module tracks expenses, income, quotes, invoices, and speaker reimbursements.

## Overview

- **Edition Budgets** — Budget per event edition
- **Categories** — Budget line items (Venue, Catering, etc.)
- **Transactions** — Income and expenses
- **Quotes** — Vendor quotes with line items
- **Invoices** — Invoice file attachments
- **Reimbursements** — Speaker expense reimbursements
- **Financial Journal** — Audit trail of all operations

## Entities

### EditionBudget

Budget for an edition.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `totalBudget` | number | Total planned amount |
| `currency` | enum | EUR, USD, GBP |
| `status` | enum | draft, approved, closed |
| `notes` | string | Budget notes |

### BudgetCategory

Budget line item.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `budgetId` | FK | Parent budget |
| `name` | string | Category name |
| `plannedAmount` | number | Planned spend |
| `notes` | string | Category notes |

**Default Categories:**
- Venue & Logistics
- Catering
- Speakers (travel, accommodation)
- Marketing
- Equipment
- Staff
- Other

### BudgetTransaction

Income or expense.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `categoryId` | FK | Budget category |
| `type` | enum | expense, income |
| `amount` | number | Transaction amount |
| `description` | string | Description |
| `vendor` | string | Vendor name |
| `invoiceNumber` | string | Invoice reference |
| `date` | Date | Transaction date |
| `status` | enum | pending, paid, cancelled |

### BudgetQuote

Vendor quote.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `quoteNumber` | string | Quote reference |
| `vendor` | string | Vendor name |
| `vendorEmail` | string | Vendor email |
| `vendorAddress` | string | Vendor address |
| `description` | string | Quote description |
| `items` | JSON | Line items array |
| `totalAmount` | number | Total amount |
| `currency` | enum | EUR, USD, GBP |
| `status` | enum | draft, sent, accepted, rejected, expired |
| `validUntil` | Date | Quote validity |
| `notes` | string | Notes |

### ReimbursementRequest

Speaker expense reimbursement.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `speakerId` | FK | Speaker |
| `requestNumber` | string | Request reference |
| `status` | enum | draft, submitted, under_review, approved, rejected, paid |
| `totalAmount` | number | Total amount |
| `currency` | enum | EUR, USD, GBP |
| `notes` | string | Speaker notes |
| `adminNotes` | string | Review notes |

### ReimbursementItem

Expense line item.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `requestId` | FK | Parent request |
| `expenseType` | enum | transport, accommodation, meals, other |
| `description` | string | Description |
| `amount` | number | Amount |
| `date` | Date | Expense date |
| `receipt` | file | Receipt attachment |
| `notes` | string | Notes |

## Routes

### Admin Routes

| Route | Description |
|-------|-------------|
| `/admin/budget/[editionSlug]` | Budget dashboard |
| `/admin/budget/[editionSlug]/transactions` | Transaction list |
| `/admin/budget/[editionSlug]/quotes` | Quote management |
| `/admin/budget/[editionSlug]/invoices` | Invoice attachments |
| `/admin/budget/[editionSlug]/reimbursements` | Reimbursement review |
| `/admin/budget/[editionSlug]/journal` | Financial audit log |

### Speaker Portal

| Route | Description |
|-------|-------------|
| `/speaker/[editionSlug]/reimbursements` | Submit expenses |

## Quote Workflow

```
draft → sent → accepted → (convert to transaction)
          ↓
       rejected
          ↓
       expired
```

1. Create quote with line items
2. Send to vendor (email)
3. Vendor accepts or rejects
4. If accepted, convert to transaction

## Reimbursement Workflow

```
draft → submitted → under_review → approved → paid
                         ↓
                     rejected
```

1. Speaker creates request with items
2. Speaker submits request
3. Admin reviews (approve/reject)
4. If approved, mark as paid after transfer

## Financial Journal

Immutable audit trail logging:

| Action | Entities |
|--------|----------|
| create | budget, category, transaction, quote, invoice, reimbursement |
| update | budget, category, transaction, quote |
| delete | category, transaction, invoice |
| status_change | budget, transaction, quote, reimbursement |
| send | quote |
| accept/reject | quote, reimbursement |
| convert | quote (to transaction) |
| mark_paid | reimbursement |

Export to CSV or PDF for accounting.

## Dashboard Metrics

- **Total Budget** — Planned amount
- **Total Spent** — Sum of paid expenses
- **Total Income** — Sum of paid income
- **Remaining** — Budget - Spent
- **By Category** — Breakdown per category
- **Pending** — Unpaid transactions
