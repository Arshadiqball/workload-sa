# workload-sa

People choosing the service account a pod runs as.

Every account is on the project list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/workload-sa
```

Manual:

```bash
cp -r skills/workload-sa ~/.claude/skills/workload-sa
```

## Command

```bash
python skills/workload-sa/scripts/check.py check skills/workload-sa/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
