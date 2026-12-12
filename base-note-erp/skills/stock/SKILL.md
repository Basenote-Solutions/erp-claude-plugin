---
name: stock
description: Items and stock in BaseNote ERP - items and materials with their identifiers (CAS, EC, INCI), pack-size unit conversions, documents and ids in other systems, units of measure, material types, product classes and inventory categories, stock on hand per item, adjusting a count, and importing opening stock. Use when the user asks what is in stock, a stock count or correction, loading opening stock, or adding or changing an item, its CAS number, pack size, unit, SDS or category.
---

# Stock: items, stock on hand and adjustments

Stock is what BaseNote (or a client, for client-supplied oil) holds of each item. Every change is
a stock move that never changes; balances and the average cost follow from the moves. BaseNote's
own stock carries value at average cost; client-owned stock carries none.

## Records

- **Item** (code, name, class, inventory category, stock unit, stocked): tabs per category: Raw
  chemical, Accord, Finished oil, Bottle, Cap, Packaging, Sample, Finished goods, Other. Class
  `raw_material`, `packaging`, `intermediate`, `bulk`, `finished_good`, `kit`, `service` or
  `utility` (a service or utility is never stocked). Status active or archived; a material (raw
  material, intermediate, bulk, utility) also has a material type and Material status Draft,
  Approved, Needs updated documentation, Blocked (see lab-and-alchemy).
- **Stock group**: each inventory category belongs to one of three kinds of stock, kept apart
  in every list and picker: `finished` (finished perfumes and samples), `production` (production
  materials: bottles, caps, packaging, finished oil) or `lab` (lab chemicals: raw chemicals,
  accords); a category may also have none. An item's `stock_group` is its category's. A stocked
  item created without a category takes its class's (raw material: raw chemical, intermediate:
  accord, bulk: finished oil, packaging: packaging, finished good or kit: finished goods).
- **Stock on hand**: one row per item: On hand (BaseNote's own) and Client-owned; Average cost
  and Stock value only with `view_cost`.

## Operations

Call `describe_operation` before the first use of each operation for its exact body.

Items
- `items_list` (filter `category`, `stock_group` (one, or several comma-separated),
  `item_class`, `material_status`, `status`, `search` by code, name or identifier, `code` exact;
  `order=stock_group` lists each group together), `items_retrieve` (the item with its `material` profile,
  `identifiers`, `uom_conversions`, `documents` and `external_refs`; its stock is `stock_items_list` with `item`).
- `items_create` / `items_update` (PUT: every field, expected_revision): code, name, class (fixed
  once created), category and stock unit; a material
  adds its `material` profile (`material_type`, chemical, trade and INCI names, density).
- Before `items_create`, call `items_similar_retrieve` with the `code` and `name` (and `cas` or
  `ec` when known); before `items_identifiers_create` with a CAS or EC number, call it with `cas`
  or `ec` and `exclude` (the item). It lists the items with the same code, name, synonym, CAS or
  EC number (`inactive`: archived). Show any match and ask; it warns and refuses nothing.
- `items_archive_create` / `items_restore_create` (expected_revision; a restored material returns
  to Draft).
- Every write to an item or its parts below sends the item's `expected_revision` and answers the
  whole item with its new `revision`: use that one for the next write.
- Identifiers: `items_identifiers_create` (`scheme` `cas`, `ec`, `inci`, `synonym` or
  `supplier_code`, `value`; CAS and EC numbers are checked), `item_identifiers_destroy` (path pk =
  the identifier's id, `query.expected_revision`). To change one, delete it and add the new one.
- Pack sizes: `items_uom_conversions_create` (`uom`, `factor` = stock units in one `uom`; one of
  the two units is a count unit, such as `pcs` at `"25"` for a 25 kg pack of an item stocked in
  kg), `item_uom_conversions_destroy` (path pk = the conversion's id, `query.expected_revision`;
  409 `conflict` while a supplier item or price uses that unit).
- Documents: `items_documents_create` (`attachment_id`: a finalized upload of doc_type `sds`,
  `coa`, `allergen_declaration`, `ifra_info`, `vegan_origin_declaration`, `tds`,
  `composition_declaration` or `regulatory_evidence`), `items_documents_destroy` (path `pk` and
  `attachment_id`, `query.expected_revision`): removes the link, the file stays.
- Ids in other systems: `items_external_refs_create` (`system`, `external_id`; 409 `conflict`
  when that id is already mapped in that system), `items_external_refs_verify_create` (path `pk`
  and `ref_id`) marks it reviewed by the user. No operation edits or deletes a ref.

Reference data
- Units: `uoms_list` (seeded `kg`, `g`, `L`, `mL`, `pcs`), `uoms_create` (`code`, `name`,
  `dimension` `mass`, `volume` or `count`, `scale` = decimal places 0 to 6, `factor` = kg, L or
  pcs in one unit), `uoms_archive_create`. No operation edits a unit.
- Inventory categories (the tabs): `inventory_categories_list`, `inventory_categories_create`
  (`code`, `name`, `position`, `stock_group`), `inventory_categories_update` (PUT `name` and
  `position`, and `stock_group` to change it; the code stays),
  `inventory_categories_archive_create`.
- Material types (a material profile's `material_type`): `material_types_list`,
  `material_types_create` (`code`, `name`), `material_types_archive_create`.
- Product classes (a formula version's `product_class`): `product_classes_list`,
  `product_classes_create` (`code`, `name`, `ifra_category`), `product_classes_archive_create`.
- Category, type and class codes are lower-case: a letter, then letters, digits or `_`. An
  archived row stays on the records using it and is refused for new use; no operation restores
  one.

Stock and postings
- `stock_items_list` (`item`, `category`, `stock_group`, `q`, `in_stock=true`): one row per
  stocked item with what is on hand.
- Stock comes in when a purchase order's goods are received (`goods_receipts_create`: the
  sourcing skill) and goes out when an invoice selling a stock item is issued.
- `stock_adjust_create` [key]: the way to put a count right. Lines `[{item, qty}]` with a signed
  quantity (`"-5"` takes away), a `reason` and an optional `effective_date` (default today); a
  gain enters at the average cost, or a typed `unit_cost` only while the item has none.
- `stock_receive_create` [key]: stock that arrives without a purchase order (found, gifts, a
  client's own oil): lines `[{item, qty, unit_cost}]` (GBP per stock unit, `view_cost`), or
  `owner` for a client's stock, which takes no cost; an optional `project` links the posting.
- `stock_issue_create` [key]: stock used up, out at average cost: lines `[{item, qty}]`, for a
  project (`source_type` `projects.project`, `source_id`) or with a `reason`.
- Each posting answers its move group (`id`, `moves`).
- Stock value: `run_report` `stock_value` (`view_cost`).
- Price history of an item: `run_report` `item_prices_paid` (each purchase once: issued
  purchase orders, and posted bills that bill no order) and `item_list_prices` (each supplier's
  list prices), both with `item`; they need `view_catalog` and `view_supplier_price`. Each row
  carries its change in percent from the previous price of the same supplier, unit and currency
  (`paid_change_pct`, `list_change_pct`; null for the first): report it as given, never work it
  out again.

Opening stock import
- `import_types_list` shows the `opening_stock` template: columns `item` (code), `location` (code:
  `LAB`), `qty` (stock unit), `unit_cost` (GBP; blank for client-owned), `owner` (client's name;
  blank = BaseNote), `lot_no`, `expiry`. It posts one receipt. It needs `view_inventory`,
  `manage_inventory` and `view_cost` (the file holds costs).
- Steps: `upload_file` the CSV (`text`, content_type `text/csv`, doc_type `import`) →
  `imports_create` [key] (`attachment_id`, `import_type` `opening_stock`) → `imports_retrieve`
  until ready → `imports_check_create` (writes nothing; show the issues) → `imports_apply_create`
  [key]. A CSV with the exact template headers is read directly; any other document goes to the
  AI reader. Opening stock lands only where none is, so a file is never posted twice.

## Rules that make writes succeed

- Reads need `view_inventory`; postings `manage_inventory`. Items and material types:
  `view_catalog` / `manage_catalog`. Inventory categories, units and product classes are
  settings: `manage_settings`. Verifying an external ref: `approve_material`.
- Every posting takes an Idempotency-Key: pass `idempotency_key` (a new UUID you make per
  intent); if the connection drops, retry with the same key and body and it is never made twice.
- Quantities are JSON strings in the item's stock unit, at its scale (kg 6 dp, g 3, L 6, mL 3,
  pcs 0); finer → 422 `invalid_quantity`. Dates `YYYY-MM-DD`, never after today (422
  `effective_date_in_future`).
- An outbound quantity never exceeds what is on hand: a shortage refuses the whole posting with
  409 `insufficient_stock`; its details list each line's requested and available quantity, and
  nothing is written. Show them; never split the posting to force it through.
- An adjustment and an issue without a source need a `reason` (422 `reason_required`). A receipt
  of BaseNote stock without a `unit_cost`, or a gain on an item with no average cost and no
  typed cost → 422 `cost_missing`.
- An item's class never changes. Its stock unit is locked once it has stock moves (409
  `uom_locked`); before then, remove its pack-size conversions to change the unit.
- Costs are hidden without `view_cost`: **absent, never zero**.

## Common jobs

1. **What is in stock?** `stock_items_list` with `q` (or `item`); add `stock_group` for one kind
   of stock.
2. **Correct a count:** read the row, compute nothing yourself: ask the counted quantity, then
   `stock_adjust_create` [key] with the signed difference and the user's reason.
3. **Add an item's CAS number, pack size or SDS:** `items_retrieve` for its `revision`, then
   `items_identifiers_create`, `items_uom_conversions_create`, or `upload_file` (doc_type `sds`) →
   `items_documents_create`; each answer carries the next `revision`.

## Pitfalls

- A posting is never edited: a mistake is put right by another adjustment, with its reason.
- Client stock has no value.
- `items_retrieve` shows no stock figures: read `stock_items_list`.
- An archived item can be restored; an archived unit, category, material type or product class
  cannot be through the connector.

## Confirm with the user before

Every adjust, receive or issue (item, signed quantity, reason), applying an import, deleting an
identifier, a pack-size conversion or a document link, archiving anything, and adding or verifying
an external ref (it is never edited or deleted).
