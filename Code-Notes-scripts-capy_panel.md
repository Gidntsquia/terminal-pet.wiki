# Code notes: `scripts/capy_panel/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `scripts/capy_panel/common.py`

| Symbol | Note |
| --- | --- |
| `AT_ONCE` | the usage guard allows two headless runs at once |
| `PARAM_FILES` | what a candidate may change; the files whose constants are the table's parameters |
| `sections` | A prompt file's `=== NAME` sections |

## `scripts/capy_panel/frames.py`

| Symbol | Note |
| --- | --- |
| `frames_in` | frames and pictures; {animation: [frame files in order]} for the animations found in folder d |
| `photo_sheets` | lying: kilby (cropped to the animal) over sleeping; both already face left; swimming: photo 055 cropped to the head and back above the water, mirrored |

## `scripts/capy_panel/loop.py`

| Symbol | Note |
| --- | --- |
| `rejudge` | results.tsv, JUDGE_LOG.md, faults.tsv and state.json are not touched, so a draw here keeps or discards nothing |

## `scripts/capy_panel/params.py`

| Symbol | Note |
| --- | --- |
| `consts_of` | {NAME: value} for a source file's upper-case constants (python by ast, Rust by regex) |
| `consts_at` | Every parameter at a git ref, or in the working tree for ref None |

## `scripts/capy_panel/replies.py`

| Symbol | Note |
| --- | --- |
| `launch` | A conversation launched at most twice: {launches, cost, turns, error} |
| `second_pass` | sets `confirmed` on each major fault; Returns its record |
| `fields` | {KEY: [values]} for the CODES, ANIMAL, OVERALL, FAULT, RANK and CLAIM n lines |
| `parse_rank` | codes: {code: animation}; The reply ranks every animation once, worst first |
| `converse` | One launch, one conversation: each turn (tag, text, pictures, check) is sent after the last is answered, and a reply that cannot be read is asked for once more; Returns (records, cost) |

## `scripts/capy_panel/scoring.py`

| Symbol | Note |
| --- | --- |
| `target_of` | ties go to the higher score, then to the worse mean rank |
| `judge_sets` | Returns one result dict per set and writes each result.json |
