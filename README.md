# branch-name-shape

People naming a git branch.

The name is lowercase words separated by hyphens.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/branch-name-shape
```

Manual:

```bash
cp -r skills/branch-name-shape ~/.claude/skills/branch-name-shape
```

## Command

```bash
python skills/branch-name-shape/scripts/check.py check skills/branch-name-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
