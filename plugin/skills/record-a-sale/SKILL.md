---
name: record-a-sale
description: Record a sale invoice against a shop's stock — the "take this order" workflow. Use when the user wants to bill a customer, create an invoice, record what was sold, or reduce stock by selling it.
---

Use this skill when the user wants to record a sale in the shop's books.

Every call runs inside ONE shop and ONE branch — the credential you were given is
bound to both.

## The gate you cannot skip

A mutating tool is REFUSED until its matching read tool has already been called
in the same session **and** the payload carries `confirmed: true`. A refusal is
a normal outcome, not an error to work around. Do not retry a refused write
with different arguments to get past it.

The read partner for `create_sale` is `get_product_stock`.

## 1. Check the stock before you promise anything

For each line item, call `get_product_stock` with the product id or the SKU.
If the quantity available is short of what the user asked for, say so and ask
what to do — do not silently sell less or sell something else.

## 2. Take the details

You need, from the user or from the conversation:

- the product and the quantity for each line;
- the customer, if the sale is on account (`record_customer_payment` handles the
  money side separately);
- the payment method, if an initial payment is included;
- an optional discount and shipping.

A product id or SKU that the user gave but no tool has confirmed is NOT
confirmed. Look it up with `search_products` first.

## 3. Confirm, then write

1. Summarise the sale back to the user — the lines, the quantity, the price —
   and ask them to confirm it.
2. Call `create_sale` with `confirmed: true`.
3. Report the invoice number and the total the tool returned.

Never create a sale to "check what happens", and never create one twice because
the first answer looked wrong — read the returned `error` first.

## What the tool does NOT do

`create_sale` records an invoice in the shop's own ledger. It does not move
money and it does not charge a card — settlement happens in the shop's own
payment gateway. Do not tell the user that a payment was taken.
