---
name: social-proof-line
description: "Copies the quote from the testimonial they sent. Use when writing social proof, a quote, or a logo line."
license: MIT
---

# Social proof line

The quote is copied from the testimonial.

This is for People placing a customer sentence on a page. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the testimonial. Copy the sentence.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "letter": "The Monday report now matches the lines.",
  "lines": [
    "The Monday report now matches the lines"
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

Show the quote.

Ask: Ship it, or change it?
