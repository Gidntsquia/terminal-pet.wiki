# Code notes: `src/capybara/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `src/capybara/dumps.rs`

| Symbol | Note |
| --- | --- |
| `rig_sets` | Every rig pose: rest silhouettes, walk frames, transitions, the big poses; the three quarter steps: in-betweens 2, 4 and 6 of the 7 |
| `rig_body` | The body of one rig pose: a soak over the pool |
| `rig_canvas` | One rig pose drawn alone (the soak at the pool over drawn water) |
| `dump_rig` | Rig silhouettes, one per panel: `RIG=file.ans SIZE=96x22 cargo test --lib dump_rig` |
| `dump_panel` | wading in: the real soak idle, caught as it goes in, only the capybara kept; the capybara and the whole pool it walks into (the same water in every frame, so a piece of it never floats beside the animal) |
| `panel_rows` | ANSI rows of the cells `keep` picks (foreground and background colours) |
| `dump_frames` | Frames for the docs: `DUMP=dir cargo test --lib capybara::tests::dump_frames` writes `poses.ans` (seated, graze, soak, nap, bird, melon, p, roll, muddy side by side) and `capybara-<variant>.ans` for each variant |

## `src/capybara/pet.rs`

| Symbol | Note |
| --- | --- |
| `on_press` | a slice arcs in from the side the capybara faces |
| `on_mouse` | watches the toy mouse go by, ears twitching |
| `on_ink` | inked: wear the splat to the hot spring and soak it off |
| `on_bark` | one ear flick, nothing more |
| `offset` | shivering after a soak: a one-column jitter |
| `guest_fit` | guests stand on the bank beside the pool, a little smaller than the host |
| `stage` | the bank right of the hot spring |
| `guest_body` | a passing toy mouse: the head turns to watch it |

## `src/capybara/pose.rs`

| Symbol | Note |
| --- | --- |
| `capy_sil` | The silhouette as drawn: wading is the standing body going down into the water |
| `capy_melons` | Melon slices: (x, y, age) while flying in and being chewed |
| `capy_body_raw` | The host body without the melon (so the melon can be aimed at its mouth) |

## `src/capybara/variants.rs`

| Symbol | Note |
| --- | --- |
| `Extra` | Something worn or carried that sets a variant apart (all drawn in their own glyphs, so variants stay distinct under `--ascii` and `NO_COLOR=1`) |
| `VARIANTS` | Cycle order for `c`; the index is the wire value in `Msg::ArriveCapybara` |
