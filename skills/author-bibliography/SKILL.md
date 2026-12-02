---
name: author-bibliography
description: "Every author you say you used is in the bibliography and in the essay. The bibliography has at least three names. Use when checking citations or a bibliography."
license: MIT
---

# Author bibliography

Three or more bibliography names. Every mentioned author is in the bibliography and appears in the essay.

This is for Students whose essay names people who are not in the bibliography. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the bibliography and the authors the essay actually names.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "essay": "Ada, Lin, and Chen all compute the total from the lines.",
  "bibliography": [
    "Ada",
    "Lin",
    "Chen"
  ],
  "mentioned": [
    "Ada",
    "Lin",
    "Chen"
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

Show the gaps. Do not add a source you did not read.

Ask: Ship it, or change it?
