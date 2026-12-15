# Code notes: `scripts/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `scripts/ansi2png.py`

| Symbol | Note |
| --- | --- |
| the file | Render `tmux capture-pane -e -p` output (truecolor SGR) to a PNG; 10x20 px cells, so 120x40 -> 1200x800 |

## `scripts/capy_calibration_frames.py`

| Symbol | Note |
| --- | --- |
| `PICKS` | animation: (gif, [frame numbers]); picked from the GIFs' runs of identical poses |
| `animal_box` | Box of the largest brown patch (the animal) in a recorded frame |

## `scripts/capy_frames.py`

| Symbol | Note |
| --- | --- |
| the file | one sextant pixel, in picture pixels (a terminal cell is 1:2, 12 x 24) |
| `strip` | pictures are already cropped: centre each on one canvas of the largest size |
| `cells` | Rows of (char, fg, bg) parsed from SGR text |
| `render` | The whole capture as a picture, sextant pixels PX x PY |
| `bbox` | Box of everything that is not terminal background (None if empty) |
| `code_mark` | CODE in the top-left corner, white on black, big enough to read after scaling |
| `load` | A frame as a picture: a terminal dump is drawn, a picture file is read |

## `scripts/capy_refsheet.py`

| Symbol | Note |
| --- | --- |
| the file | Muybridge Plate 746, frames 1-9 3; the pet's walk, frames 1-8 4; the lying photos (sleeping, resting, kilby) \| lying frames (lie-down end, roll 1, nap) |
| `crop` | The part of a photo the animal fills (fractions of width and height) |
| `row` | [(label, image)] side by side at height H, labels under them |
