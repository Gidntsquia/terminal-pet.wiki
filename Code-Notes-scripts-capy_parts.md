# Code notes: `scripts/capy_parts/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `scripts/capy_parts/barrel.py`

| Symbol | Note |
| --- | --- |
| `SPINE_V` | the barrel Its side outline standing (template pixels, facing left), front of the chest to the rump; the axis the barrel bends and rolls about, standing |
| `BARREL_U0` | the neck's front, hidden under the back of the head |
| `BARREL_TOP` | a thick neck as deep as the head, its top level from the crown to the shoulders |
| `BARREL_BOT` | the belly a little higher, sagging lowest between the legs, so the legs show from the elbow and the knee down; the belly sagging lowest mid-body |
| `WIDE` | half-width over half-depth of a cross-section |
| `profile` | The barrel's top and bottom (rows, standing) at each spine station (0.1 px apart) |

## `scripts/capy_parts/base.py`

| Symbol | Note |
| --- | --- |
| `SEAT_TOP` | the pet scales the seated grid to the seated dog's height, so every frame is TH / TH_OUT bigger on screen |
| `GROUND` | the ground surface (continuous rows); row TH - 1 is the feet row |
| `SS` | subpixels per template pixel, each way |
| `LIGHT_UP` | sun from above: a surface facing straight up this many bands lighter |
| `SHADE` | the underside's shadow (bands) where the tube faces straight down: a hint |
| `light_of` | Bands added by the light on a surface whose normal points `up` (-1..1) upward |
| `catmull` | Points on a Catmull-Rom curve through `pts` |

## `scripts/capy_parts/colours.py`

| Symbol | Note |
| --- | --- |
| `dull` | `c` moved `k` of the way to a warm grey of its own lightness (as the pet draws it) |
| `sandy` | Fur colour `c` as the sleeping photos' sun-dried coat: a duller sandy grey-tan of about its own lightness, a little paler (as the pet draws it) |
| `lying_of` | How much of pose `name` is lying down, on its belly or its back, as the pet's `sil` quantizes it |
| `rshade` | The pet's `shade`: toward white by k * 0.18, or toward black by -k * 0.25 |
| `grey_of` | The muzzle's pink-grey of the same lightness as fur colour `c` (as the pet draws it) |
| `ramp` | The colour of a cell whose fur averages band `m`: the legs' near-black at 0, then the five tones at bands 1, 3, 5, 7 and 9, graded in between (as the pet draws it) |

## `scripts/capy_parts/drawing.py`

| Symbol | Note |
| --- | --- |
| `__init__` | lying or rolled: the near leg's band up to the paw (the paw dark); the first bone's edge darkened this much (the seated thigh); each bone's bands given outright (a lying leg) |
| `greys` | Template pixels on the grey muzzle: its mean weight over the filled subpixels, dithered as the bands are (the pet averages a cell's pixels, so the grey fades) |
| `pixels` | white noise fixed to the template pixel (a 4 x 4 ordered pattern beat against the cells' 2.9 x 5.8 pixels into stripes) |
| `RUMP_RIM` | bands darker where the rump's surface faces straight back |
| `RUMP_DARK` | from station, full by station (of 99.65), bands |
| `barrel_points` | centre above the axis; sitting: the belly between the elbows and the haunch drawn up, so the forelegs stand clear of it as pillars under the chest |
| `render` | a joint pressed into the ground stays on it; feet stand flat on the ground row (TH - 1) unless the body is in the pool |
| `POCKET_MAX` | a pocket up to this many pixels takes the mean band of the fur around it (the gaps between the legs are hundreds of pixels and stay open) |
| `tuck_of` | The belly's lift per profile station (a fraction of the lower half-depth) |
| `head_map` | The 2D placement of head pixel (u, v) (any roll already applied) |
| `head_points` | The head's points placed by `hp` (turn, squash, flip, pivot u, v, roll about its long axis): (u, v, band, depth) |
| `head_slices` | Per head-local column from the snout: the head's top and bottom rows and its widest half-width across, so the pet can find where a face feature went on a rolled head |
| `roll_feature` | Where head pixel (u, v) on the head's surface went (the pet's own rule): rolled, the face is on the side that turns toward the viewer, the near cheek or, once over, the far one |
| `resolve` | Settle the pose on the ground and place its head: (pose, head placement) |
| `throat_points` | Mid-change the chest is not yet under the jaw, so the full-depth fill hung in front of it as a flat-bottomed block; without it the head sits on the barrel's own neck sloping into the chest |
| `muzzle_grey` | Each head point's (as `head_points` lists them) weight of muzzle grey (0..1) |
| `fill_pockets` | Fill each empty region that does not reach the grid's edge and holds at most `most` pixels with the mean band of the fur bordering it |
| `capsule` | A tapered capsule from a to b ((u, v, depth) each); `band` is one band or the bands at its two ends, graded between them |

## `scripts/capy_parts/emit.py`

| Symbol | Note |
| --- | --- |
| `emit` | a half turn of roll is written as PI (clippy refuses 3.142); the seated grid: TW x TH_OUT (the world's bottom rows), the head at home; smoothed over 5 columns (single-pixel steps in either top would jerk the columns) |
| `tops` | wading: per template column from the snout, how far (pixels) the standing body's top is above the swimming one's, so the settling body's back comes down onto the swimming back line (no hump behind the head) and lands on the … |
| `pack` | as rustfmt lays out a short-item array: as many to a line as fit under `width` (rustfmt moves the item that would end a line on column `width` to the next) |
| `band_ch` | A template pixel: `.` for none, the band's digit, or its letter (`a` = 0) on the grey muzzle |
| `rows_of` | Crop to the filled pixels: (u0, v0, rows of `.`/band digits/muzzle letters) |

## `scripts/capy_parts/head.py`

| Symbol | Note |
| --- | --- |
| `HEAD_K` | The top runs nearly straight from the crown down to a rounded corner over the nose; the front is a tall, blunt muzzle with the nostril on its upper half |
| `HEAD_TOP` | the head's top line standing (the bridge of the nose to the ear), for the shading |
| `EAR_AT_STAND` | the shadow inside the ear |
| `MOUTH_STAND` | the mouth corner, under the muzzle's front |
| `HEAD_STAND_A` | a pin on the seated crown; Every pose's head_a is relative to it (HEAD_STAND_A + the turn from the traced head) |
| `HEAD_STAND_AT` | the chest like a shelf; the pivot (back of the skull at mid-depth), world, standing |
| `_home` | the chest line; Standing world point to head offsets from the pivot at home (the seated grid) |
| `HEAD_PIVOT` | Head-local coordinates are the seated grid's: the seated frame shows the head untouched |
| `HEAD_LEN` | snout to the back of the jaw |
| `JAW` | down to the jaw |
| `head_shade` | The head's fur (bands) at home offsets (X, Y) from the pivot: the flank's own band at the cheeks, so the head is the body's colour with no edge at the neck |
| `head_jaw` | The jaw's shadow (bands) at head-local pixel (x, y) (home: the nose on column 0) |
| `head_raster` | standing coordinates of every subpixel; the ear, upright when standing: a rounded superellipse in the standing frame; a narrow shadow along the jaw's lower edge so the jaw reads against the throat |
| `HEAD_HALF_W` | The head is a solid, so it can roll over with the body: across (toward the viewer) it is about four fifths as wide as it is deep, broadest at the cheeks, the blunt muzzle a little narrower, every upright … |
| `head_volume` | the jaw's shadow the profile bands carry (head_raster), which a rolled head turns out of; Every head subpixel (four samples each) as head-local (u, v), its band, its half-width toward the viewer and whether it is ear |
| `HEAD_AXIS_V` | the head rolls about the head-local row through the pivot (mid-depth) |
| `head_roll_points` | the surface normal of the rounded-box slice (its gradient), in (down, toward the viewer) |
| `_place` | The pivot in head pixels: the snout on column 0 and the ear tip on row 1 at home (the crown on row 4 of the seated grid, where the seated eye has a cell of fur over it on … |
| `_stand_of` | Home offsets from the pivot to standing world coordinates |

## `scripts/capy_parts/legs.py`

| Symbol | Note |
| --- | --- |
| `FORE_R` | legs Joint radii (pixels): fore = shoulder, elbow, wrist, toe; hind = hip, knee, hock, ball, toe |
| `FORE_LEN` | upper arm, forearm |
| `FORE_S` | behind hind legs set forward of it; the stations they hang from |
| `LEG_DL` | how far the near legs sit toward the viewer (the far ones away) |
| `THIGH_DL` | the near thigh's hip, out at the body's side so it shows on the flank |
| `HEAD_DROP` | the slope runs from just behind the head to NECK_SLOPE_TO along the spine |
| `NECK_SCRUFF` | the head itself hangs only HEAD_DROP |
| `bands` | lying or rolled (the sleeping and kilby photos): the legs are furred in the coat's brown (shaded where they lie across the belly), the far ones in shadow, only the paws dark |
| `Leg` | One leg: its joints in the body frame (along, up, toward the viewer) at its station |
| `Pose` | One frame as parameters: the spine's bend and roll, where the head is, the legs |
| `spine` | Spine positions P(s), tangents t(s) and dorsal normals n(s) at the profile stations |
| `to_world` | Body-frame points (along, up, toward the viewer) at station `s` to (u, v, depth) |
| `from_world` | World point (upright pose) to body-frame (along, up) at station `s` |
| `leg_world` | `dls` sets each joint's offset toward the viewer (the far legs mirrored) |

## `scripts/capy_parts/legs_posed.py`

| Symbol | Note |
| --- | --- |
| `ik` | the unit direction from the real distance (an out-of-reach foot must not stretch the upper bone); Middle joint between `hip` and `foot` (2D); `bend` +1 puts it in front (toward -u, the knee), -1 behind (toward +u, the elbow) |
| `fore_on_ground` | the shoulder joint swings a little with the foot (the shoulder blade turns), so a foot far behind or ahead of its rest spot stays within the leg's reach |
| `hind_on_ground` | lifted, the foot hangs down forward from the hock, the toes down; A hind leg from the hip to a hind foot flat on the ground, heel at column `x` (lifted and curled up under the rump by `lift`) |
| `FORE_X` | the forefoot's heel at rest: under the elbow, the forearm upright |
| `THIGH_RIM` | bands darker at the near thigh's edge |
| `FAR_DX` | the far feet sit a little behind the near ones, so both read |
| `FORE_SCAP` | how much of a forefoot's swing the shoulder joint follows |
| `four` | Far fore, far hind, near fore, near hind; index 0 near, 1 far in each pair |

## `scripts/capy_parts/poses.py`

| Symbol | Note |
| --- | --- |
| `WALK_A` | each foot moves this far either side of its rest spot (pixels) |
| `WALK_PHASE` | lateral sequence: left hind, left fore, right hind, right fore (near = left) |
| `STRIDE` | pixels the body moves per stride (`WALK_N` frames) |
| `WALK_LIFT` | a swinging forefoot's and hind foot's lift (the elbow and the hock fold) |
| `foot_at` | (along: + forward of rest, lift 0..1) for a foot at gait phase `ph` (0 = touch down) |
| `walk` | frame 2k is the 8-frame walk's frame k (phase (k + 0.5) / 8), the odd ones half way on; forward is -u (the capybara faces left) |
| `graze` | the head hangs from it, tipped down, with the muzzle on the grass (photo 073's young one); the far legs well behind the near ones so all four read |
| `GRAZE_HEAD_A` | the grazing head turned this much nose-down of standing |
| `GRAZE_HEAD_OFF` | and moved (forward, down) on the neck |
| `STRETCH_DROP` | a deep V behind the head; the head held high while the front drops; the shoulders this much lower: the chest goes down |
| `STRETCH_REACH` | the near wrist this far ahead of the shoulders, on the ground |
| `STRETCH_FAR` | and the far wrist |
| `STRETCH_LIFT` | the hips this much higher on straightened hind legs |
| `STRETCH_HEAD` | the head pushed (forward, down) |
| `STRETCH_HEAD_A` | and turned this much further nose-down than walking |
| `STRETCH_BEND` | how far the back dips behind the withers and rises to the rump |
| `fore_bow` | A foreleg bowed forward: the wrist on the ground `reach` ahead of the shoulder, the elbow bent back and down toward the ground, the paw flat ahead of the wrist; the bones keep their standing lengths |
| `stretch` | the front's tangent angle: bisect for the shoulders' drop; far fore, far hind, near fore, near hind (as `four`) the far foreleg reaching ahead and the near one under the chest, so both read |
| `lie` | the belly over the long hind foot lifted off the ground, so the foot shows under it (the lower sleeping photo); settled, so the legs can be placed on the ground in world terms |
| `LIE_DEPTH_K` | the belly lifts a little between the forefoot and the haunch, so the long hind foot shows along the ground under it |
| `LIE_HEAD_A` | (the side-view sleeping photo) |
| `LIE_TOE` | the paw out under the chin, filling the throat's notch |
| `LIE_LIFT` | the belly lifted this fraction of its lower half-depth over these stations |
| `LIE_HOCK` | the heel on the ground under the haunch's front |
| `ROLL_FRONT` | the flop's legs: short and thick, bent at every joint, the upper bone mostly inside the body, the forearm and the shank dark to near-black feet, the hind foot long |
| `FLOP_FORESHORTEN` | each flop leg offset's up and toward the viewer scaled so |
| `FLOP_HEAD_ROLL` | the head stays near its side view, resting on its cheek on the ground (turned at most `FLOP_HEAD_ROLL` with the body), pushed back onto the neck so the throat runs into the chest without a waist |
| `FLOP_TIP_HEAD` | a front leg sticks up out of the top of the head like a horn |
| `flop_legs` | The four flop legs (far fore, far hind, near fore, near hind) as `sleg` offsets, each turned toward or away from the viewer by `FLOP_FORESHORTEN` |
| `tip` | Tipping: the back rolls away, the belly turns to the viewer and the legs fold up off the ground, bent at the elbow and the hock, the paws flopped toward the head |
| `on_back` | the head turned chin up with the body (its nose lifted off the ground, the throat up) |
| `SEAT_KNOTS` | the two forelegs from under the chest, wide at the elbow and tapering to the wrist, the forefeet flat and forward; the thigh a heavy oval of its own on the haunch, its edge darker, the knee forward and low |
| `SEAT_AT` | station 0 (the neck) at this column |
| `SEAT_FORE_R` | the seated forelegs' radii: elbow, wrist, paw |
| `SEAT_FAR_HIND` | the far hind foot hidden behind the near one |
| `SEAT_HIP_W` | the hip, world: in the middle of the haunch |
| `SEAT_KNEE` | the near knee: forward and low on the haunch |
| `SEAT_HOCK` | the near hock's column, on the ground under the haunch |
| `seated` | the rump on the ground, the neck's front under the back of the head; the far hind foot hides behind the near one |
| `SOAK_BACK` | pixels of the back's highest point (the neck) above the water |
| `SOAK_NOSE` | the nostril this many pixels above the water (the swimming photo): the |
| `soak` | the head placed by its nostril: SOAK_NOSE above the water, the back of the skull on the neck |
| `blend` | the rump's own drop: the spine tips from the chest; each leg moves with its own end of the body: the hind legs with the rump, the forelegs with the chest |
| `HOCK_PATH` | the hock on the graded offset from the hip at its graded height ("arc": turned about the hip, swung the hock 2.6 cells back and forth lying down) |
| `planted` | the bones' lengths on the picture plane (their depth runs toward the viewer); out of reach: the wrist or the hock on the leg's full length toward it |
| `_LIE_QUARTERS` | lying down, (rump, chest, head) fractions at the sixth steps: the rump goes down first, the chest follows and the head comes down last, so no step moves more than a third or so of the body's cells as the … |
| `SIT_STEPS` | standing up from sitting, the fraction at each step: the first step is the rump leaving the ground, the biggest change of outline, so it is the shortest |
| `SIL_STEPS` | in-betweens per change of silhouette |
| `changes` | steps 2, 4, 6 are the old quarter steps; sitting down is standing up played backwards; getting up is lying down played backwards |
| `WADE_TWEEN` | how far from standing to swimming the two wading in-betweens are |
| `stand_bones` | The standing near leg's bone lengths (body frame), shoulder or hip down to the toe |
| `true_bones` | The same joints redrawn from the shoulder or hip with the standing leg's bone lengths, each bone keeping its direction, so a folded or raised leg is the same size |
| `leg_rest` | A leg given as world points of the standing body (it rides along however the body moves); `dls` sets each joint's offset toward the viewer; Its bones keep the standing leg's lengths whatever the points say |
| `leg_screen` | A leg posed in the frame's own screen terms: each joint after the shoulder or hip as (along, up, toward the viewer) from that joint, turned back into the body frame through the pose's roll |
| `sleg` | A flop leg from screen offsets (along, up, toward the viewer) off its shoulder or hip, in the front pair's bands or the back pair's |
| `side` | Halfway over, belly to the viewer: the legs folded up at the body's edge, the forearms and the shanks short and bent, the forepaws flopped forward and the long hind feet pointing forward; the far legs behind them |
| `sized_bones` | The joints redrawn from the shoulder or hip with bone lengths `lens`, each bone keeping its direction (`true_bones` with lengths of its own) |
| `near_hip_u` | The near hip's column (world) of a resolved pose |
| `change_shift` | 0 for any other pose |
| `stand_chin` | Standing, chin lifted for a scratch: the head turned nose-up and raised a little |
| `lie_chin` | Lying, chin lifted for a scratch: the head off the ground, nose-up |

## `scripts/capy_parts/render.py`

| Symbol | Note |
| --- | --- |
| `preview` | the eye: a 2 x 2 hole in the top of its cell, toward the back of the head; Cells as the pet draws them at w x h: sextant bits and colour per cell |
