# The tool catalog

45 tools, in five groups. Every tool declares four MCP annotations:

| Hint | Meaning |
|---|---|
| `readOnlyHint` | The tool does not modify the shop's data. |
| `destructiveHint` | The tool modifies or consumes state that already exists — an overwrite, an approval, a stock movement, a bulk import. |
| `idempotentHint` | Calling it twice with the same arguments leaves the shop as it was after one call. |
| `openWorldHint` | The tool reaches an untrusted, open surface (the public internet). |

**Write** means the tool changes the shop. **Write (destructive)** means it changes or
removes something that already exists — a client should ask the human first.

Every write is gated: it refuses to run until its matching read tool has been called in
the same session **and** the payload carries `confirmed: true`.

---

## Catalog & inventory

| Tool | Effect | What it does |
|---|---|---|
| `get_product_list` | read | List products with pagination and filters (category, status, free-text search). |
| `search_products` | read | Search active products by name, SKU, barcode or description. |
| `get_product_details` | read | One product's full record — category path, prices, description, brand, unit, warranty, per-branch stock. |
| `create_product` | write | Add a product, optionally with opening stock. The category must be a Level 2 sub-category. |
| `update_product` | write (destructive) | Change an existing product — name, SKU, prices, description, category, brand, unit. |
| `update_product_image` | write (destructive) | Attach a product image by `image_url` or `media_id`, as the primary image or into the gallery. |
| `bulk_import_products` | write (destructive) | Import many products from rows. **Two phases**: a dry run returns a plan, a confirmed second call applies it. |
| `get_product_stock` | read | One product's current quantity, alert threshold, unit and selling price. |
| `adjust_stock` | write (destructive) | Increase or decrease stock for one or more products, with a movement audit trail. |
| `get_inventory_overview` | read | Total products, total retail value, and the out-of-stock and low-stock counts for the branch. |
| `get_low_stock_items` | read | Products at or below their alert quantity, or out of stock. |
| `get_pending_stock_list` | read | Products with an in-flight purchase order awaiting arrival confirmation. |
| `confirm_stock_arrival` | write (destructive) | Receive the pending purchase orders for a product in one transaction. |

## Categories, brands & units

| Tool | Effect | What it does |
|---|---|---|
| `list_categories` | read | The three-level category tree, filtered by level, name or active state. |
| `find_or_create_category` | write (destructive) | Look up a category by id, or resolve-or-create one by name under a named parent. |
| `update_category` | write (destructive) | Rename a category, move it, change its description, or deactivate it — never deeper than three levels. |
| `create_brand` | write | Add a brand, optionally linked to sub-categories. |
| `update_brand` | write (destructive) | Rename a brand, change its logo or description, relink it, or deactivate it. |
| `create_unit` | write | Add a unit of measure, optionally linked to sub-categories. |
| `update_unit` | write (destructive) | Rename a unit, change its short name, relink it, or deactivate it. |
| `list_master_data` | read | Brands, units and warranties in one call, so an id can be resolved by name. |
| `list_enums` | read | The enum values used across the app — status codes, types, payment methods. |

## Sales

| Tool | Effect | What it does |
|---|---|---|
| `create_sale` | write | Record a sale invoice with line items, an optional discount, shipping and an initial payment. |
| `get_sales_summary` | read | Sales count, revenue, paid, due, average ticket and a payment-status breakdown over a date range. |
| `get_pending_sale_returns` | read | Sale returns waiting for approval. |
| `approve_sale_return` | write (destructive) | Approve a pending return: re-credit the customer, re-stock the goods. |
| `get_customer_ledger` | read | A customer's transactions and running balance. |
| `record_customer_payment` | write | Record a payment received from a customer, against a sale or on account. |

## Purchases & suppliers

| Tool | Effect | What it does |
|---|---|---|
| `create_purchase` | write | Record a purchase from a supplier with line items and an optional initial payment. |
| `get_purchase_summary` | read | Purchase intake totals and growth over a date range, grouped by supplier, date, month or status. |
| `get_supplier_ledger` | read | A supplier's transactions and running balance owed. |
| `record_supplier_payment` | write | Record a payment made to a supplier, including a non-cash rebate. |

## Finance

| Tool | Effect | What it does |
|---|---|---|
| `get_dashboard_stats` | read | Today's sales, yesterday's, growth, cash on hand, bank balance, stock value, low-stock count, receivables and payables. |
| `get_cashbook_summary` | read | Period receipts and payments, the running balance, and a daily opening/receipts/payments/closing breakdown. |
| `get_income_statement` | read | Profit and loss over a date range: net sales, expenses, other income, net profit and margins. |
| `get_balance_sheet` | read | Assets, liabilities and equity as of a date, with the line items behind each. |
| `get_profit_analysis` | read | Revenue grouped by product, customer or transaction. |
| `get_expense_report` | read | Expense totals by category group, with the items behind each. |
| `record_expense` | write | Record a single expense and its ledger entry. |
| `list_expense_categories` | read | The expense categories, filtered by name or active state. |
| `get_pending_owner_transactions` | read | Owner-capital transactions waiting for approval. |
| `record_owner_transaction` | write | Create a **pending** owner-capital transaction — no financial impact until it is approved. |
| `approve_owner_transaction` | write (destructive) | Approve a pending owner-capital transaction: cashbook, owner ledger and capital balance in one transaction. |
| `get_business_settings` | read | The approved business settings — general, contact, featured content and the safe AI identity. |
| `update_business_settings` | write (destructive) | Write a confirmed patch to the approved business settings. |

---

## What the tools do NOT do

- **They do not move money.** The sale, purchase, payment and expense tools record
  entries in the shop's own ledger — who owes whom, what was sold, what was spent. No
  funds move and no payment is initiated; settlement happens in your own payment
  gateway.
- **They do not reach the internet.** The generic outbound-fetch tool is not part of the
  published catalog.
- **They do not invent identifiers.** Every product, customer, supplier, owner and
  branch id must come from a list or search tool first.

---

**← Back to [the documentation](index.html)**
