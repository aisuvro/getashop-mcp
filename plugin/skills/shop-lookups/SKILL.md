---
name: shop-lookups
description: Find products, check stock and read a shop's numbers — the daily "what does the shop look like right now?" workflow. Use when the user asks about products, prices, stock levels, low-stock items, sales figures, the cashbook, or a customer's or supplier's balance.
---

Use this skill when the user asks what a shop's products, stock or numbers look like.

Every call runs inside ONE shop and ONE branch — the credential you were given is
bound to both. Never act for another shop or another branch, and never claim to
have changed one that is not named there.

## 1. Find the product before anything else

Never invent a product id, a SKU, a customer id or a supplier id. Every one of
them has to come from a search or a list tool.

| The user says | Call |
|---|---|
| a product name | `search_products` with the name |
| a SKU or a barcode | `search_products` with the term |
| "my products" | `get_product_list` |
| "what's low?" | `get_low_stock_items` |
| "how much stock does X have?" | `get_product_stock` with the id or SKU |

`get_product_details` takes either the product id or the SKU and returns the
three-level category path, the prices, the description, the brand, the unit and
the per-branch stock snapshot. Prefer it over a list when the user wants detail.

## 2. Read the numbers

| The user asks | Call |
|---|---|
| "how are we doing?" | `get_dashboard_stats` |
| "sales this month" | `get_sales_summary` |
| "what's in the cashbook?" | `get_cashbook_summary` |
| "profit and loss" | `get_income_statement` |
| "what do we owe / own?" | `get_balance_sheet` |
| "our expenses" | `get_expense_report` |
| "what does customer X owe?" | `get_customer_ledger` |
| "what do we owe supplier Y?" | `get_supplier_ledger` |

Pass ISO dates (`YYYY-MM-DD`) when the user names a period. The reports default
to the current month.

## 3. Report it plainly

- Report what the tools returned. Do not re-derive, re-round or recompute a
  monetary value — the server returns them already validated.
- If a tool answers `ok: false`, it FAILED. Surface its `error` message
  verbatim, do not paraphrase it and do not retry a write.
- If the shop has no data in the period you asked for, say so rather than
  filling the gap.

## What you must not do

- Never state a price, a balance or a quantity that no tool returned.
- Never write. This skill is read-only — a write belongs to the sale and
  catalogue workflows.
