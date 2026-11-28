---
name: inventory-replay-audit
description: Replay out-of-order warehouse inventory events against an opening stock snapshot and return a JSON reconciliation audit. Use for event logs with receipts, reservations, releases, shipments, or duplicate deliveries, especially when you need each row's decision and the closing stock per SKU.
---

# Inventory Replay Audit

Use the opening `on_hand` and `reserved` balances by SKU, the inclusive tick range, and the event table. The table columns are `row_id,tick,sku,event_id,action,qty`. The opening snapshot represents inventory immediately before the start tick. Treat SKU and event ID as case-sensitive strings.

## Replay the log

1. Confirm the window, opening snapshot, unique integer row IDs, and integer ticks. Opening balances must satisfy `0 <= reserved <= on_hand`. Ask for missing or invalid replay inputs. Report the affected row IDs when possible.
2. Move rows outside the window to `ignored`. Sort the remaining rows by numeric tick, then numeric row ID.
3. Start with an empty set of seen keys. For each row, check `(sku, event_id)` before inspecting its action or quantity. If the key is present, emit `duplicate` with that SKU's current balances and skip to the next row. Otherwise, add the key before validating the operation. A rejected operation still claims the key. A matching ID under a different SKU is a distinct key.
4. For a first occurrence, require an opening balance for the SKU, a nonempty event ID, one of the four actions below, and a positive integer quantity. Ask about malformed first occurrences. For a valid row, apply its action if the stock requirement holds and mark it `applied`. Mark it `rejected` if the requirement fails and carry both balances forward.

| Action | Stock requirement | Update |
| --- | --- | --- |
| RECEIVE | Always | Add quantity to on hand |
| RESERVE | On hand minus reserved is at least quantity | Add quantity to reserved |
| RELEASE | Reserved is at least quantity | Subtract quantity from reserved |
| SHIP | Reserved is at least quantity | Subtract quantity from on hand and reserved |

Use a deterministic replay when a local execution tool is available. Before returning the audit, independently scan the sorted keys and confirm that every repeated key is marked `duplicate`, including when the operation would otherwise be rejected. Confirm the closing balances against the last recorded state for each SKU.

## Return the audit

Return a single bare JSON object with exactly these keys:

- `audit` contains `[row_id, status, on_hand, reserved]` for every in-window row in replay order. Use the row's SKU balances immediately after handling the row. Status is `applied`, `rejected`, or `duplicate`.
- `ignored` contains the excluded row IDs as integers in ascending order.
- `final` contains each SKU from the opening snapshot with integer `on_hand`, `reserved`, and `available` fields. Calculate available as on hand minus reserved. Carry the opening balances forward for SKUs with zero replayed rows.
