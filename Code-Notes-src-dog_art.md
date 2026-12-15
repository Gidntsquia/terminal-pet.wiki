# Code notes: `src/dog_art/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `src/dog_art/layout.rs`

| Symbol | Note |
| --- | --- |
| `ground` | (feet row, top row of the fence) |
| `horizon` | Row of the back horizon (grass line, fence bottom, house/tree/bush feet): about 55% of the pane, at least 3 rows above the dog's feet row |
| `seat_dims` | Seated dog: (width in columns, height in rows); Height follows the pane rows like the cat's `geo_cat`; width follows the height but never more than a third of the pane |
| `geo_dog` | the standing side view is scaled so it is roughly as tall as the seated dog |
| `NAP_SCALE` | Scale the napping dog shrinks to while it walks into the doghouse (its head then fits the small door) |
| `house` | Doghouse: (left column, width, wall height, roof height); A small prop at the far left, about two thirds of the seated dog's height; its door is only as big as the shrunken napping head needs |
| `door` | Doghouse door: (left column, width, height); Its bottom row is the dog's feet row `ground().0 - 1`; the top two rows are rounded |
| `in_door` | Is cell (x, y) inside the door opening? |
| `house_right` | Rightmost column of the doghouse (roof overhang included) |
| `roof_row` | Roof row `r` (0 = eave): (left column, width) |
| `door_x` | Column of the doghouse door |
| `seat_half` | Half the width of the seated dog as drawn (paws and haunches, without the tail) |
| `tree` | Tree: (trunk centre column, trunk width, crown centre row, crown radii in rows / cols); The crown is about 0.8x the seated dog's height and tops the dog's head |
| `tree_left` | Leftmost column of the tree's crown |
| `idle_room` | How far (columns) the idle drift may take the seated dog from the centre with no guest (as `App::wander` with no guests) |
| `fence` | Back fence: (top row, bottom row); Pickets are about 0.3 of the seated dog's height and stand on the horizon line behind the dog |

## `src/dog_art/rig.rs`

| Symbol | Note |
| --- | --- |
| `new` | mid-roll the dog is on its side: body flattened, legs foreshortened |
| `xy` | Local to screen |
| `fv` | Mirror v when rolled over so the legs point up |
| `coat` | Fur at a body point: glyph and color for this breed's markings; same fur speckle as the cat: every seventh cell a darker, lighter-weight glyph |
| `draw_tail` | tail lengths scaled to the body; the root sits just inside the rump; happy on the move: the tail rides high; an arc curling forward over the back; seated, facing the viewer |

## `src/dog_art/roll.rs`

| Symbol | Note |
| --- | --- |
| `LieDims` | The seated dog's sizes, shared by every roll pose so nothing shrinks: the seated head, the seated leg thickness, and a lying body about as long, nose to rump, as the seated dog is tall (in looks: a row is … |
| `lie_rig` | A rig for one roll pose: local `u` columns toward the head, `v` rows up from the grass; `coat()` reads the body centre from `vb`/`rv` and the pattern scale from `m` |
| `lie_head_v` | Height of the head's centre (local v) in each lying pose; upside down, pointed ears prop the head up off the grass |
| `lie_head` | The seated dog's face at the seated size, centred at local (`hc`, `v`); `flip` draws it upside down (on its back) with the tongue flopping out of the side of the mouth |
| `lie_tail` | The tail lying on the grass behind, wagging |
| `lie_torso` | Body lying on its side or back: a level ellipse (the spine stays horizontal) |
| `draw_roll` | Roll-over for `p`, as a real dog does it: down on its belly (sphinx), flat on one side with the legs out, half over, on its back with the legs bent and tucked, half over, flat on the other side, … |
| `roll_body` | The body moved sideways, if needed, so the lying dog stays clear of the doghouse and inside the pane; shuffle over while lying down, and back while sitting up, so nothing jumps |
| `roll_extent` | Screen columns the roll pose covers (left, right) relative to the dog's centre column, so the lying dog can be kept clear of the doghouse; standing, side view |

## `src/dog_art/sit.rs`

| Symbol | Note |
| --- | --- |
| `sit_rig` | A rig for the seated front view: `u` is columns from the centre, `v` rows up from the feet; everything is sized from the seated width and height; the head turns toward a scritching hand |
| `draw_sit_tail` | out along the grass, then curling up |
| `draw_sit` | haunches (the hind thighs), then the body, chest bib and front legs; hind paws poke out to the sides; front legs and paws; scratching: a hind foot lifted to the ear; ink on the coat |
| `draw_sit_head` | turning from the side view: the face slides toward `face` (three-quarter view) and the eyes close up, easing back to the front face as `turn` reaches 1; ears behind the head: pointed and up, or floppy at the sides |
| `Sprite` | One head, drawn alone: cells relative to the head's centre cell |
| `head_sprite` | The seated dog's head drawn on its own at the seated size, as cells relative to its centre, so every pose pastes exactly the seated head: the same rows and columns, eyes, blush, nose, ears and markings |
| `paste` | Paste a head sprite with its centre at local (`u`, `v`) of `r`; `flip` turns it upside down (on its back); cells that would land below `floor` (local v) fold up onto it |
| `seat_lw` | The seated front leg's half-width (columns): every leg in every pose is this thick |
| `fat_seg` | A straight piece of leg from `a` to `b` (local), as thick as the seated front leg: a cell is in when it is within `lw` columns or 0.8 rows of the line |
| `seat_paw` | The seated dog's rounded paw (5 columns by 2 rows at the seated size), centred at local (`u`, `v`); `v` should sit half way between two rows |
| `chunky_leg` | A chunky leg through `pts` (local) with the seated paw at the end, toes `toe` columns forward of the last point |
| `seat_haunch` | The seated haunch (hind thigh), the same size and shade as on the seated dog |

## `src/dog_art/stand.rs`

| Symbol | Note |
| --- | --- |
| `leg_frac` | Leg length as a share of the withers height (the top of the back): short for the dachshund and corgi, long for the shepherd, dalmatian and poodle |
| `stand_rig` | The standing dog is the seated dog on its feet: the same head at the same size and height, a body as long as the seated dog is wide (haunch to haunch) and legs as thick as the seated front … |
| `profile` | Facing the way it goes (profile) while moving or spinning; facing the viewer otherwise |
| `snout` | The profile snout, relative to the head centre: (centre u, centre v, half-width, half-height) |
| `socks` | Socks: breeds with white feet get light lower legs |
| `far_leg` | Colour of the far legs in profile (darker, behind the body) |
| `far_paw` | Colour of the far paws in profile |
| `stand_leg` | One leg in profile, jointed: the front leg runs from the shoulder past the elbow, nearly straight down with a slight bend at the wrist |
| the file | the seated width and height, from the seated head this rig carries; joints: anchor, upper joint, lower joint, paw (u columns, v rows); swing about the anchor in visual space (a row is two columns tall) |
| `stand_body` | the seated dog's light chest bib, seen from the side |
| `draw_stand_head` | The standing head: the seated head pasted at its seated size, facing the viewer, or the chibi profile on a short neck; neck: from the withers up into the back of the head |
| `draw_profile_head` | the seated pointed ear, leaning back a little; the far ear peeks up behind; the seated muzzle, seen from the side; mouth: a short line under the snout; open, a dark grin with the tongue out |
| `stand_mouth` | Where the standing dog's mouth is (local coordinates) |

## `src/dog_art/yard.rs`

| Symbol | Note |
| --- | --- |
| `draw_yard` | sun: a disc with rays, in the sky between the dog and the tree, about 0.2 of the seated height (5 rows at 120x40); eight rays, each two cells long; back fence on the horizon, behind everything in the yard |
