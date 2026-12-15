# Code notes: `src/capybara_art/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `src/capybara_art/body.rs`

| Symbol | Note |
| --- | --- |
| `draw_sprite` | Paint the sprite for `body` on scratch canvas `sc`; no speck lands on the eye's cells or the ones around them |
| `draw_sprite_extra` | Hats, bows, glasses and the rest on the head |
| `mud_flecks` | Brown mud flecks over a body painted on scratch canvas `sc`; `k` (0..1) is how many; splashes on the lower body only (legs, belly, haunch), sparse and soft |

## `src/capybara_art/coat.rs`

| Symbol | Note |
| --- | --- |
| `EYE_GLINT` | Sextant pixel (px, py) (two per cell across, three down) is fur; The light glint beside a dark coat's eye |
| `fur_bits` | The sextant pixels a fur cell's glyph fills: a glyph that is no sextant or block (a look's shaded fill, a speck) counts as a full cell, so the eye, the nostril and the mouth are cut into any coat |
| `cut_px` | Sextant pixel (px, py) left out of its fur cell (the last pixel of a cell stays: a blank cell inside the fur reads as a hole) |
| `put_feature` | Recolour body cell (x, y), keeping its glyph so the outline stays as traced; a cell outside the body gets `full` |
| `muzzle_grey` | the sprite mixes it in by how much of a cell is muzzle |
| `lying` | How much of the pose is lying down (on its belly or its back): 0..1 |
| `sandy` | Fur colour `c` as the sleeping photos' sun-dried coat: a duller sandy grey-tan of about its own lightness, a little paler |
| `ramp` | The colour of a cell whose fur averages band `m` (0..9): the legs' near-black at 0, then the five tones at bands 1, 3, 5, 7 and 9, graded in between, so the coat shades smoothly from the dark back … |

## `src/capybara_art/layout.rs`

| Symbol | Note |
| --- | --- |
| `feet_row` | Row the capybara's feet touch: the cat's paw row, the dog's feet row |
| `capy_h` | Seated height in rows (head top to feet) at a size factor: the seated dog's height grown by `GROW`, up to every row above the feet but the top one (17 at 96x22, the ear on row 1), which the … |
| `reach` | Columns the seated capybara reaches (behind, in front) of its centre at height `hh` |
| `Pool` | The hot spring on the left of the bank: an ellipse lying on the grass |
| `vx0` | Leftmost column of water on screen: a big pool runs on past the pane's left edge |
| `vcx` | Middle of the water on screen |
| `d` | 0 at the centre, 1 on the edge |
| `pool` | at least 45% of the pane is water on screen, and the pool carries on past the left edge (a quarter wider than what shows), so it reads as a big pool |
| `mud_x` | Column the capybara rolls at: the mud patch just right of the pool |
| `home_x` | Column the capybara sits at alone in its scene: on the bank right of the pool; and room to stand up where it sits without its snout over the water |
| `soak_x` | Column the capybara's centre soaks at: its soaking body over the middle of the pool |
| `walk_range` | Columns the standing capybara's centre walks between: its snout one column clear of the pool's edge, its rump two clear of the right margin (one spot if there is no room) |
| `walk_overhang` | Columns the walking snout may reach out over the pool's rim (see `walk_range`): on a pane whose bank is shorter than the standing body plus 8 columns it wades in that far with its forefeet, up to half its body |
| `sil_half` | Half the width (columns) of silhouette `s` at seated height `hh`; the widest walk frame |
| `stride_cols` | Columns the body moves over one stride (`WALK_N` walk frames) on a `w` x `h` pane at size `scale` |

## `src/capybara_art/props.rs`

| Symbol | Note |
| --- | --- |
| `draw_bird` | The little bird: flies in, sits on the head, hops once and flies off |
| `mouth_pos` | Where the capybara's mouth is (cell coordinates), for the melon: just in front of the jaw, so the slice sits at the snout |
| `head_top` | The top of the head (cell coordinates), where hearts rise from |
| `draw_props` | Watermelon slices in flight and being chewed, crumbs, grass bits while grazing, and grass tufts over the feet; grass bits flicked up while grazing; always in front of the snout, never in the notch under the lowered chin |

## `src/capybara_art/scene.rs`

| Symbol | Note |
| --- | --- |
| `draw_bank` | sun and two slow clouds; the far bank: a line of grass tufts along the horizon; the grassy bank down to the message rows; mud patch beside the pool |
| `yuzu_spots` | Where the three yuzu float: (column, row); The first one sits by the soaking capybara's nose |
| `WADE_NECK` | Head pixels behind the skull over which the settling neck stretches down after the body |
| `WADE_IN` | The share of the wade spent walking from the pool's edge into its shallows; the rest settles down into the water where it stands (or, wading out, rises out of it) |
| `wet` | A glyph floating on the pool has the water behind it, not the night |
| `soak_line` | The row the soaking capybara's water line sits on (the eyes and nose just above it) |
| `draw_rim` | A ring of rounded grey stones around the pool: `(__)` along the near and far rims, `(` and `)` up the ends, and one flat rock on the bank side |

## `src/capybara_art/sprite.rs`

| Symbol | Note |
| --- | --- |
| `Sprite` | The sprite placed on screen for one body: where its snout and ground row are, its scale, and the pose's edits (head shift, stepping legs, open mouth), or the rig's frame for any silhouette but the plain seated one |
| `head_weight` | How much of a seated head shift template pixel (u, v) takes: all of it on the head (in front of the ear, down to just below the jaw), fading to none over a dozen pixels of neck behind it … |
| `new` | the body's middle on its column: each silhouette's own middle, moving between two of them in a change (the seated one is the template's) |
| `drop_at` | Rows the column under screen x (continuous) is taken down by |
| `rpp` | Rows per template pixel |
| `cell` | The template pixel at (u, v) after the pose edits; breathing in: the top of the back rises behind the head (the swimming body's from further forward: only its front is out of the water) |
| `uv` | Template pixel (u, v) under screen point (x, y) (continuous, cells) |
| `xy` | Screen cell of template pixel (u, v) |
| `head_xy` | Screen cell of head pixel (u, v), following the head wherever it went |
| `head_xyf` | Screen point (continuous, cells) of the middle of head pixel (u, v) |
| `flipped` | The head is upside down (on its back) |
| `ears_show` | The ears show (not while the head lies on its side, ears turned away) |
| `rump_u` | Template column of the top of the rump, where the bird lands |
| `bounds` | Columns and rows the sprite can cover (inclusive); the soaking body goes on down under the water |
| `tone_k` | Cells (across and down) of the patch a cell's tone is averaged over: 1 up to a `TONE_ROWS`-tall capybara, growing with it beyond that |
| `sample` | Filled pixels of cell (x, y) as sextant bits, the mean tone band (0..9) of the fur around it (see `tone_k`), and how much of that fur is the grey muzzle (0..1) |
| `lit` | The sextant block centred on screen point (x, y) is fur |
| `spike` | The lit sextant block at (x, y) is a lone block sticking up out of the outline, with nothing beside it or on the row above (where a rotated or settling outline's stepped edge just reaches a block's middle): left … |
| `ear_flick` | The ear flicks one column for a moment every 10-20 s; The gaps come from a hash of the flick count, so neither rng stream is drawn from |
| `breath` | The back is raised (inhaling) for 0.8 s of every 3.2 s: 1; Half a cycle later the breath shows once more, shallower, over the hindquarters only: 2 (so no resting pose is one unchanged drawing for over 1.5 s) |
| `top_in` | The topmost painted cell in column `x` between rows `from` and `to` |

## `src/capybara_art/template.rs`

| Symbol | Note |
| --- | --- |
| `nostril_at` | Where the nostril cell is sampled: the one head every frame shares |
| `eye_at` | Where the eye cell is sampled: the one head every frame shares |
| `TONE_ROWS` | Rows tall (about the 96x22 capybara) above which the tones stop gaining detail |
| `TW` | Template width and height (pixels) |
| `tmpl` | Template pixel at column `u`, row `v`: `b'.'` or a tone band `b'0'..=b'9'` |
| `sil_q` | Where a pose sits between two silhouettes, and the template step that shows it: (from, to, how far for placing it, the key's step, kick) |
| `step_k` | The silhouette k at which in-between `q` of a change shows (0: the start, 8: the end) |
| `sil` | Where a pose sits between two silhouettes: (from, to, how far) |
| `wade_tween` | Which of the two wading in-betweens (1, 2) a pose shows, 0 for none: the last of the settle, keyed on its eased depth, between the lowered standing body and the swimming one |
| `variant` | the frames Every pose but the plain seated one is a drawn template from `capybara_frames.rs`, in the seated photo's pixel grid with the ground on row `TH - 1` |
| `RU0` | The frame window (pixels): columns `RU0..RU0 + RW`, rows `RV0..RV0 + RH` |
| `RH` | Room under the ground row for the soaking body under the water |
| `HeadP` | Where the head sits in a template: rolled `roll` radians about its long axis with the body, then turned `a` radians nose down after squashing it across by `sx` and flipping it by `sy`, with its pivot at `at` |
| `rolled` | Head pixel (u, v) on the head's surface after the roll: the face is on the side that turns toward the viewer (the near cheek, or the far one once it is over on its back) |
| `ears_show` | The ear's shadow shows only on an upright head: rolled with the body in the flop the ear lies along the crown, and a dark cell there reads as a second eye |
| `map` | Frame point of head pixel (u, v) |
| `Frame` | One drawn frame, unpacked: tone bands (`b'.'` for none) over the window, where the head is, and the columns and rows it covers |
| `UNPACKED` | The templates unpacked so far, by index |
| `key` | The key of the template a pose shows; wading in or out is the standing body going down under the water line (the sprite lowers it) |
| `sil_span` | Template columns (first, last) silhouette `s` covers at rest; the seated one is the template's |
