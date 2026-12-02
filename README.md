# receipt-warranty-claim

People using a receipt they still have.

The model and the price are on the receipt. No extra promise.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/receipt-warranty-claim
```

Manual:

```bash
cp -r skills/receipt-warranty-claim ~/.claude/skills/receipt-warranty-claim
```

## Command

```bash
python skills/receipt-warranty-claim/scripts/check.py check skills/receipt-warranty-claim/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
