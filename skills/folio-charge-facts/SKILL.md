---
name: folio-charge-facts
description: "Checks a folio dispute against the bill. Use when emailing a hotel about a charge."
license: MIT
---

# Hotel folio

The line amount is printed on the folio.

This is for Guests questioning one line on a hotel bill. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Room 512. Folio charge 45 for parking on 2026-03-08.",
  "anchor": "folio charge",
  "fact": "room 512",
  "draft": "Room 512 shows a folio charge of 45 for parking on 2026-03-08. I did not park."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
