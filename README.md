# isolation-level-enum

People naming a transaction isolation level the database supports.

The level is read committed, repeatable read, or serializable.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/isolation-level-enum
```

Manual:

```bash
cp -r skills/isolation-level-enum ~/.claude/skills/isolation-level-enum
```

## Command

```bash
python skills/isolation-level-enum/scripts/check.py check skills/isolation-level-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
