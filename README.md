# author-bibliography

Students whose essay names people who are not in the bibliography.

Three or more bibliography names. Every mentioned author is in the bibliography and appears in the essay.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/author-bibliography
```

Manual:

```bash
cp -r skills/author-bibliography ~/.claude/skills/author-bibliography
```

## Command

```bash
python skills/author-bibliography/scripts/check.py check skills/author-bibliography/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
