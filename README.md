# social-proof-line

People placing a customer sentence on a page.

The quote is copied from the testimonial.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/social-proof-line
```

Manual:

```bash
cp -r skills/social-proof-line ~/.claude/skills/social-proof-line
```

## Command

```bash
python skills/social-proof-line/scripts/check.py check skills/social-proof-line/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
