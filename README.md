# folio-charge-facts

Guests questioning one line on a hotel bill.

The line amount is printed on the folio.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/folio-charge-facts
```

Manual:

```bash
cp -r skills/folio-charge-facts ~/.claude/skills/folio-charge-facts
```

## Command

```bash
python skills/folio-charge-facts/scripts/check.py check skills/folio-charge-facts/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
