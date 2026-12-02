# packing-catalog

People packing from a list they already trust.

Items come from the catalog. Days are 1 to 21. At least five items.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/packing-catalog
```

Manual:

```bash
cp -r skills/packing-catalog ~/.claude/skills/packing-catalog
```

## Command

```bash
python skills/packing-catalog/scripts/check.py check skills/packing-catalog/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
