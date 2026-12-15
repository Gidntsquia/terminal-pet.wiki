# Code notes: `src/app/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `src/app/squid.rs`

| Symbol | Note |
| --- | --- |
| `squid_press` | The squid's own key reactions (not routed through the `Pet` trait) |
| `spawn_ink_v` | Ink puff for effects that are not tied to the main rng stream |
| `dart_offset` | Dart offset in cells from the play reaction |

## `src/app/touch.rs`

| Symbol | Note |
| --- | --- |
| `Touch` | Mouse reaction state for one squid (the host's or a guest's) |
| `STARTLE_T` | Seconds a squid stays puffed after a toy mouse startles it |
| `TAIL_SWING` | Seconds for the cat tail to swing fully from one side to the other |
| `update` | The tail follows the pointer side while held and stays put on release; Keep swinging after release so the tail always finishes on one side |
| `tail_side` | Cat tail side in -1..1 (1 = rest side) |
| `dy` | Downward dip (cells) of the boop bounce; stroke: quick purr wobble while held; boop: big dip that springs back with a small rebound |
