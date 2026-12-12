---
name: buy-to-stock
description: Step-by-step workflow in BaseNote ERP from ordering from a supplier to paying them - purchase order, issue, goods received into stock, bill from the PO, posting it and the payment out. Use when the user wants to buy materials, bottles, caps or packaging, order from a supplier, receive a delivery or pay a supplier for an order, or order printing, boxes, labels or packing.
---

# Workflow: from a purchase order to stock and the supplier paid

Sourcing and stock describe each record and operation; this is the order to run them in. Call
`describe_operation` before the first use of each operation. Decimals and quantities are JSON
strings; values the user may not see are absent, never zero.

**Permissions:** orders and receipts need `manage_sourcing`; an order's prices and its PDF also
`view_supplier_price` (without it prices are absent, so PO lines cannot be checked or edited);
the bill from the PO needs `view_sourcing`, `manage_money` and `view_supplier_price`; posting it
and paying need `manage_money` and `view_supplier_price`. If one is missing, stop at that step and
say who must do it.

## 1. Write the purchase order

- Check the supplier (`parties_list` with `role=supplier`) and the items (`items_list`) exist.
  `supplier_prices_list` with the item gives the supplier's price for the quantity (the tier at
  or below it that applies today).
- `purchase_orders_create`: `supplier`, optional `project`, order date, expected by, `currency`
  (`fx_rate` null: the latest rate), notes and lines: a stocked `item` (received into stock) or a
  description with its unit (printing, packing, filling: billed, never received), `qty`, unit
  price and tax rate (blank: the default rate). Read the lines back to the user.

## 2. Issue it

- `purchase_orders_issue_create` [key] with expected_revision: numbered PO-; the worker renders
  the PDF. Fetch it with `download_file` (`purchase_order_id`) and give the user the link to send
  the supplier: **nothing is emailed**; 404 `purchase_order_pdf_not_ready` means try again in a
  moment. For an order with a `project`, issuing ticks the step of the project's card that
  waits for purchase orders.

## 3. Receive the goods into stock

- `purchase_orders_retrieve`: the lines still expected (`remaining_qty`).
- Ask what actually arrived: quantities, in the item's stock unit.
- `goods_receipts_create` [key]: `purchase_order`, `received_on` (never after today), lines
  `[{po_line, qty}]`. Stock comes in at once at the PO price × rate (GRN-); the PO becomes
  Partially received or Received. A line beyond what the PO line still expects → 422
  `over_receipt`. Check it in `stock_items_list`.
- A wrong receipt is corrected by a stock adjustment, never edited.

## 4. Bill from the PO

- `purchase_orders_bill_create` [key]: `supplier_ref` (their invoice number), `bill_date`,
  `due_date` (default: the supplier's terms): a draft bill of what is not billed yet, at the
  order's prices and tax rates; the answer is the bill's id. 409 `nothing_to_bill` when all is
  billed, 409 `bill_duplicate` when the supplier already has a bill with that reference.
- Compare it with the supplier's invoice; adjust with `bills_update` (expected_revision) if the
  supplier billed differently. Attach their invoice: `upload_file` with `record_type` `bills`
  and `record_id`, or `ask_for_file` when the user holds it.
- The bill counts for the order's project. When its lines serve different projects, name each
  with `project_id` on the line, or `bills_projects_create` [key] afterwards; a stocked item's
  line names none, as stock is costed to its project when used.
- `bills_post_create` [key] with expected_revision: Posted, totals frozen at the bill date's rate.

## 5. Pay the supplier

- `payments_create` [key]: `direction` `out`, `party` (the supplier), `payment_date`, `amount`,
  `currency` (the bill's), `amount_gbp` (the GBP that left the bank, fees included, from the
  bank's receipt; in place of `fx_rate`), `external_ref` (the bank's own reference: a second
  payment carrying it is refused), `method` (`bank_transfer`, `card`, `cash`, `other`),
  `reference`, and `allocations` `[{bill, amount}]` (each ≤ what the bill still owes: 422
  `over_allocation`). An unallocated rest stays on account; `payments_allocate_create` [key]
  allocates it later.
- A bill paid in parts (a deposit, then the balance) takes a payment plan first:
  `bills_instalments_update` (the supplier-invoice-to-bill skill, step 7).
- The bill's payment status becomes part paid or paid.
- Finally `purchase_orders_close_create` [key] with expected_revision: a Received order closes as
  it is; one that will not be fully received needs a `reason`.

## Pitfalls

- Use the same Idempotency-Key only to retry the same posting after an unknown outcome.
- `fx_rate_missing`: no rate for that currency on or before the date; ask the user to add one.
- An issued PO keeps its lines.
- A supplier's invoice with no purchase order behind it is still a bill, never a project cost
  line: the supplier-invoice-to-bill skill.

## Confirm with the user before

Issuing the PO (supplier, lines, total), posting the receipt (items, quantities), drafting and
posting the bill, the payment (amount, date, bill), and closing the PO.
