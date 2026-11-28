# Inventory Replay Audit

Replay an out-of-order warehouse inventory log when you need to reconcile stock and distinguish applied transactions, stock rejections, and duplicate deliveries.

## Example input

This fixture uses public retail invoice lines. It models sales as shipments and cancellations as receipts. It adds opening balances and two simulated retry deliveries to exercise the duplicate decision. The opening balances are test inputs.

```text
Opening snapshot (on_hand, reserved)
85123A = (16, 12)
71053 = (10, 6)
22633 = (8, 0)
Replay ticks 201012010826 through 201012071245 inclusive.

row_id,tick,sku,event_id,action,qty
8,201012071245,85123A,C537602,RECEIVE,1
11,201012071245,85123A,536365,SHIP,6
4,201012010902,71053,536373,SHIP,6
7,201012011019,85123A,536390,SHIP,64
2,201012010826,71053,536365,SHIP,6
1,201012010826,85123A,536365,SHIP,6
9,201012141111,71053,C538720,RECEIVE,4
3,201012010902,85123A,536373,SHIP,6
12,201012071245,71053,536373,SHIP,6
```

Data adapted from Daqing Chen, *Online Retail* (2015), UCI Machine Learning Repository. The fixture retains product codes, invoice IDs, quantities, and timestamps. [Dataset](https://doi.org/10.24432/C5BW33) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Output from Codex

```json
{
  "audit": [
    [1, "applied", 10, 6],
    [2, "applied", 4, 0],
    [3, "applied", 4, 0],
    [4, "rejected", 4, 0],
    [7, "rejected", 4, 0],
    [8, "applied", 5, 0],
    [11, "duplicate", 5, 0],
    [12, "duplicate", 4, 0]
  ],
  "ignored": [9],
  "final": {
    "85123A": {"on_hand": 5, "reserved": 0, "available": 5},
    "71053": {"on_hand": 4, "reserved": 0, "available": 4},
    "22633": {"on_hand": 8, "reserved": 0, "available": 8}
  }
}
```

Rows 1 and 2 share an invoice ID and apply independently because they have different SKUs. Row 4 fails its stock check and still claims its key. A later delivery of that key is therefore a duplicate at row 12.

## Install in Codex

From the repository root, copy the skill into this project's discovery directory.

```sh
mkdir -p .agents/skills
cp -R inventory-replay-audit .agents/skills/
```

Open a new Codex chat for the project and invoke `$inventory-replay-audit` with the opening snapshot, replay window, and event rows. To try the example in a chat without installing, paste [SKILL.md](inventory-replay-audit/SKILL.md) and the input above, then ask Codex to follow the skill on that input. [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
