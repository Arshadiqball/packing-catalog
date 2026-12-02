---
name: packing-catalog
description: "Every packed item is on the catalog, and the trip is 1 to 21 days. Use when building a packing list for a trip."
license: MIT
---

# Packing catalog

Items come from the catalog. Days are 1 to 21. At least five items.

This is for People packing from a list they already trust. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Start from the catalog. Add only items that are on it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "days": 4,
  "catalog": [
    "passport",
    "charger",
    "medicine",
    "jacket",
    "socks",
    "shirt"
  ],
  "items": [
    "passport",
    "charger",
    "medicine",
    "jacket",
    "socks"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the list and the number of days.

Ask: Ship it, or change it?
