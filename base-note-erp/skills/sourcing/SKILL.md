---
name: sourcing
description: Buying in BaseNote ERP - suppliers and supplier items, a supplier's ids in other systems (external refs), supplier availability, each supplier's one price list with MOQ tiers, purchase orders (issue, close, cancel, PO PDF), marking an order's goods received into stock and bills from POs. Use when the user mentions a supplier, vendor, MOQ or price tiers, a price list, a PO or purchase order, a delivery or goods received.
---

# Sourcing: suppliers, prices, orders and deliveries

Sourcing buys raw chemicals, accords, bottles, caps, packaging, printing and freight. It keeps each
supplier's price list, orders, and marks the goods received so they are in stock. Bills and
payments out belong to money (see the money skill); the full chain is buy-to-stock.

## Records and statuses (UI labels)

| Record | Number | Statuses |
|---|---|---|
| Supplier (a party with the supplier role) | - | supplier types: factory, bottle, cap, packaging, chemical, printing, freight, other |
| Supplier item (supplier code, unit, MOQ, pack sizes, lead time, Incoterm, approval, preferred) | - | approval: not required, pending, approved, rejected |
| External ref (the supplier's id in another system) | - | unverified until reviewed |
| Supplier price (one list per supplier) | - | applies between its Valid from and Valid to |
| Purchase order | PO- | Draft → Issued → Partially received → Received → Closed; Cancelled |
| Goods receipt (an order's Received) | GRN- | posted in one step |

A purchase order is numbered when issued (a draft has no number), a receipt when posted.

## Operations

Call `describe_operation` before the first use of each operation for its exact body.

Suppliers and supplier items
- `parties_list` with `role=supplier` (and `supplier_type`, `search`): the Suppliers list.
  `parties_create` with `roles: ["supplier"]` and `supplier_types`: New supplier;
  `parties_contacts_create` adds its contact. Before either, `parties_similar_retrieve` (`name`,
  `email`, `phone`, `identifier`, `role` `supplier`) or `contacts_similar_retrieve` lists the
  records alike: show any match and ask, so one supplier is one party.
- `suppliers_items_list` / `suppliers_items_create` (path pk = the supplier): what it sells of each
  item (`item`, `supplier_code`, `uom`, `moq`, `pack_sizes`, `lead_time_days`, `incoterm`,
  `approval_status` default `pending`, `preferred`: one per item, 409 `conflict` on a second).
  `supplier_items_retrieve` (with its linked documents) / `supplier_items_update` (PUT: every
  field, expected_revision). `supplier_items_documents_create` (expected_revision, `attachment`)
  links a finalized upload (doc_type `sds`, `coa`, `supplier_document` and the other material
  kinds: certificates, SDS).
- `supplier_availability_list` (`item`, required: that item's supplier items) /
  `supplier_availability_update` (path = the supplier item; `status`): what the supplier reported
  (`available`, `low_stock`, `out_of_stock`, `discontinued`, `unknown`). Never calculated from
  stock.
- `suppliers_external_refs_list` (path pk = the supplier): its ids in other systems (`system`,
  `external_id`, `verified_at` null until reviewed). `suppliers_external_refs_create` (`system`
  such as `alchemy`, `external_id`) maps an active supplier; 409 `conflict` when that id is
  already mapped in that system. `suppliers_external_refs_verify_create` (path `pk` and `ref_id`,
  no body) marks it reviewed by the user. No operation edits or deletes a ref.

Supplier prices (MOQ tiers)
- `supplier_prices_list` (filter `item`, `supplier`): every price, grouped by item. Each supplier
  has one price list: no versions, no drafts, no publishing.
- `supplier_prices_create` adds a price: `supplier_item`, `currency`, `tier_qty` (the From
  quantity; 0 = every quantity), `uom`, optional `pack_size`, `supplier_unit_price`,
  `valid_from`, `valid_to` (null: open-ended). It applies at once and takes over from its
  `valid_from`: the earlier price of the same supplier item, currency, unit and tier ends the
  day before.
- `supplier_prices_update` (PUT) changes a price; 409 `price_overlap` when it would apply on the
  same day as another price of the same supplier item, currency, unit and tier.
  `supplier_prices_destroy` removes one.
- A tier applies from its quantity up: the price for a quantity is the highest tier at or below
  it on the date.
- Bulk: the `supplier_prices` import adds its rows to each supplier's price list; the `suppliers`
  import adds suppliers and supplier items. The import steps are in the erp-basics skill.

Purchase orders
- `purchase_orders_list` (`open=true`: issued or partly received; `status`, `supplier`,
  `project`, `search` by number), `purchase_orders_retrieve` (lines with `received_qty` and
  `remaining_qty`; `has_pdf`).
- `purchase_orders_create` / `purchase_orders_update` (PUT, Draft only, expected_revision):
  supplier, project, order date, expected by, currency, rate, notes, lines:
  a stocked item (received into stock) or a description (a service such as filling: billed, never
  received), qty, unit price, tax rate (blank: the default rate).
- `purchase_orders_issue_create` [key] (expected_revision): numbers it PO- and has the worker
  render its PDF. On an order with a `project` it ticks the step of the project's card that
  waits for purchase orders to be issued.
- `purchase_orders_pdf_retrieve`, or `download_file` with `purchase_order_id`: a 5-minute link;
  404 `purchase_order_pdf_not_ready` until the worker has made it (retry shortly).
- `purchase_orders_close_create` [key]: ends an issued, partly received or received order (a
  `reason` unless fully received: 422 `reason_required`). `purchase_orders_cancel_create` [key]: a
  draft, or an issued order nothing was received on (a reason unless draft; its number is kept).
  Both take expected_revision.
- `purchase_orders_bill_create` [key] (`bill_date`, `supplier_ref`, `due_date`): a draft bill of
  what the lines have not been billed yet, at the order's prices and tax rates, for an issued,
  received or closed order; it answers the bill's id. 409 `nothing_to_bill` when all is billed.
  The bill counts for the order's project unless a line names another
  (`bills_projects_create` [key]). Posting and paying it: `bills_post_create` [key], then the
  supplier-invoice-to-bill skill from its step 5 (the file, the plan, the payments).

Goods received
- `goods_receipts_create` [key]: `purchase_order` (Issued or Partially received), `received_on`
  (default today, never later), lines `[{po_line, qty}]`. Stock comes in at once at the order's
  price × its rate per stock unit, numbered GRN-; the order reads Partially received, then
  Received. `goods_receipts_list` (filter `purchase_order`, `item`), `goods_receipts_retrieve`.

## Rules that make writes succeed

- Permissions: orders and receipts read with `view_sourcing` and write with `manage_sourcing`.
  Supplier items, prices, external refs and availability are catalog records: `view_catalog` to
  read, `manage_catalog` to write, `publish_supplier_prices` to add, change or remove a price,
  `approve_material` to verify an external ref.
- The PO PDF and `supplier_prices_list` also need `view_supplier_price`; the bill from a PO needs
  `view_sourcing`, `manage_money` and `view_supplier_price` (no `manage_sourcing`).
- Without `view_supplier_price`, prices and totals are **absent, never zero**. Say the role does
  not show them. A PO edit resends every line with its price, so it cannot be built from a read
  that hides them: stop and say who must do it.
- [key] operations take an Idempotency-Key: pass `idempotency_key` (a new UUID you make per
  intent); after an unknown outcome retry with the same key and body. Edits and commands send the
  record's current `expected_revision`.
- Decimals and quantities are JSON strings (`"1000"`, `"2.45"`). Receipt quantities are in the
  item's stock unit.
- A receipt line never exceeds what its PO line still expects (422 `over_receipt`).
- 409 `sourcing_document_state`: the document's status does not allow the action (an issued
  order's edit, a receipt against an order that is not open).
- `fx_rate` null takes the latest rate on or before the document date; `fx_rate_missing` means
  none exists: ask the user to enter one (Settings, Currencies). GBP is always 1.

## Common jobs

1. **Price for a quantity:** `supplier_prices_list` with the item; pick the tier at or below the
   quantity that applies today.
2. **Order:** `purchase_orders_create` with the lines, check them with the user, then
   `purchase_orders_issue_create` [key]. Nothing is emailed: the user sends the PDF.
3. **Receive a delivery:** `purchase_orders_retrieve` for the lines still expected; confirm the
   quantities; `goods_receipts_create` [key]; report GRN-.
4. **Open orders:** `purchase_orders_list` with `open=true`; overdue = expected date before today.
5. **Enter or change a price:** `supplier_prices_create` per supplier item and tier, with the day
   it applies from as `valid_from`; the earlier price ends by itself.
6. **Printing, packing or another service** (things that are not catalog items): a description
   line on the order (its unit, quantity and price), then the supplier's invoice as a bill with
   `purchase_orders_bill_create` [key]. A description line is billed and never received.

## Pitfalls

- A wrong receipt is never edited: correct it with a stock adjustment (stock skill), with a reason.
- A supplier item starts with approval `pending`. A formula's costing (formula costs, the project
  calculator) reads prices only of supplier items whose approval is `approved` or
  `not_required`: set it with `supplier_items_update`.
- Supplier names and prices are confidential: do not put them in anything for outsiders unless the
  user asks.
- A supplier's invoice is a bill (from its purchase order, or entered on its own: the
  supplier-invoice-to-bill skill), never a project cost line.

## Confirm with the user before

Issuing, closing or cancelling a PO (show supplier, lines and totals), posting a goods receipt (it
moves stock), adding, changing or removing a price (it applies at once), drafting a bill, and
adding or verifying an external ref (it is never edited or deleted).
