---
name: erp-basics
description: How to work in BaseNote ERP through its connector - which tool to use, how to find and call any operation, and the rules every read and write follows (permissions, decimals, revisions, idempotency keys, errors, confirmation) and the house rules for where each kind of record belongs. Also what no area skill covers - tasks on any record (the board and its lists, moving and blocking, checklists, comments, files, links, covers, watching, templates and copies, the calendar, labels), notifications and their preferences, the import tool (import types, template CSVs, documents read by AI, check and apply), the files library, uploads and their doc types, and settings (company details, users and roles, numbering series, AI connections). Use it whenever the user asks anything about the ERP, its records, reports or tasks, before the area skills, and for a task board or a blocked task, a notification, importing a spreadsheet, PDF or photo, attaching a file, adding or deactivating a user, roles or company settings.
---

# BaseNote ERP: the basics

BaseNote ERP covers CRM and quotes, marketing (AI Search Radar), private-label (PL)
projects, sourcing, contract manufacturing, the lab and the Alchemy formulation engine, stock,
compliance and light money (no ledger). Through the connector you act **as the signed-in user**:
exactly their role's permissions, every change recorded under their name with the connection source in
History.

## House rules

How the company keeps its records. Follow them without being asked. When what the user asks
would put information somewhere else (an invoice typed as a note, an address left in a task),
say where it belongs and offer to put it there.

1. **Every client, supplier and partner is a party.** Its address, contacts and role are on
   the party, never in a task note. An address or phone number you come across in a note or a
   message goes onto the party.
2. **Every order is a project from its first day**, with its SKUs, quote and stage kept
   current: the stage says where the order really stands. An order that began elsewhere is
   caught up with the backfill-an-order skill.
3. **Money in is recorded when it lands**: a deposit and a balance are invoices with their
   payments, not notes.
4. **Money out is recorded when it leaves**: each supplier invoice is a bill with its file,
   the GBP that actually left the bank (fees included) and the bank's reference, and each
   line names its project. It is never a project cost line (supplier-invoice-to-bill).
5. **Every task has a real owner and a link**: owned by the person doing it, linked to its
   deal or project, with a due date. An outside person is named on the card or the step.
6. **Every file lives on its record**: an invoice on its bill; designs, briefs and approvals
   on the project. You attach it, or ask the user for it in the conversation. A document
   that belongs to no one record (a signed agreement, a company certificate) goes in the
   files library.
7. **Briefs and handovers start from the ERP**: when a brief needs something the ERP does not
   hold, add it to the ERP first, then print the brief (brief-an-outside-person).
8. **A weekly review** clears overdue tasks, projects with no movement, deals with no value
   and cards with no record (weekly-review).

Figures follow the same idea: a total, a conversion, a margin or how closely two perfumes
match comes from the ERP, never from your own working.

## Which tool

| Need | Tool |
|---|---|
| Find a record by name, number or code | `search` (all types the user may read), then `get_record` |
| One record with its history, open tasks and web link | `get_record` (type = API collection such as `invoices`, or `money.invoice`) |
| Who the user is, and what needs attention | `my_work` (their user id, timezone and business date; open tasks, unread notifications, Home widgets) |
| Figures across records | `run_report` (no name: the catalogue and its parameters) |
| Anything else | `find_operations` → `describe_operation` → `read` (GET) or `write` |
| An area's rules and steps, when its skill is not loaded | `how_to` (topic = the skill's name) |
| A PDF, attachment or export | `download_file` |
| A file onto a record | For a project, task, bill, expense or entry of the files library: `upload_file` with `record_type` and `record_id`, or `ask_for_file` when the user holds the file. Any other record: `upload_file`, then link it with `write`. (A selected ChatGPT attachment: pass `file`; a file on disk: give its `size`, run the answer's curl in your sandbox, then finish with `attachment_id`) |

Area skills name the operations for each job: crm-and-quotes, marketing-radar, pl-projects,
sourcing, manufacturing, stock, lab-and-alchemy, compliance, money, reports; and the
workflows lead-to-invoice, backfill-an-order, supplier-invoice-to-bill,
brief-an-outside-person, weekly-review, brief-to-formula, buy-to-stock, fill-to-ship,
radar-scan.

## Calling operations

1. `find_operations` with a few words ("issue invoice", "stock receive") or an `area`.
2. `describe_operation` before the first use of an operation in a conversation: it gives the path
   parameters, query parameters, the resolved body schema, the error codes and whether an
   Idempotency-Key is needed. Never guess field names.
3. `read` with `operation_id`, `path_params` (e.g. `{"pk": "<uuid>"}`) and `query`; `write` adds
   `body`. Most paths take `pk`; tasks take `task_id`, checklist steps `item_id`, notifications
   `notification_id` and users `user_id`.

Lists answer `{"items": [...], "next_cursor": ...}`, 50 a page: pass `query.limit` (up to 200)
and `query.cursor` for the next page. A few short lists (users, roles, import types, a task's
files) answer a plain array. Most lists take a text filter (`search` or `q`) and status filters:
describe the list operation to see them.

`get_record` shows a record's ten latest history events; `history_list` (`entity_type` such as
`projects.project`, `entity_id`) pages through all of them.

## Values

- Money, quantities, percentages, densities and rates are **JSON strings** (`"12.50"`), never
  numbers; a number is refused (422).
- Business dates are `YYYY-MM-DD`; timestamps are UTC with `Z`.
- Every money document has its own currency; the base currency is GBP.
  Leave `fx_rate` null to take the latest rate entered on or before the document's date.
- No arithmetic of your own for totals, conversions or availability: read them from the API
  (calculators and previews exist for that).
- **Hidden values are absent, never zero.** Four permissions hide fields everywhere:
  `view_cost` (costs, stock value), `view_sales_price` (quotes, invoices, licence fees, deal
  values), `view_supplier_price` (supplier prices, POs, bills) and `view_formula_pct` (formula
  percentages). If a figure is missing, say the user's role does not show it.

## Writes

- **Confirm first.** Before any `write`, say in one or two lines what will change (record, field,
  amount, quantity, status) and wait for the user's go-ahead. Postings are real: stock moves,
  issued invoices, payments and releases are corrected only by their own reversing commands
  (adjustment, void, cancel), never edited away.
- **Look for a duplicate before creating.** These types each have a `similar` read: call it
  with what you are about to save, before the create. `parties_similar_retrieve` (clients and
  suppliers: `name`, `email`, `phone`, `identifier`, `role`), `contacts_similar_retrieve`
  (`party`, `name`, `email`, `phone`), `leads_similar_retrieve` (`name`, `company`, `email`,
  `phone`), `items_similar_retrieve` (`code`, `name`, `cas`, `ec`), and for money
  `bills_similar_retrieve`, `expenses_similar_retrieve` and `invoices_similar_retrieve`. The
  answer lists up to five records alike, each with its `name`, `path`, `reason` (`name`,
  `email`, `phone`, `identifier`, `code`, `cas`, `ec`, `reference` or `amount_date`) and
  `inactive`. Names are compared without case, spaces, punctuation or company endings such as
  Ltd; phone numbers on their last nine digits. Show the user every match and ask whether to
  use that record instead; an empty list means go ahead. It warns and never refuses a create.
- **Edits carry `expected_revision`**: the record's current `revision` from a read. A 409
  `stale_revision` means someone changed it: read it again, show the difference, ask again.
- **Idempotency keys**: stock and money postings and other one-time commands (a project's stage
  move, starting or applying an import, a report export) need one (`describe_operation` says
  `idempotency_key: true`). Make a new UUID for each intent and pass it as `idempotency_key`; if
  the outcome is unknown (5xx, timeout, `idempotency_in_flight`, `concurrency_conflict`) retry
  with the **same key and the same body**: it is made once. A new intent gets a new key.
  422 `idempotency_key_reused` means the body changed.
- Show the missing input and the record where the user can supply it. Project stage changes and optional task checklists are independent.

## Errors

Errors come back as `{"error": {"code", "message", "details"}}` with the HTTP status:
- 422 `validation_error`: `details.fields` names each bad field.
- 403 `permission_denied`: the user's role cannot do it; tell them, don't retry.
- 404 `not_found`: wrong id, or a record they may not read.
- 409: `stale_revision`, `insufficient_stock` (details list each shortage), or a rule conflict.
- 429 `rate_limited`: wait and retry.

## Tasks on any record

crm-and-quotes and pl-projects show how to create, complete and reopen tasks; the rest is here.
Any signed-in user reads the tasks they may see (unlinked ones, and those on record types they
may read); every write but watching needs `manage_tasks`. An administrator may narrow what a
user sees to some businesses, labels or kinds of card, or to the cards they are on; a task the
user owns, is a member of or has a step on always shows, and a task outside their view answers
404. Call `describe_operation` for the bodies.

- **Read**: `tasks_list` (filters: `owner` or `person`, a user id or `me`, where person also
  finds tasks they are a member of; `status`, where `open` means To do, Doing or Blocked; `due`
  `overdue`, `today` or `week`; `label`; `record_type` with `record_id`; `search`;
  `business`, a business id; `contact`, an outside person's contact id; `unlinked` true for
  the open tasks nobody has linked or marked as about no record; `archived` true for the
  archived tasks instead of the live ones),
  `tasks_retrieve`, and `tasks_board_retrieve`: the same filters but status, as the board's own
  lists in order (`task_lists_list`; each list has a `status`, which is what its tasks are),
  each with its `count` and at most 200 cards in their hand-made order. Done tasks stay on the
  board until they are archived.
- **What a task is about**: a new task says so. `tasks_create` takes `record_type` with
  `record_id` (the types: `task_record_types_list`), or `no_record: true` for one about no
  record; with neither it answers 422 on `record_type`. Ask which deal or project it is for
  before choosing `no_record`. `task_records_retrieve` (`number`) finds the record a number
  names (a project's PL-, a deal's D-, a purchase order, work order or parcel; 404 when
  nothing the user may read carries it). `tasks_record_update` (`expected_revision` with
  `record_type` and `record_id`, or with `no_record: true`) links a task later, to a record
  its owner, members and step people may all read; a record's own card keeps its record.
- **Outside people**: a task or a step names the outside person doing it with `contact_id`,
  a contact with no login (`contacts_list`; `role=partner` for the company's partners). The
  answer shows them as `contact_name`. The owner stays a user, and the person gets the work
  on a printed brief (brief-an-outside-person).
- **Steps that tick themselves**: a step with `completes_on` waits for an action on the
  task's record and is ticked, by whoever did it, when that action is recorded: `quote_sent`,
  `deposit_invoice_issued`, `balance_invoice_issued`, `rfq_sent`, `po_issued`, `sample_sent`,
  `sample_decided`, `artwork_approved` or `shipped` (`task_actions_list` names them). So do
  the action. Do not tick such a step by hand: the tick would say something happened that
  its record does not show.
- **Move**: `tasks_move_create` with `expected_revision` and either `list_id` (and `before_id`,
  the task it sits before; null: the end) or `status` (`open`, `doing`, `blocked` or `done`: the
  first list of that status). A list of status `blocked` needs `blocked_reason` and whom we wait
  on: `waiting_on_user_id` (a teammate) or `waiting_on_text` (anyone else, by name); leaving it
  clears them. `tasks_done_create` and `tasks_reopen_create` are the short forms. The owner and
  members are told when a task is blocked or done.
- **Archive**: `tasks_archive_create` (`expected_revision`) takes a task off the board and the
  open lists (it is kept, never deleted); `tasks_unarchive_create` puts it back at the end of
  its list. There is no cancel.
- **Lists** (`manage_tasks`): `task_lists_create` (`name`, and `status`, fixed for good),
  `task_lists_update` (rename), `task_lists_move_create` (`before_id`),
  `task_lists_archive_create` and `task_lists_unarchive_create` (its tasks leave and return with
  it), `task_lists_archive_cards_create` (archives every task of the list).
- **Edit**: `tasks_update` is a PUT: send `title`, `notes`, `owner_id`, `due_date` and `priority`
  (`low`, `normal`, `high`) again with `expected_revision`; `member_ids`, `label_ids`,
  `business_id` and `contact_id` left out stay as they are (`contact_id` null: nobody
  outside). Owner and members are active users who can read the
  linked record. Every task has a business (`task_businesses_list`; the first is the default):
  `tasks_create` takes `business_id` and `list_id` (never a Blocked list), both optional.
- **Checklists**: a task has several named checklists (`checklists` on the task, each with its
  `items`, `done` and `total`). `tasks_checklists_create` (`name`) adds one;
  `task_checklists_update` renames it and `task_checklists_destroy` removes it with its steps.
  `task_checklists_items_create` (path `checklist_id`; `text`, optional `owner_id`,
  `due_date`, `contact_id` and `completes_on`) adds a step; `tasks_checklist_create` adds one
  to the first checklist (made when there is none). `task_checklist_update` (path `item_id`)
  changes what it names and leaves the rest: `done`, `text`, `owner_id`, `due_date` and
  `contact_id` (null clears any of the three), `completes_on`, `before_id` (the step it sits
  before; null: the end). `task_checklist_destroy` removes a step. They take no revision
  and answer the whole task. A step's person is told when it is assigned, due and overdue; a
  task's `next_step` is its open step due soonest, and a task is `overdue` when it or an open
  step is. `person` on `tasks_list` also finds tasks someone has an open step on.
- **Comments**: `tasks_comments_list` (newest first); `tasks_comments_create` (`body`,
  `mention_ids` of active users who can see the task). Mentioned users, the owner, the members
  and the watchers are notified. A comment's author alone changes it with
  `task_comments_update` (path `comment_id`; `body`, `mention_ids`; it is then marked
  `edited_at`) or removes it with `task_comments_destroy`.
- **Watch**: `tasks_watch_update` (`watching` true or false) for the user themself: a watcher
  is told what the owner and members are told. A task's `watchers` are user ids.
- **Cover**: `tasks_cover_update` with `colour` (a label colour, or blank) and `attachment_id`
  (one of the task's PNG or JPEG files, or null): one or the other, both empty for none.
- **Links**: `tasks_links_create` (`url`, http or https, and an optional `title`) and
  `task_links_destroy` (path `link_id`); a task's `links` list them.
- **Templates and copies**: `tasks_template_update` (`is_template`) makes a task a pattern to
  copy: it stays on the board, is never due or overdue and is left off the calendar (a
  record's own card cannot be one); `tasks_list` takes `template` true or false.
  `tasks_copy_create` (optional `title` and `list_id`; `record_type` with `record_id` for
  the record the copy is about, as when a template card is used on a project) makes a new
  task owned by the user from any task: its notes, priority, business, record, members,
  labels, cover colour, links and checklists, every step unticked and undated with its
  outside person and its action kept; never its due date, comments or files.
- **Calendar**: `tasks_calendar_retrieve` (`month` as YYYY-MM, default the user's own month,
  with the filters of `tasks_list`): whole weeks, Monday first, each day with the tasks due and
  the open steps due.
- **Files**: `upload_file` with `record_type` `tasks` and `record_id` stores a file and puts
  it on the task in one call (`ask_for_file` when the user holds it). `tasks_files_create`
  (`attachment_id`) links an upload of doc_type `task` made without them. `tasks_files_list`,
  then `download_file`. A file belongs to one task: upload it again for another.
- **Labels**: `task_labels_list`, `task_labels_create` (`name`, `colour` `blue`, `green`,
  `amber`, `red`, `grey`, `purple`, `teal`, `pink`, `orange` or `lime`),
  `task_labels_archive_create`; a task takes them as `label_ids`. An archived label stays on the
  tasks that carry it.
- `task_record_types_list` names the record types a task may link to (`crm.deal`,
  `projects.project`, `projects.project_sku`, `crm.parcel`, `sourcing.purchase_order`,
  `manufacturing.work_order`, `compliance.item` and others).

## Notifications

Notifications are in-app only (never email) and each user's own. `my_work` already returns the
unread ones (the newest 30) with the open tasks the user owns; use the operations for the rest.
Besides the task and record events, an owner is told once when a task has been overdue for a
week and when nothing has moved their open project for 14 days.

- `notifications_list` (newest first; `unread=true` for unread only): each has a `title`,
  `event_type`, `document_number`, `read_at`, and the `entity_type` and `entity_id` of the record
  it is about.
- `notifications_read_create` (path `notification_id`) marks one read: only when the user asks.
- `notification_preferences_retrieve` lists every event type with `in_app` true or false.
  `notification_preferences_update` is a PUT that replaces the whole choice: the event types you
  list take the setting you give and every other one goes back on. To mute one more kind, send
  it together with the kinds already muted.

## Imports

The import tool turns a file into rows that are reviewed, then applied once. Each import type
needs its own area's permissions, and uploading needs `upload_attachments`.

1. `import_types_list`: the types this user may run, each with its `columns`, the `required`
   ones, `help` per column and `lookups` (columns whose cells name an existing code or name).
   The types are `tasks`, `parties`, `leads`, `deals`, `activities`, `materials`, `suppliers`,
   `supplier_prices`, `formulation_materials`, `material_compositions`,
   `allergen_declarations`, `regulatory_rules`, `accord_trials`, `opening_stock` (the stock
   skill walks through that one), `supplier_bill` (a supplier's invoice into a draft
   bill: the supplier-invoice-to-bill skill) and `historic_invoice`, `historic_bill` and
   `historic_contract` (past documents: applying one writes the final record, an issued
   invoice, a posted bill or a signed contract). The list this operation answers is the one to
   go by: it also names the type that turns a bank statement's CSV export into supplier
   payments, which the ERP reads itself.
2. `upload_file` with doc_type `import` (CSV, PDF, PNG or JPEG), then `imports_create` [key]
   (`attachment_id`, `import_type` or `""` to detect it, `filename`). One import per upload:
   upload the file again for another.
3. A CSV whose header row is the type's columns (a template) is parsed inside the ERP and is
   `ready` at once. **Any other document** (a PDF, a photo, a CSV with other headers) is
   `extracting` while an AI model outside the ERP reads it: the
   whole document goes there, with the type's columns and the codes and names its lookup
   columns may hold. A template CSV is never sent. Say so and get the user's go-ahead before
   starting such an import, then read `imports_retrieve` until it is `ready` or `failed`
   (`error_code`, e.g. `undetected`, `too_large`, `ai_disabled`). A Trello board's JSON (tasks)
   and a mailbox export (activities) are converted inside the ERP, not by the AI.
4. `imports_retrieve`: the `rows` (`{"values": {column: cell}, "uncertain": [columns]}`, every
   cell a JSON string), the AI's `note` and `duplicates` (earlier imports of the same file).
   `imports_extract_create` (`import_type`) reads a ready or failed import again as another
   type, by the AI unless it is a template.
5. `imports_check_create` (optional `rows`: the corrected rows; left out: the stored ones)
   writes nothing: `issues` block the apply, `warnings` do not, `matches` names the record each
   lookup cell found and `current` what the ERP holds now. `import_lookups_list` (path `kind`,
   `search`) suggests values for a lookup column.
6. `imports_apply_create` [key] (the same optional `rows`, at most 5,000) writes all the rows
   or none: 422 `import_invalid` while an issue remains, 409 `import_state` unless the import
   is `ready`; 200 instead of 201 means it was applied before and nothing was written.
   `created_refs` lists what it created; `imports_list` shows past imports of the types the
   user may run.

Show the user the rows, issues and warnings and get their go-ahead before applying: an applied
import is not undone as a whole.

## Uploads and doc types

A file belongs on its record. For a **project, task, bill, expense, invoice, contract or entry
of the files library** one call does it:


- `upload_file` with `record_type` (`projects`, `tasks`, `bills`, `expenses`, `invoices`,
  `contracts` or `files`) and `record_id` stores a file you hold and puts it on that record.
  The doc type is the record's own (`project`, `task`, `supplier_bill`, `expense_receipt`,
  `sales_invoice`, `contract_signed`, `library`), so leave `doc_type` out.
- `ask_for_file` (`record_type`, `record_id`, and `what`: the file wanted) is for a file the
  user holds: it shows an upload box in the conversation where the app has one and always
  answers `upload_page`, a link to the same upload in the ERP. Either way the file lands on
  the record: read the record to confirm, and ask for nothing to be pasted back.
- Never tell the user to go and find a record's Files section: attach the file, or ask for
  it with `ask_for_file`.

Any other record takes two steps: `upload_file` with the `doc_type` below, then the operation
that links it. Uploading needs `upload_attachments`. The `doc_type` decides what the file may
be, who may open it and which operation links it: an upload of the wrong doc type is refused
when linked, so upload it again with the right one. Each takes a PDF, PNG or JPEG of up to
20 MB unless noted; a refused upload answers 422 `upload_rejected` with `details.reason`
(`doc_type`, `content_type`, `size`...).

- `general`: a file with no record of its own, shared with every ERP user.
- `task` → `tasks_files_create`: readers of the record the task is linked to.
- `import` (also CSV; a CSV, or a document the AI reads, of at most 10 MB) →
  `imports_create` [key]: holders of the import type's permissions.
- `project` → `projects_documents_create`: `view_projects`. `artwork` (a SKU's box or label
  design) → `project_skus_artwork_create`: `view_projects`.
- `work_order` → `work_orders_documents_create`: `view_manufacturing`.
- `compliance_document`, or `compliance_formula_document` for a PIF, CPSR or allergen
  declaration → `compliance_items_attachments_create`: `view_compliance`, the second also
  `view_formula_pct`.
- `contract_signed` → `contracts_signed_copy_create` (it signs a sent contract) or
  `contracts_files_create`: `view_crm` and `view_sales_price`.
- Material documents `sds`, `coa`, `allergen_declaration`, `ifra_info`,
  `vegan_origin_declaration`, `tds`, `composition_declaration`, `regulatory_evidence` →
  `items_documents_create` or `supplier_items_documents_create` (which also takes
  `supplier_document`): `view_catalog`.
- `work_instruction` → a formula version's `instruction_attachments`; `bench_trial_photo` (PNG
  or JPEG) → `bench_trials_photos_create`: `view_recipes`.
- `supplier_quote` → a supplier quote's `attachment`: `view_sourcing` and
  `view_supplier_price`.
- `supplier_bill` → `bills_files_create`, `expense_receipt` → `expenses_files_create`:
  `view_money` and `view_supplier_price`. `sales_invoice` (an invoice's own copy) →
  `invoices_files_create`: `view_money` and `view_sales_price`.
- `regulatory_source` → a ruleset's `source_attachment`: `manage_regulatory_data`.
  `compliance_evidence` → a screening review's `evidence_attachment`: `view_recipes` and
  `view_formula_pct`.
- `assistant` (up to 5 MB): Alchemy assistant chat attachments, `use_assistant`.
- `library` (also a Word .docx or an Excel .xlsx) → `files_create` or `files_file_create`:
  `view_files` (the files library, below).

## Files library

The files library (Files in the menu) keeps the documents that belong to no one screen: a
client's files, founders' agreements, company documents, a supplier's files. Reading needs
`view_files`, and everyone who holds it may open every file there, whatever its kind; adding
and changing need `upload_attachments` too.

- **Find**: `files_list` (filters: `kind` `client`, `founders_agreement`, `company`,
  `supplier` or `other`; `record_type` with `record_id` for one record's files; `search` in
  the title; `archived` true for the archived files instead of the live ones) and
  `files_retrieve`. Look before adding, so a document is not filed twice.
- **Open**: `download_file` with the entry's `attachment` as `attachment_id`;
  `files_download_retrieve` answers a link the user can open, saved under the entry's title.
  A Word or Excel file is stored and handed back as it is: the ERP does not read it.
- **Add**: `files_create` (`title`, `kind`, an optional `note`, and `record_type` with
  `record_id` when it belongs to a client, a supplier or a project: `parties.party`,
  `projects.project` or another task record type). Then put the file on the entry:
  `upload_file` with `record_type` `files` and the entry's id, or `ask_for_file` when the
  user holds it (a PDF, PNG, JPEG, .docx or .xlsx of up to 20 MB).
- **Change**: `files_partial_update` (`expected_revision` and only the fields that change),
  `files_file_create` (`attachment_id`: a newer file in place of the last),
  `files_archive_create` (off the list, kept) and `files_unarchive_create`. Nothing is
  deleted.

Quote, invoice, payment-request, contract and purchase-order PDFs, a parcel's packing list, a
project's packaging and sourcing briefs, a brief for a person and report exports are made by
the ERP: fetch them (`download_file`; a brief for a person with `handovers_pdf_retrieve`),
never upload them.

## Settings and reference data

Settings are the work of administrators and of holders of `manage_settings`. Confirm every
change with the user first, and expect 403 `permission_denied` for a user who may not make it.
Call `describe_operation` for the bodies.

- **Company details**: `site_retrieve` (any user) and `site_update` (an administrator: the
  user's `is_admin` flag, which no role gives): the legal name, address, company and VAT
  numbers, bank details and registration line printed on documents, base currency, timezone,
  date format and fiscal-year start. A PUT: read it first and send `base_currency`, `timezone`
  and `fiscal_year_start_month` again. 409 `site_settings_locked`: the base currency is fixed
  once a money document or a stock move exists, the fiscal-year start once a document has a
  number.
- **Users and roles** (administrators only, reads included): `users_list`, `roles_list`,
  `users_roles_update` (`role_codes` replaces all of the user's roles and counts from their
  next request), `users_active_update` (`is_active` false signs the user out and keeps their
  records), `users_destroy` (only an invite never used; else 409 `user_in_use`: deactivate
  instead), `users_sessions_revoke_create` (signs them out everywhere) and
  `users_unlock_create` (clears a sign-in lockout). **Adding a user and resetting a password
  or second factor are not done through the connector**: both answer a one-time setup code,
  which is a credential, so only the web app does them and `find_operations` does not list
  them. Send the administrator to Settings → Users: Add a user, or Reset password (Resend
  setup email for someone awaiting setup) on the user's row. Nobody deactivates or deletes
  their own account (409 `user_self`). Anyone finds colleagues by name with
  `users_lookup_list`.
- **Numbering series** (`manage_settings`): `numbering_series_list`. A series is never edited:
  `numbering_series_archive_create` it, then `numbering_series_create` (`doc_type`, `prefix`,
  `pattern` with one `{seq}` such as `{prefix}{seq:05d}`, `reset_period` `none`, `fiscal_year`
  or `month`). The new series carries the same sequence on. Do both in one go: while a document
  type has no active series, its documents cannot be numbered (422 `numbering_series_missing`).
- **AI connections**: `connections_list` (the user's own; an administrator another user's
  with `user`) and `connections_revoke_create` (path `grant_id`), which ends one for good:
  ending the connection in use cuts this conversation off from the ERP. A new connection is
  approved only in the web app, like signing in and changing a password.
- **Area settings** are in their skills: money (currencies, exchange rates, tax rates, expense
  categories, money settings), stock (units, material types, product classes, inventory
  categories, locations), crm-and-quotes (contract templates, picklists, tracks and stages) and
  pl-projects (project settings, task templates). For any other reference list,
  `find_operations` with its name; most are written with `manage_settings`.

## Good practice

- Give the user the record's `web_url` (from `search` or `get_record`) when they may want to open
  it in the ERP.
- Keep answers short: summarise lists, show the few rows that matter, offer more.
- Costs, supplier prices and formula percentages are confidential company data: use them to
  answer the user, but don't put them into anything meant for outsiders unless the user asks.
- Use your own judgement on product wording, but use the ERP's labels for statuses and fields
  so the user can find them on screen.
