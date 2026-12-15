# Capybara drawing history

How the capybara's drawing got to where it is: the notes that used to sit in `AGENTS.md` and in source comments, word for word. Nothing here is needed to work on the code; the [[Code Notes|Code-Notes-src]] pages hold what still applies.

## From AGENTS.md

```text
# terminal-pet
Rust (crossterm + ratatui + rand 0.9). Shared engine: `src/app.rs` state machine, `src/art.rs` Canvas + squid drawing, `src/social.rs`/`src/link.rs` visits. Non-squid pets implement the `Pet` trait in `src/pet.rs` (engine code never matches `Kind::Cat`/`Kind::Dog`; the squid stays off the trait). Per-pet: `src/cat.rs` (child module of app; breeds, cat poses/timers), `src/cat_art.rs` (cat + room drawing), `src/dog.rs` (breeds, poses, timers, `Pet` impl), `src/dog_art.rs` (dog + backyard). Capybara: `src/capybara.rs` (looks, poses, idles, melon, mud roll, `Pet` impl) and `src/capybara_art.rs` (capybara + riverbank hot spring; feet on the cat's paw row; `soak_shift` sinks it into its pool; a lowered or lifted head bends the torso's neck after it, `NECK_FADE`; wading in walks to the pool for the first `WADE_IN` of `sink`, then settles in place over `SETTLE_SECS` through a per-column drop, `Sprite::drop`, applied inside sprite sampling so the back sinks without cell steps; rig frames and the seated back drop lone one-block pins, `Sprite::spike`; the flop's head turns most of the way with the body as it tips, its chin and throat to the viewer and the eye on the crown's edge (`FLOP_TIP_HEAD` (0.7, 1.2, 0.95) since round 14: the round-13 judges, all three, read an upright head on a body on its side that then flipped upside down in one jump, and a foreleg rising behind the eye like a horn; rounds 11-13 turned it only (0.2, 0.25, 0.2), under the 0.3 of roll at which the eye reaches the head's edge and the ear's shadow goes, because round 10's 0.65-1.15, after the round-9 judges read an upright head on a rolled body, drew a blob with no eye or ear to all three round-10 judges), and on its back turns upside down with the body, chin up and the eye low (`FLOP_HEAD_ROLL` 3.04 since round 11; at 2.2 the eye fell off the head), its four legs stout and raised in two pairs (`flop_legs`; round 11, the round-10 judges, all three: thin hooks like horns or a tail, the forelegs flat flaps like wings: nearly the standing legs' thickness, `ROLL_R`, the forearms up with the paws bent forward, the hind knees forward under the haunch and the long feet forward, in the coat darkening to darker feet, `ROLL_FRONT`), and `HEAD_SLICES` finds the eye and nostril on a rolled head; upside down (`Sprite::flipped`) the open eye moves up off the crown's edge into the fur, round 12; the raised legs are foreshortened on screen, `FLOP_FORESHORTEN` (0.58, 1.5) since round 18 with `ROLL_R` thicker (11 and 14 at the body) and on its back the legs folded over the belly, the forelegs back from the head and the hind knees forward (`BACK_LEGS`; the round-17 judges, all three: long thin legs bent like a dog's sticking far up), (0.8, 1.3) from round 13 with `ROLL_R` slimmer below the elbow and the knee so the bends show (the round-12 judges, all three: straight pegs with no joints; round 12: (0.7, 1.4)); the tipping head thrown back chin up, `FLOP_TIP_PITCH` (round 13: in frames 2, 3 and 6 the round-12 judges read an upright head with the legs up; (-0.15, -0.25, -0.2) since round 14, less now the head turns), with `ROLL_R` near the standing legs' thickness: the round-11 judges, all three, read long stalks; round 14: thicker where they leave the body and at the elbow and the knee, the paw a little wider than the wrist (the round-13 judges, all three: thin straight posts), the legs folded shorter while it tips, the forearms rising behind the shoulder with the paws bent back toward the chest (`TIP_LEGS`, `SIDE_LEGS`, `TIPBACK_LEGS`, `BACK_LEGS`), on its back the barrel bent less (`BACK_KNOTS`) and the near hind knee over the hip (the round-13 judges: the belly highest at the front, a hind leg far past the rump)). Every capybara frame, seated included, comes from one capybara defined once as parts in `scripts/capy_parts.py` (round 12: a barrel that bends and rolls, its half-width graded along it since round 16, narrow at the neck and broadest at the belly (`WIDE_K`; only the rolled body shows it: the round-15 judges, all three, read on its side a flat slab of even thickness with the neck as wide as the body; round 18: the neck 0.84 and the belly 1.08 of the standing width, 0.62 and 1.12 before, the round-17 judges, all three, reading a peanut pinched between a front and a rear lobe), a box head about a quarter of the length, four legs, dark from the belly line down, with blunt feet about a third of the standing height under a raised belly (slimmer below the elbow and the stifle since round 10, toward 028, a little thicker again in round 11 and round 12, slimmer again in round 13 with a fuller rump (`BARREL_TOP`, `HIP`; `HIP` 121.5, 3 px further back since round 16, the round-15 judges reading the rump bulging behind inset hind legs; round 18: the haunch's radius at the hip 10.5 (`HIND_R`; 13.5 stood 7 px past the rump's end) and the hind leg 6 px ahead of the hip (`HIND_X`), the round-17 judges, all three, reading a ball of rump behind the hind legs) and a sagging belly (`BARREL_BOT`) with a sharp change to the near-black at the elbow and the knee: `FORE_R`, `HIND_R`, `LEG_DARK` 0.8; round 14: the belly up to 5 px higher mid-body, as 028 (the round-13 judges, all three: hanging nearly to the knees), and shorter feet under a higher hock (`FORE_TOE` 3.6, `HIND_META` 8.5, `HIND_TOE` 3, `HOCK_UP` 9.5; round 17: longer flatter feet, `FORE_TOE` 5, `HIND_TOE` 4.5, the paw and sole thinner in `FORE_R`, `HIND_R` (round 18: the forearm and the wrist thicker again, `FORE_R` [9.5, 6.0, 3.8, 2.8], the round-17 judges reading thin stubs), and the hind shank near upright under the rump, `HIND_X` 9 px ahead of the hip, the walk's hind swing `WALK_AH` 12 (the round-16 judges, all three: small round blob feet, the hind legs slanting back with the feet behind the rump); the round-13 judges, all three: long flat dark paddles); `BARREL_BOT`, its front raised to 028's throat in round 10 and lowered 1-2 px to the jaw's back in round 16 (the round-15 judges, all three: no neck, the throat stepping in under the jaw); 028: 36%), the forelegs just behind the head (`SHOULDER` 41) and the neck's top raised under the head (`HEAD_DROP` 2 since round 18, its top about level with the shoulders: the round-17 judges, all three, read the head held high and upright on a thin neck behind a deep notch; -5 in round 17, the head carried over the chest with its crown above the back: the round-16 judges, all three, read no neck, the chin at the belly line and the ear a notch inside the outline; 4 in round 16, the round-15 judges reading the head's top in line with the back; 3 in round 15, the round-14 judges wanting the head lower than the back; 1 in round 14, the round-13 judges reading the head low; 3 in round 13; 4.5 until round 9) and the standing poses' nape lowered behind the raised head and rising into the back (`NECK_SCRUFF` 3 since round 18, a shallow dip, the round-17 judges, all three, reading a deep notch behind the ear; 8 in round 17, the round-16 judges, all three, reading no dip behind the ear; 0 in round 16: the round-15 judges, all three, read the outline stepping up behind the ear; 4 in round 15, 3 from round 10 to 14) sloping into the back by `NECK_SLOPE_TO` 45, one band map shading all of it; proportions from `plans/CAPY_ANATOMY.md`, walk after Muybridge Plate 746, the grazing head turned nearly upright nose-down so its flat front meets the grass (`GRAZE_HEAD_A` 1.25 since round 18; at 0.70 the round-17 judges, all three, read a pointed wedge with the nostril on its side), the stretch a gentle bow since round 18 (the shoulders 3 and 6 px down, the back's dip halved, `STRETCH_BEND`, the head pushed forward and down with the shoulders, the far foreleg reaching ahead under the chin and the near one bent under the chest, both in the standing legs' bands, `STRETCH_*`; the round-17 judges, all three, read one pale ramp from the chest to the ground, a deep V behind the head and the head held high), the `space` flop as 7 poses belly/tip/side/back/twitch/tip back/belly); `plans/r8/venv/bin/python -I scripts/capy_parts.py splice` writes `src/capybara_frames.rs` (about 3 min; `preview DIR` for PNGs). The swimming back runs from the back of the skull at about the crown's height and slopes evenly into the water about one nose-to-ear length behind the ear (`SOAK_KNOTS` bent evenly since round 16 so the back slopes in one line from the ear into the water: the round-15 judges read a short low hump, flat behind the ear and then a steep drop; bent less at first in round 15: the round-14 judges, all three, read a steep drop behind the ear; `SOAK_BACK` 9 since round 18, 12 from round 14: the round-13 judges read a hump behind the head at 15), since round 18 only the head's top strip out, the nose 10 and the crown 15 px over the water (`SOAK_NOSE` 4.5, `SOAK_HEAD_A` 0.04 nose-up of the standing head; the round-17 judges, all three: a short tall head standing well out of the water, the eye below the nostril; `SOAK_NOSE` 10.5 from round 14 with about two thirds of the head out, the round-13 judges, all three, reading the head above the water short and squat; 0.26 nose-up from round 16; 8 in round 13, 10 from round 9; the splice writes it for the Rust head limit), the eye open while it wades in and shut once it soaks, the coat a darker, duller brown when wet (`wet_fur`, about half round 11's darkening since round 12: the round-11 judges read it near-black); wading in sinks the body level (`WADE_DIP` of the soak depth), never nose first, then each column settles onto the swimming back line, hindquarters first (`WADE_SETTLE`, written by the splice: the standing top's height over the swimming top's per template column; round 18: easing in faster, `1-(1-k)^(3.5+2.5 rear)`, so half way through the head is nearly down to the swimming one's height), so no hump rises behind the head; once in, what sinks below the water line past the pool's end is hidden by the bank. The head is photo 028's trace at the pet's size (`HEAD_028`, `HEAD_K` 1.22 since round 15 with `HEAD_028`'s top line raised from the eye forward and its front upright, a bigger box, its front's corners tighter and the jaw level and 1-3 px deeper back to the throat since round 16 (the round-15 judges: a rounded snout over a shallow jaw; the round-14 judges, all three: small, short and rounded, its top flush with the neck; round 14's 1.12 was overlaid on 028 at the pet's size; round 13's 1.15 hung its chin 8 px under the photo's; round 12's 1.3 overran 028's crown and jaw and the round-12 judges read it merged into the body), its jaw rising from the chin to the throat as 028's so a throat shows under it (round 13), its jaw deeper than 028's (1.12 from round 7; all three round-11 judges: the head a third of the body's depth, they want it nearly as deep as the shoulder), `HEAD_TILT` 0), its home turned 0.05 nose-up (`HEAD_STAND_A`; 0.15 until round 10, whose level seated head the round-10 judges read as a plank jutting over the chest; other poses give their turn from the trace, `HEAD_WALK_A` 0.14 nose-down of the standing head since round 17 (0.17 in round 16 (the round-15 judges: level, the muzzle level with the eye; 0.09 in round 15, the round-14 judges: carried level; 0.03 in round 14, about the trace's angle, after the round-13 judges, all three, read it low, drooping below the chest line; 0.16 in round 13, 0.04 from round 9)), the ear a small rounded nub on the back of the crown that rises about two sextant rows above it (the seated-head test reads it; round 10: smaller and further forward, over 028's ear, `EAR_STAND`; round 11: 0.7 px higher so it still clears the less nose-up seated crown; round 13: 4.2 by 3.0, 1.5 px further forward, the round-12 judges reading a tall tab far behind the eye; round 14: 3.8 by 3.3 in the same place (the round-13 judges, all three: a tiny flat bump far back; any further forward and the seated-head test finds it within a cell of the eye at 60x20; round 15: 0.6 px higher and 0.7 px further back, so it still rises two sextant rows over the bigger head's raised forehead and stays a cell behind the eye at 60x20); round 12: 4.0 by 3.4 with superellipse power `EAR_N` 3, a rounded cup with a flat top, in band 3.3 (2.6 read as a dark post seated)); round 10 redrew `HEAD_028`'s jaw to 028's level box with a heavy chin, the snout's front rounded; round 11 squared the muzzle's front upright, filled the chin and dropped the notch at the throat (the round-10 judges read a notch under the jaw). The coat is one band map, by default a golden tan with near-black lower legs (round-13 loop round 12, the set that passed: `BROWN` 8A5E44, `LIGHT` CA9672; a muted red-brown before; round 17: `BROWN` 764834, `LIGHT` C48464, redder and more saturated toward 028's flank, the back greyer and darker (`BACK_DULL` 0.38, `BACK_DARK` 0.48 in `capybara_art.rs`, mirrored in `capy_parts.py`), the round-16 judges, all three, reading a dull greyish brown nearly one tone; lying, on its belly or its back and the in-betweens by how much they lie, the coat goes `LIE_DRY` 0.6 of the way to `sandy`, a duller grey-tan of its own lightness (round 18, `capybara_art::lying`, mirrored in `capy_parts.py` `lying_of`; the round-17 judges, all three, read a saturated red-brown beside the sleeping photos' dull grey-tan to sandy coat); the nap dims only 0.12 toward night (0.3 before: the round-16 judges read the nap dark beside the pale sleeping photos); round 16: `BROWN` 704C3C, `LIGHT` BC8466, less saturated and a little redder, the round-15 judges, all three, reading an orange-brown and wanting a muted reddish-brown to grey-tan; round 12: `BROWN` 764E38; round 11: 7A4C33, `LIGHT` C8805A, a warm red so the lit flank shows 028's red, `DARK` 2C221C in `capybara.rs`, mirrored in `capy_parts.py`; round 9's muted 8C684C read as a dull grey-tan to the standing-photo judges, round 10's 84583E with a sandy light tone as one flat shade from head to rump), a dark back shading softly into a bright red flank below the middle and darker again under it, as the standing photo (`BARREL_FUR`; round 10: all three round-9 judges read a hard dark band over a pale one; round 11: all three round-10 judges one flat shade; round 14: a darker, greyer band over the top quarter of the depth shading into an even red-brown flank by the middle, the belly a shade darker (`BARREL_FUR` 2.3 to 5.2, since round 16 2.6 to 5.1 with the shading spread over more of the depth, the round-15 judges reading a sharp dark saddle; the round-13 judges, all three: one even orange-brown with a paler belly), the neck darker all round (`NECK_DARK` 0.6, 0.8 on top and 0.5 under) against a paler face (`head_shade` 4.85, 0.4 paler at the nose since round 15, 1.2 in round 14), a neutral warm-grey muzzle (`MUZZLE_GREY` (5, 36), `MUZZLE_TINT` (2, 0, -2), `MUZZLE_MIX` 0.35 since round 15 (one round-14 judge read a pale pinkish-grey patch over the front third in 7 animations), 0.45 in round 14; the round-13 judges, all three: no neck, the muzzle the head's colour), the lower legs black from the knee and the elbow (the far legs too since round 15: the round-14 judges read them mid-brown); round 13: the back darker shading evenly into the flank (`BARREL_FUR` 2.8 to 5.1), the face paler toward the front with a darker jaw shadow (`head_shade`), a faint grey muzzle (`MUZZLE_GREY` (2, 24)), the far legs dark brown, the round-12 judges reading one flat brown; round 12: even again, as all three round-11 judges read an orange band along the flank and asked for one even reddish brown), the top of the rump darker from the hip back (`RUMP_DARK`), the neck darker behind the head (`NECK_DARK` 0.6 since round 14, darker on top than under; rounds 11-13 0.35 on the top only, as all round at 0.9 the round-10 judges read a grey patch over the shoulders and a dark stripe down the seated chest), the head's band between the back's and the flank's; template letters `a`-`j` are a grey muzzle's bands (`MUZZLE_GREY` in `capy_parts.py`, `muzzle_grey()` in Rust), off again since round 10 (`MUZZLE_GREY` (-2, -1) marks nothing; round 8 had turned it back on and the round-9 judges read a pale grey tip). The lying body is a mound highest at mid-back, its rump rounding down to the ground and the belly on the ground (`LIE_KNOTS`, `LIE_DEPTH_K`, `LIE_SINK` 5 and `LIE_DEPTH_K` 0.97 since round 18 with `LIE_KNOTS` rising from behind the head into a dome about 2.6 times as long as it is tall, highest a little behind the middle, the head 0.45 nose-down with its jaw pressed `LIE_HEAD_SINK` 8 px into the ground (`Pose.head_sink`; render cuts a floored head at the ground and fills under a jaw within `JOWL_NEAR` of it, `jowl_points`): the round-17 judges, all three, read a long low slab with the head held up level beside it; 13 and 0.92 in round 17, a long low loaf little taller than the head, its back a few rows over the crown as the lower sleeping photo, the dark belly band under the ground (render drops barrel fur sunk more than `SUNK_DROP` 2 below the ground, so the sunk rump does not smear back along it), the haunch smaller (`LIE_HIND_R`) and the near hind knee folded forward of the sunk hip (`lie_knee`; the in-betweens put each knee on the side its ends' knees lie, `planted`), the round-16 judges, all three, reading a tall dome peaking over the rear with the head off the ground; `LIE_SINK` 2 and `LIE_DEPTH_K` 0.98 in round 16 with the spine rising more behind the head and curling down sooner over the rump (the round-15 judges, all three: a tall dome highest near the rump, the chin held off the ground; round 15: 1.5 and 1.04, the spine arched so the peak is at mid-back, the round-14 judges, all three, reading a long low slab highest at the rear, the head's top far below the back with no ears; round 14: 2.5 and 0.95, a high rounded mound tallest over the middle and the hips), the spine rising from behind the head (the round-13 judges, all three, read round 13's 6.5 and 0.88 as a long low slab barely taller than the head; round 12's taller loaf, 4.5 and 0.97, read as highest at the rear); `LIE_TUCK` -0.6 under the neck since round 11, the throat filling down to the ground with no notch under the jaw; round 9: a lifted belly showed a gap; the lying feet in the coat darkening to dark toes, `LIE_FORE_BANDS`, `LIE_HIND_BANDS`, lighter since round 16, nearer the coat as the sleeping photos: the round-15 judges read dark blocks), the near hind foot long and flat on the ground ahead of the hock (`LIE_HOCK`, 105 since round 17), its spine 0.97 long so it measures the standing length (`LIE_LEN_K`), the head on the ground, 0.45 nose-down since round 18 (0.06 nose-up in round 17 with its underside flat; 0.22 nose-down in round 16 (`LIE_HEAD_OFF`, `LIE_HEAD_A`; the round-15 judges, all three: the chin held off the ground; round 15 raised it 4 px, 0.16 nose-down; 0.24 in rounds 13-14, on its chin with the nose on the ground; 0.12 before), the forefoot forward under the chin and the paw and the long sole darker (round 13) with the neck's top no longer raised behind it so the ear stands clear (`LIE_SCRUFF` -3 since round 17, the nape a little raised so no notch parts the head from the low back; 1.5 from round 15; -6 raised it so the back ran from the crown into the mound and hid the ear); the seated body is one egg fitted to the Commons photo "Capybara Sitting Sideways" (`plans/r8/tools/seatfit3.py`, photo `plans/r8/ref/sitting_sideways.jpg`), the back running from behind the ear in one convex curve down to a broad rump, short forelegs under a low chest (the far foreleg's top in the coat since round 12; round 13: the chest's underside drawn up half its depth around the forelegs, `SEAT_TUCK`, so two forelegs show under it, and the hind sole pressed flat, `SEAT_SOLE` 1.45 times the standing one since round 18 in a dark brown, from further back (`SEAT_HOCK` 76), 1.15 from round 14 (1.35 in near-black read as a long dark bar to the round-13 judges): a dark column down the chest), the thigh in the coat with only the hock and foot dark and its edge darker (`SEAT_KNOTS`, `SEAT_LEN_K`, `SEAT_DEPTH_K`, `SEAT_FORE`, `SEAT_HIND_BANDS`, `SEAT_RIM` 1.6 since round 18, 0 before); round 18 (the round-17 judges, all three: the head perched on top as a separate block with the outline stepping in under the jaw, the forelegs thin sticks, no thigh or hind foot): the throat filled under the jaw down into the chest (`SEAT_THROAT`, `throat_points`, fading with the seated head in the in-betweens), the forelegs thicker (`SEAT_FORE_R`) and further apart (`SEAT_FAR` -13), the belly drawn up less (`SEAT_TUCK` 0.35); the belly's lift is blended between poses like every other part (`tuck_of`); on its back the belly shows a little paler (`BELLY_ROLL`, up to the belly band since round 10, toned down in round 12: the round-11 judges read a bright salmon belly; 1.25 at the top since round 16, the round-15 judges reading it the sides' colour). `tidy` fills enclosed holes of up to `POCKET_MAX` 30 pixels with the fur around them (round 12: black holes in the feet). No shut-mouth line since round 14 (the round-13 judges, all three, read round 13's one-pixel line of night from the mouth's corner forward as a long slit or an open smile cutting the chin off; it was there because the round-12 judges saw no mouth or chin, and cut through the front it read as an open beak). The open eye is a 2x2 sextant dot high by the ear (round 18: `EYE_STAND` 1.6 and `NOSTRIL_STAND` 3.2 px lower, the round-17 judges reading the eye and the nose on the top outline), and the closed eye a straight 4-pixel slit (a 3x1 slit read as a dash, a curved lid as a smile). The splice writes pi as `PI` (clippy `approx_constant`) and leaves out the `PI` import when no head turns a half turn. The seated grid is the parts world's bottom `TH_OUT` = 77 rows (`SEAT_TOP` = 16 empty rows cut off: the round-4 grow under A3, every frame 20.8% bigger at 96x22, feet row unchanged; the round-6 grow is `GROW` in `capybara_art::capy_h`, capped at every row above the feet but the top one, which the chin-up head rises into: 17 rows at 96x22; hats, yuzu and flowers worn on the head sit lower, over the crown, when the pane has no room above it) and is trimmed one empty column behind the rump (85 columns, `TW`; the game rounds the half width to a whole cell; any wider and a 60x20 pane's bank no longer holds the sit at the cat's height). Lying down and getting up move the rump, chest and head at their own fractions, and a foot on the ground at both ends stays on the ground between them (`planted` in `blend`, round 11: the round-10 judges, all three, saw the lowering rump curl down into a hook) (`LIE_STEPS` in `capy_parts.py`, searched against a since-deleted no-pop test; the pet slides each in-between by the two silhouettes' interpolated middles, which the Python preview does not). Round 19 (the round-18 judges, all three: a deep level box of a head with its jaw at the chest line and no neck, a lighter orange patch on the rump and haunch, lying a pointed head and a pinkish coat, the stretch's forelegs one wedge, the grazing ear at the front-top corner): `HEAD_028`'s jaw about 2.5 trace units higher with both front corners rounded as 028's, `BARREL_BOT`'s front raised to 028's throat so the neck's underside slopes from the jaw's back into the chest, the near thigh in the rump's band (`THIGH_BANDS` (3.9, 3.6), (4.8, 4.2) before; seated `SEAT_HIND_BANDS` likewise), the face nearer the body's colour (`FACE_BAND` 4.55, `FACE_NOSE` 0.25), the lying head 0.2 nose-down and `LIE_HEAD_SINK` 3 with `LIE_DRY` 0.35 (both files) and a darker lying sole, `GRAZE_HEAD_A` 0.95, the stretch's far foreleg further ahead (`STRETCH_FAR` (0, 22, 29), `STRETCH_REACH` (0, 1, 2)). Round 20 (the round-19 judges, all three: the rounded front a hamster's dome tapering to a point, a pale head, thin legs, a flat belly, the eye forward): `HEAD_028`'s front upright again with tight corners at round 19's jaw height, `HEAD_WALK_A` 0.2, `FACE_BAND` 4.3 and `FACE_NOSE` 0.1 with the cheek 0.15, the eye 1.3 further back (`EYE_STAND`; more fails the seated-head test), `FORE_R` [10, 7, 4.6, 3.2], `HIND_R` [10.5, 7.8, 4.8, 3.8, 2.8], `BARREL_BOT` 1.5 px lower mid-body, the lying thigh `LIE_HIND_BANDS` (4.2, 4.0). The judges' wishes swing from round to round (round 18: a sloping top and rounded muzzle; round 19: a flat top and square muzzle), so check a fault against 028 before following it. Round 21 (the round-20 judges: short thick stumps that barely swing, no foot lifted, blob feet, the eye low and mid-head): the walk's stride wider and higher (`WALK_A` 19, `WALK_LIFT` (11, 11)), longer feet (`FORE_TOE` 6, `HIND_TOE` 5.5), the legs between rounds 19 and 20 (`FORE_R` [9.8, 6.5, 4.2, 3.0], `HIND_R` [10.5, 7.2, 4.3, 3.6, 2.7]), the eye 1.1 and the nostril 1.4 higher. The round-13 worker/judge loop is `scripts/capy_panel.sh` (work in `scripts/capy_panel.py`, files in `plans/r13/`; it replaced the round-12 panel, whose rounds 1-21 stay in `plans/r12/`): `--calibrate` (the whole pipeline on the two sets the owner rejected, every judge must FAIL both, before round 1 and after any prompt change), `--baseline` (scores the kept best), then per round three candidates, each built on `main` from the kept best and handed over with `--cand K "<fault>" "<change>"` (refuses a parameter within 5% of a value a `discard` or `old-prompt` row tried, commits on branch `r13/r<N>-c<K>`, captures, returns to `main`), then `--judge-round` (3 fresh `claude -p --model opus` judges per candidate with `scripts/capy_panel_prompt.txt`: blind `ANIMAL=`, per animation `OVERALL=` and zero or more `FAULT=<photos show> | <drawing shows> | <part> | <major or minor> | <confidence 1-5>`, then `RANK=` worst first; one second-pass conversation per candidate with `scripts/capy_panel_filter.txt` answers `CONFIRM` or `REJECT` per major; score = confirmed majors; the lowest score is kept and `main` fast-forwarded only if it is below the kept best's and all three judges named the animal; else `main` stays). The next target is the animation most judges rank worst among those with a confirmed major. `plans/r13/results.tsv` has one row per candidate (rounds 1-20 imported as `old-prompt`), `faults.tsv` the confirmed majors by how many judges named them, `JUDGE_LOG.md` one line per judged set with both prompts' hashes, `state.json` the kept best and the 8-hour clock. `--history [animation]`, `--cand` and `--status` start no `claude`: run them as `plans/r8/venv/bin/python -I scripts/capy_panel.py ...` (the usage guard counts them all the same, see below). The sitting animations are judged beside `plans/r8/ref/sitting_sideways.jpg`. Round-13 run of 2026-12-11 (baseline 15 confirmed majors): round 1 kept candidate 2 (score 12; the roll's tipping frames: the far pair of legs folded low behind the body so two clear legs stand, `TIP_LEGS`, `SIDE_LEGS`, `TIPBACK_LEGS`, `ROLL_R` a little slimmer, `FLOP_FORESHORTEN` (0.8, 1.2)); rounds 2-4 worked on the seated pose (slimmer, longer forelegs, less belly tuck, a nape dip, a domed back, a fuller throat, the body moved forward under the head) and every candidate scored 13-21, so all were discarded; the same set re-judged swings by about 3, and on every seated candidate the judges still ask for an upright sit with a neck. Round 5 (judged again at 7 PM ET after the first judging hit the usage limit) kept candidate 3 (52cc698, score 11; seated: the head 0.14 nose-up of home, `SEAT_HEAD_A`, the forelegs a little slimmer and closer, `SEAT_FORE_R` [7.0, 4.9, 3.5, 3.1], `SEAT_FAR` -8.8, in the coat's colour down to brown paws). Rounds 6 and 7 worked on the roll's tipping frames (the legs hanging across the belly inside the outline, round 6: read as dark smudges; the body raised with the legs reaching down past the belly's edge and forward, round 7: read as an upright crouch; the tipping head turned less, slim seated forelegs under a drawn-up belly: read as a hollow body with a triangular gap, lower forelegs on its back) and scored 15-21, all discarded. The first day ended after round 7 at about 8:18 PM ET (6.0 of the 8 hours, no PASS): the usage guard blocked round 8's handover (`plans/r13/round-8-unjudged/` holds that attempt's diffs). The owner then let the run go on until 8 AM ET: round 8 (roll) scored 11-19, all discarded; round 9 kept candidate 1 (1343c9a, score 8; the roll's head turning over gradually, `FLOP_TIP_HEAD` (0.9, 2.4, 2.1), seated forelegs slim and set back under the chest); round 10 kept candidate 2 (cfc7eca, score 5; a longer, thinner seated foreleg at the chest's front edge, `SEAT_FORE` (26.5, 70), `SEAT_FORE_R` [4.6, 3.0, 2.5, 2.6], `SEAT_FAR` 0, the hind foot just behind it, `SEAT_HOCK` 60); round 11 sank the grazing head 4 px into the grass (2-3 judges per set: no neck, a vertical step from the back onto the head, the ear at the front-top corner) with a golden tan coat (no coat fault from any judge), a paler grey-tan (read too pale: the photos a dark reddish-brown) or a paler lying coat, scored 9, 24 and 11, all discarded; round 12 candidate 1 (ad8895e), the golden tan a little greyer with nothing else changed, scored 0: PASS at 1:38 AM ET on 2026-12-12, all three judges naming the animal blind and no major confirmed in any animation (its two siblings, with the forearms folded on its back and a shorter stretch reach, scored 12 and 7: the stretch's forelegs then read as one broad slab). The passing strips are `plans/stills/capy-r13-<animation>-strip.png`. The same frames re-judged move by about 5 (round 10's three near-identical sets: 16, 5, 14), so the 0 is one draw of three judges: `scripts/capy_panel.sh --rejudge` (one more draw of judges on the baseline's frames and the kept best's; rows in `plans/r13/rejudge.tsv`, keeps or discards nothing, one guard launch) run twice at 2 AM ET scored the passing set 6 and 6 (FAIL: the grazing head a pointed wedge, the roll's head a square block, the walk's feet not lifting) and the baseline 14 and 13 (15 at first), the sitting animations 0, 0, 1 against the baseline's 1, 5, 6. A set's total moves by about 5 on animations nobody touched (round 7 candidate 1: the same sitting frames as the kept best and 6 majors elsewhere against its 1), so a kept score is a low draw and a candidate needs about 4 fewer majors to beat it. `scripts/capy_r13_report.py` writes `plans/r13/REPORT.md` (four tables) from `results.tsv`, `faults.tsv` and `state.json`, with no judge. The usage guard counts each `--cand` and each `--judge-round` (also `--status` and `--history`, however they are called), so a round costs 4 of the day's 30 launches; read `plans/r13/state.json` and `results.tsv` directly instead. `--cand` does not splice: run `capy_parts.py splice` and `cargo test` first; a candidate cannot be handed over twice in a round. Before round 13 the round-12 fault-finding three-judge panel was `scripts/capy_panel.sh "<commit msg>"` (commits, captures every frame at 96x22 through the `dump_panel` test into `plans/r12/round-<N>/`, then 3 fresh `claude -p --model opus` judges with `scripts/capy_panel_prompt.txt`, which never names the animal: a blind step on one walk frame answered `ANIMAL=<word>`, then every animation beside uncaptioned photos (`plans/r12/photos/`) with at least 3 faults each rated major or minor; PASS = all three say capybara blind and rate nothing major; one line in `plans/r12/JUDGE_LOG.md`); `--judge-dir <folder>` judges dumps without committing or capturing; `--calibrate` judges the sets the owner rejected (round 11, round 9), which every judge must FAIL; `--no-judge` only writes the pictures to `plans/r12/preview`; each run counts as a usage-guard launch. `scripts/capy_frames.py` turns dumps into strips, `scripts/capy_refsheet.py` builds the photo/frame reference sheet. On panes whose bank is shorter than the standing body `capybara_art::walk_overhang` lets the forefeet wade over the pool rim (up to half the body) to keep 8 columns of walk; every non-seated frame is shifted in so it ends a column short of the right edge. Capybaras send `Msg::Splash` (`SPL`) on `space`; every pet implements `Pet::on_splash`; capybara guests arrive with `ARRY`. Capybara live motion (2026-12-12): the walk is 16 templates a stride (`WALK_N`), the body advancing `stride_cols`/16 only when the leg frame changes (`WALK_FPS` 4.5, start and stop eased over `GAIT_T` 0.3 s, a turn holds the standing template `TURN_HOLD` 0.2 s); the forefeet stay on their column, the hind feet slip up to a column a frame because the judged `WALK_AH` 12 is shorter than `WALK_A` 19. Sit, stand and lie change over `SIL_T` 0.8 s through 7 in-betweens (`SIL_STEPS`; steps 2, 4, 6 are the judged quarter steps, `art::step_k(q)` gives the k that shows step q; 5 in-betweens moved the head 5 columns a frame at 96x22). The roll's poses last 0.45, 0.3, 0.25, 0.7, 0.3, 0.3, 0.45 s with one `blend` in-between per jump (`ROLL_TWEEN`); graze head-down, the stretch and the wade-in swap (`WADE_TWEEN` (0.93, 0.96), `SETTLE_SECS` 2.1) have in-between templates; chin scratch has its own templates. Breathing (`breath(t)`: a beat at 0-0.8 s and a shallower rear beat at 1.6-2.4 s of every 3.2 s) runs in every pose, an ear flick every 3-7 s from the capybara's own rng. The eye cut works on any fur character (`fur_bits`, unknown = full cell), specks skip eye cells, the dark look has `EYE_GLINT`. `plans/r8/venv/bin/python -I scripts/capy_record.py [animation ...]` records live panes through one tmux control client into `plans/stills/capy-motion-<animation>.png` (frames every 62 ms; about 2 min for all ten); `scripts/capy_demo.sh <animation>` runs one live. The splice takes about 7 min now (83 templates). Getting up and sitting up (the owner, 2026-12-12: part of it passed through itself): `planted` in `capy_parts.py` moved the leg joints in a straight line in the template while the hip rode the bending body, so the seated hind foot ran 17 columns back under the haunch and forward again and the sitting-up knee jumped 10 columns between sides. Now each in-between leg keeps its hock or wrist on the graded offset from the hip or shoulder at its graded height (`HOCK_PATH` "line"), the knee or elbow found by IK on the side both ends fold it (when they differ, the side nearer the thigh turned from one end's angle to the other's), the foot's bones turned end to end, bone lengths graded between the ends (`sized_bones`; the seated sole is longer), and `change_shift` moves each sit/stand/lie in-between so the hip moves evenly under the Rust middle placement. The seated throat fill (`SEAT_THROAT`, `throat_points`) is off everywhere (`THROAT_FILL` False in `capy_parts.py`): the owner, 2026-12-12/13, saw it as a block under the jaw, "that's not a throat", first in the sit<->stand and sit<->lie in-betweens (the chest not yet under the jaw, the fill hanging in front of it) and then circled the seated pose's own dark wedge, and picked the seated pose with no fill, the jaw overhanging the chest; do not bring a fill back under the jaw in any colour without asking him (round 18 added it for judges who read the head as perched). `SEAT_THROAT` stays on the pose only as the weight by which the head's jaw shadow (`head_jaw`) fades in the in-betweens in `render`. `dump_panel` writes only steps 2, 4, 6 of a change; `plans/situp_block_sheet.py` builds a before/after sheet from dumps with all 7 steps. `capy_record.py` runs `target/release/terminal-pet` and does not build it: `cargo build --release` first. `pet::parse_breed` ignores case, hyphens, underscores and spaces. To add a pet follow the wiki checklist `Adding-a-pet.md`. Session stats (age, fed/petted/booped, ruffle/drag seconds; memory only) live in `src/stats.rs`; the footer and the `i` card are drawn by `art::frame()` on top of `render()` so the squid golden hash is untouched; per-pet drag words come from `Pet::drag_label`/`drag_verb` (squid hard-coded). Visit layout uses `Pet::stage`/`visit_scale` (the dog's whole pane is the lawn during a visit; `visit_scale` keeps everyone full size while the dog and guests fit across the pane; guests may stand in front of the props, about 3/4 of the dog's height; the dog's feet row `dog_art::ground` is the cat's paw row (3 + 68% of the rows) so dog and cat panes sit level; the seated dog is about 70-81% of the pane height, never shorter than the cat, and is drawn over the props). `src/lib.rs` has `cli()`; bin `terminal-pet` (`--pet`, squid by default). The squid must stay byte-identical (golden test): never touch the squid rng stream from cat or dog code.
The dog sits by default (`draw_sit`, front view) and stands (side-view `Rig`) only for actions; see `DogPose::seated`. Rust is installed via rustup in ~/.cargo (`~/.cargo/bin/cargo`; do not set `CARGO_HOME`, which breaks the registry lookup). Check: `scripts/check.sh` (`cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --check` after clearing `CARGO_HOME` and `CARGO_NET_OFFLINE`). Do not source `~/.cargo/env` before cargo: on this machine it exports `CARGO_HOME=/tmp/agent-eval-work/c13-cache/cargo-home` and `CARGO_NET_OFFLINE=true`, left by an old eval run, and cargo then stops with "no matching package named `crossterm` found"; `~/.cargo/bin` is on PATH already. `cargo test` builds optimized (`[profile.test]` in Cargo.toml). `scripts/check.sh` finishes within 10 s on a warm build and prints its elapsed seconds last. On the shared dev machine add `CARGO_BUILD_JOBS=2` if it is busy; kill any leftover `tmux -L` capture servers and remove dead sockets in `/tmp/tmux-$UID/`.
Try it headlessly: `tmux -L x new-session -d -x 120 -y 40 ./target/release/terminal-pet --pet cat`, then `capture-pane -p`.
Docs live in the GitHub wiki, cloned into gitignored `wiki/` (its own repo: commit and push from inside it, branch `master`; images are in `wiki/images/`). `scripts/ansi2png.py` renders `tmux capture-pane -e -p` to PNG. To test two pets together use a short `XDG_RUNTIME_DIR` (socket paths max ~100 chars). Cats send `Msg::Mouse`, squids send `Msg::Ink`, dogs send `Msg::Bark`, capybaras send `Msg::Splash`; a guest in your tank is reacted to locally (`Guest.startle/splat`) since away pets ignore messages.
```

## Removed source comments

File names and symbols are the ones the comment sat on when it was removed.

### `src/capybara.rs`

**`BROWN:`** (line 46)

```text
round 5 (the round-4 judges: an even dull brown): a reddish chestnut coat (028), its
light tone a grey-pink tan (the greyer muzzle and the cheeks), its dark a red-brown
black (the back, the neck and the shoulders, the crown), the legs near-black; round 6
(the round-5 judges, all three: one flat light orange-tan): darker and redder, less
orange (028's lit flank), the light tone greyer; round 8 (the round-7 judges, all three:
an even rusty orange): a deeper red-brown; round 9 (the round-8 judges, all three: a
saturated red-brown with legs only a little darker; the photos run from reddish brown to
a sandy grey-tan, muted): a muted grey-brown, its back a grey-brown saddle, its light
tone a pale sandy grey (the cheeks, the belly), its dark a near-black grey-brown so the
lower legs stand out sharply from the lighter body; round 10 (the round-9 judges, all
three: a dull greyish tan; they want the standing photo's warm reddish-brown): 028's
flank brown, less saturated than round 8's
round 11 (the round-10 judges, every animation: one flat shade from head to rump; the
standing photo: a dark back, a bright red flank, a near-black belly): a deeper red-brown
and a warm red light tone, so the lit flank shows 028's red over the darker back
round 12 (the round-11 judges, all three: lying and rolled a saturated orange-brown; the
lying photo a greyer tan, 028's shoulder a muted red-brown): a little less saturated
round 16 (the round-15 judges, all three: an orange-brown or orange-red body; they want a
muted reddish-brown to grey-tan): less saturated and a little redder, the light tone less
orange
round 17 (the round-16 judges with the standing photo, all three: a dull, greyish brown
nearly one tone; they want a warm red-brown, richer on the flanks): the same lightness,
redder and more saturated (028's flank: hue 18, saturation 0.68), the light tone warmer
round-13 loop round 12 (4 of the kept set's 5 majors: the photos a pale greyish to golden
tan, the drawing a reddish brown; round 11's golden tan drew no coat fault from any
judge, its paler grey-tan read too pale): a golden tan a little greyer than round 11's
(764834, C48464 before)
```

**`dump_panel`** (line 1596)

```text
The judge panel's frames (`scripts/capy_panel.sh`): `CAPY_PANEL=dir cargo test --lib
capybara::tests::dump_panel` writes `<animation>-<i>.ans`, one 96x22 capture per frame
with only the capybara drawn (snout left), for seated, walk, roll, getting up, lying
down, graze, stretch and wading into the pool.
```

**`dump_panel`** (line 1620)

```text
the eight frames the judges passed: every other one of the 16
```

### `src/capybara_art.rs`

**`GROW:`** (line 66)

```text
How much taller than the seated dog the seated capybara is: the round-12 panel's second
grow (A3: the coat, feet and face faults major in rounds 3-5), as far as the pane holds
it (`capy_h`).
```

**`WADE_DIP:`** (line 438)

```text
Walking in, the whole body goes this share of the way down to soaking, level: the legs
and the belly under the water line, which crosses the lower flank (with the belly just
at the line it looked to stand on top of the water, the round-2 judges; with the front
going down first it tipped nose-first into the water, the round-3 judges).
```

**`new`** (line 1090)

```text
round 9 (the round-8 judges: a second dark mark under the nose): the stretch
keeps its mouth shut
```

**`spike`** (line 1361)

```text
seated: along the back only (round 5: a pin showed at the top of the back's
slope; the ear tip in front of it stays)
```

**`wet_fur`** (line 1493)

```text
Wet fur, `k` (0..1) of the way wet: darker, a dull dark brown (round 7: the round-6
judges, all three, saw the wet coat too red; the round-4 judges wanted it dark with
water), its red going down a little more than its green and blue (round 12: the
round-11 judges, all three, saw it near-black; the swimming photo a grizzled mid-brown
with a reddish tinge: about half as dark).
```

**`muzzle_grey`** (line 1503)

```text
The muzzle's grey, a little darker than fur colour `c` (round 6: the round-5 judges,
all three, wanted the snout greyer than the red-brown coat, as in 028 and the sleeping
photos; round 9: the round-8 judges read a pale pink tip and want it greyer and darker,
not paler; round 14: the round-13 judges, all three, saw the muzzle the head's colour,
so a neutral grey of the fur's own lightness, mixed a little more; round 15: the
round-14 judges read a pale pinkish-grey patch, so mixed less, 0.35); the sprite mixes
it in by how much of a cell is muzzle.
```

**`dull`** (line 1516)

```text
`c` moved `k` of the way to a warm grey of its own lightness (round 8: the round-7
judges, all three, saw one even rusty orange; 028's back is a duller, greyer brown than
its red-brown flank).
```

**`LIE_DRY:`** (line 1525)

```text
How far a lying capybara's coat goes to `sandy` (round 18: the round-17 judges, all
three, in the nap, the roll, lying down and sitting up: a saturated red-brown beside the
sleeping photos' dull grey-tan to sandy coat with a darker grey-brown spine and paler
flanks; the standing photo stays red-brown).
```

**`BACK_DULL:`** (line 1546)

```text
How much greyer than the flank the back's tones are (round 8: 0.3; round 17: 0.38, the
round-16 judges, all three, wanting a darker, greyer saddle over a redder flank).
```

**`BACK_DARK:`** (line 1550)

```text
How far the back's tone is toward the dark (round 17: 0.48; 0.42 before).
```

**`tones`** (line 1553)

```text
The five fur tones of a look, dark to light: shadow, back, flank, belly, highlight
(round 6: the back's tone darker, so the saddle reads against the flank; round 8: the
shadow and the back greyer than the flank, `BACK_DULL`).
```

**`draw_sprite`** (line 1594)

```text
napping: the whole capybara dims a little (round 17: 0.12; the round-16 judges, all
three, read the nap a dark even red-brown beside the pale sleeping photos at 0.3)
```

**`draw_sprite`** (line 1598)

```text
in the water the fur is wet: darker as the body goes in (round 5; round 7 duller)
```

**`draw_sprite`** (line 1600)

```text
lying, the coat is the sleeping photos' dry sandy grey-tan (round 18)
```

**`draw_sprite`** (line 1606)

```text
a capybara's legs are its darkest fur, darker than the ridge: off the seated
sprite, fur of band 0 (the legs, the mouth line) takes this sixth tone (round 6: no
darker than this, or a leg sinks into the dark pane and reads as a thin stick; round
8: the round-7 judges, all three, saw legs nearly the body's colour, so near-black,
the legs drawn thicker to hold their shape; round 11, the round-10 judges, all three:
the lower legs only a little darker than the body, 028's hind leg near-black: 0.8)
```

**`draw_sprite`** (line 1777)

```text
the eye: one tall dark cell (wider on a huge capybara, with a light glint); shut (a dark lid
line) for a blink, a nap, a scratch and a yawn; open in the water (round 5: the round-4
judges read the shut eye of a swimmer as a dash; the swimming photo's eye is open)
```

**`draw_sprite`** (line 1790)

```text
the open eye is a small dark dot 2 sextant pixels square (2s on a capybara s times
as big; a 3-pixel slit read as a dash, the round-3 judges), centred where the eye
pixel falls at sextant resolution so it rides with the head between cells; it
moves down (3 pixels at most) until it lies in fur with fur above it all along, so
a brow stays over it and it never cuts the crown's edge
```

**`draw_sprite`** (line 1799)

```text
(on a small head whose crown edge runs through the eye's cell row, that is the
next row down: the cell over the eye has to be fur too). Upside down on its back
the crown is the head's lower edge, so the eye moves up off it, with fur under it
(round 12: the bigger head's eye fell off the crown and vanished)
```

**`draw_sprite`** (line 1895)

```text
standing, lying or soaking, a shut eye is the lid's thin straight slit, 4 sextant
pixels wide by 1 high, where the open eye's dot was (a lid curving down read as a
smile or a nose, the round-3 judges); it moves down (2 pixels at most) until fur
shows above it all along
```

**`draw_sprite`** (line 1968)

```text
round 14: no shut-mouth line (round 13 drew one; the round-13 judges, all three, read
it as a long slit or an open smile cutting the chin off the muzzle)
```

**`draw_capy_into`** (line 2198)

```text
wading: it walks into the pool, going down level as it goes (`WADE_DIP`: the legs and
belly under the water line, so it never stands on top of the water), then settles
down where it stands, each column of it onto the swimming back line (`WADE_SETTLE`),
so the back comes down from the hump over the hips to the swimming one's low line
curving from the crown into the water, never higher than the head on the way (the
round-4 judges) and landing on the swimming frame. The head stops with its nostril
`SOAK_NOSE` above the water and the neck stretches down after the body.
```

**`draw_capy_into`** (line 2233)

```text
walking in it goes down level as it goes (the legs on the bank go down its
slope out of sight), then each column settles onto the swimming line, easing
in, the hindquarters ahead of the chest (so the settling body never lies out
past the pool's end over the bank); round 18 (the round-17 judges, all three:
half way in, a short tall head standing well out of the water): faster, so the
head is nearly down to the swimming one's height half way through the settle
```

### `src/dog.rs`

**`yard_props_scale_with_the_seated_dog_and_never_touch_it`** (line 1855)

```text
R1: the house never overlaps the seated dog
```

**`yard_props_scale_with_the_seated_dog_and_never_touch_it`** (line 1857)

```text
R3: crown top above the head, crown clear of the dog and the house
```

### `scripts/capy_frames.py`

**`(file)`** (line 2)

```text
Terminal frames to pictures: capy_frames.py (run with plans/r8/venv/bin/python -I).

  capy_frames.py frame IN.ansi OUT.png [CODE]
      one frame, cropped to the animal on the terminal background, each sextant pixel
      6 x 8 px (a cell is 12 x 24 px, the 1:2 of a terminal cell), with CODE (a 4-letter
      check code) in a corner
  capy_frames.py strip OUT.png TITLE [--code CODE] [--cols N] [--prefix P] IN1.ansi ...
      the frames of one animation side by side at one scale, each labelled P1, P2, ...
      under it, cropped to the union of their boxes so the animal does not jump between
      frames

The input is what `tmux capture-pane -e -p` prints (or the capybara dump test writes):
truecolor SGR, block and sextant glyphs, 96 x 22 cells. An input ending in .png is a
picture already cropped to the animal (the round-9 GIF frames scripts/capy_r9cut.py cuts):
it is used as it is, centred on the terminal background when the frames differ in size.
```

### `scripts/capy_lying.py`

**`(file)`** (line 2)

```text
Edit the lying template (TPL="3, 3, 0" in the environment edits the soaking one) (key (2, 2, 0, ...)) of src/capybara_frames.rs in place.

    capy_lying.py OP [args]     OP: shorten K | tall_head C0 C1 DROP | raise_nose ...
Each round of the round-9 lying loop is one call, committed before the judge runs.
```

### `scripts/capy_panel.py`

**`STEP_TIMEOUT`** (line 83)

```text
seconds a judge may take for one reply
```

**`REJECTED`** (line 85)

```text
the two sets the owner rejected, judged before any round counts
```

**`ANIMS`** (line 88)

```text
every animation in judging order, with its frame count, frames per strip row, what it
shows, and which photos go beside it (R10: the sitting sheet for the three sitting ones)
```

**`SYNONYMS`** (line 109)

```text
words a judge may use for a part, read as that part
```

**`judge`** (line 516)

```text
R11: the order shuffled per judge
```

**`second_pass`** (line 534)

```text
no claim's place says which judge made it
```

**`import_old`** (line 873)

```text
round 21's changes were tried too, though that round was never judged by the old panel
```

**`(file)`** (line 2)

```text
The round-13 capybara worker/judge loop (run capy_panel.sh): judge, score, keep or reset.

    capy_panel.sh --calibrate          judge the two sets the owner rejected (round 11's last
                                       frames and the round-9 GIF frames) with the whole
                                       pipeline and log the result; every judge must FAIL both
    capy_panel.sh --import             rounds 1-20 of the round-12 panel into results.tsv
                                       (status old-prompt, parameters diffed from git)
    capy_panel.sh --baseline           round 1's first step: score the kept best (HEAD)
    capy_panel.sh --history [ANIM]     the 20 best rows and every row for an animation
    capy_panel.sh --cand K "<fault>" "<change>"
                                       the working tree is candidate K (1-3) of this round:
                                       check its parameters against the table, commit it on
                                       branch r13/r<N>-c<K>, capture its
                                       frames, and return to the kept best
    capy_panel.sh --judge-round        judge this round's candidates, write their rows, keep
                                       the lowest score if it beats the kept best, else reset
    capy_panel.sh --status             the kept best, the round, the time left of the 8 hours
    capy_panel.sh --rejudge            one more draw of judges on the baseline's frames and the
                                       kept best's; rows in plans/r13/rejudge.tsv, nothing kept
    capy_panel.sh --no-judge           capture and build pictures only, into plans/r13/preview/

A judged set's score is its count of confirmed majors over three judges and all animations.
Each judge is one fresh `claude -p` conversation (at most two at once), run in a neutral
folder (~/.cache/judge-panel/j<k>) so no project file, commit message or path says what the
animal is or that a set is new; the prompt is scripts/capy_panel_prompt.txt:
  1. blind: one walk frame alone with a 4-letter code; the reply is CODES= and ANIMAL=,
  2. each animation's frames (one coded strip) beside uncaptioned photos (photo 028 and
     Muybridge Plate 746 standing, kilby and sleeping lying, the sitting photo for seated,
     getup and situp, photo 055 for wading); the reply is CODES=, OVERALL=<one sentence> and
     zero or more FAULT=<photos show> | <drawing shows> | <part> | <major|minor> | <1-5>,
  3. rank: the strips again in a shuffled order; the reply is RANK=<codes, worst first>.
Then one second-pass conversation per set (scripts/capy_panel_filter.txt) sees every major
beside its frames and photos and answers CONFIRM or REJECT; a major counts when confirmed.
A reply the script cannot read is asked for again once in the same conversation; a second
bad reply, or a run that dies twice, is an ERROR (status crash).

PASS: all three judges name the animal blind and no confirmed major is left. A candidate is
kept (main fast-forwarded to it) when it has the round's lowest score, that score is below
the kept best's and all three judges name the animal; otherwise git stays on the kept
best (the posture-failure column is kept for old rows and is 0 for new ones). The round's target is the animation most judges rank worst among those with a confirmed
major. Rounds run only after a calibration of the same two prompts (plans/r13/calibrated.json).
```

**`pictures`** (line 281)

```text
Judge pictures: [(animation or None, coded picture, code)], the blind frame first.
```

**`parse_anim`** (line 345)

```text
OVERALL plus zero or more faults (R6: none is a valid reply). A FAULT line with its
    five fields but an empty photo or drawing half is left out and counted (R7).
```

**`judge`** (line 499)

```text
Judge j: the blind step, every animation, then the ranking.
```

**`second_pass`** (line 526)

```text
R8: one conversation sees every major of the set beside its frames and photos and
    answers CONFIRM or REJECT; sets `confirmed` on each major fault. Returns its record.
```

**`mark`** (line 571)

```text
One judge's verdict: PASS when it named the animal and none of its majors stands.
```

**`target_of`** (line 586)

```text
R11: the animation most judges rank worst among those with a confirmed major; ties go
    to the higher score, then to the worse mean rank.
```

**`agreement`** (line 602)

```text
R13: confirmed majors grouped by (animation, part): [(animation, part, judges, texts)],
    those two or more judges named first.
```

**`judge_sets`** (line 615)

```text
Three fresh judges and one second pass on each set [(frames, out folder, seed)], all
    from one pool of AT_ONCE. Returns one result dict per set and writes each result.json.
```

**`summary`** (line 657)

```text
One judge on one log line: verdict, blind answer, confirmed/claimed majors per
    animation, and the animation it ranked worst.
```

**`print_faults`** (line 713)

```text
The overall sentences and the confirmed majors, those of two or more judges first.
```

**`faults_rows`** (line 726)

```text
R13: every confirmed major group into faults.tsv, single-judge ones included.
```

**`near`** (line 815)

```text
R5: two values within 5% of each other, number by number.
```

**`tried`** (line 832)

```text
R5: the candidate's parameters that land within 5% of a value a discard or
    old-prompt row already tried: [(name, value, row, its value)].
```

**`import_old`** (line 845)

```text
R4: rounds 1-20 of the round-12 panel as old-prompt rows (score = its claimed majors,
    there being no second pass then), parameters diffed between the rounds' commits.
```

**`history`** (line 882)

```text
R5: the 20 best rows (best last, as OPRO shows them) and every row for the target.
```

**`baseline`** (line 946)

```text
Round 1's first step (R1): the kept best is scored by the new pipeline.
```

**`rejudge`** (line 1084)

```text
One more draw of three judges and a second pass on the baseline's frames and on the
    kept best's, for the report's question of how far a score moves between draws. Rows go to
    plans/r13/rejudge.tsv and lines to plans/r13/rejudge/LOG.md; results.tsv, JUDGE_LOG.md,
    faults.tsv and state.json are not touched, so a draw here keeps or discards nothing.
```

### `scripts/capy_parts.py`

**`SEAT_TOP`** (line 37)

```text
round 4 (A3: the coat and the face major three rounds running, the animal grows 20%): the
seated capybara sits lower (the round-3 judges: a deep barrel only gently raised at the
front), so the seated grid is the world's bottom TH_OUT rows; the pet scales the seated
grid to the seated dog's height, so every frame is TH / TH_OUT bigger on screen
```

**`HEAD_K`** (line 50)

```text
------------------------------------------------------------------ the head
Standing (template pixels, facing left), traced off Giles Laurent's 028 photo at the
pet's size with Muybridge Plate 746 for the carriage: a deep box a little longer than
deep, carried about 15 degrees nose-down, so its top line and the jaw's lower line both
slope down to the nose and the chin is the lowest point. The top runs nearly straight
from the crown down to a rounded corner over the nose; the front is a tall, blunt muzzle
with the nostril on its upper half; the upper lip curves back under it to the mouth and
the chin is a small bump set back under it; the jaw's lower line rises only a little back
to its angle under the ear, where the throat begins, so the head is deepest at the back
(the round-2 judges: a shallow slab tapering to a narrow chin; the top a gentle arch). The eye is a small slit high on the head
about half way back, the ear a small rounded flap on the crown, its back edge on the neck.
Round 4 (the round-3 judges: a long thin low wedge a quarter of the body's depth, the eye
far forward, a spike for an ear): a box as deep as it is long behind the muzzle, about
0.6 of the barrel's depth, the crown level with the neck's top, the front a tall blunt
square muzzle the whole depth of the face, the jaw's lower line level back to its angle;
the eye small and high, near the ear; the ear a round leaf on the back of the crown.
Round 5 (the round-4 judges, all three: a level flat-topped box with the nose straight
forward, a step behind the ear and a notch under the jaw): photo 028's head traced at the
pet's size and scaled up by HEAD_K about the nose tip (a large head, about half the
barrel's depth): a rounded box carried nose-down, the forehead sloping from the ear down
to a deep blunt muzzle, the nose tip the front-most point a little below mid-depth, the
lips and chin curving back under it and the jaw's lower line rising back to its angle
under the ear, where the throat begins; the crown level with the neck's top behind it.
The jaw's lower line kept full back to its angle (the trace's rise under the cheek, tipped
nose-down, left a notch between the chin and the throat). Round 5: the crown behind the
ear slopes down to the nape, so the ear stands alone on top of the nose-down head (level,
the skull behind it read as a second bump or a flat cap).
Round 6 (the round-5 judges, all three: a small rounded wedge tapering to a pointed snout
with the nose at mid-height, the top sloping steeply, merged into the body with no neck):
drawn at the pet's size in the standing world (HEAD_K 1, no tilt) on photo 028's trace: a
long box, its top line nearly flat (about 15 degrees) from the crown down to a rounded
corner over the nose, the front a tall, blunt, nearly upright face with the nostril at
its top corner, a deep chin and a long level jaw back to a rounded angle under the ear,
where the throat steps up and runs down into the chest (028: the jaw well above the
brisket, the neck's underside a diagonal behind it). The back of the skull reaches well
into the neck, so a turned or pushed head stays joined to it.
Round 7 (the round-6 judges, all three: small and shallow, tapering to a rounded point;
they want a large deep box with a tall blunt square muzzle and a level jaw ending in a
corner): the trace scaled up 12% about the nose, its front upright over nearly half the
face's depth with tight corners, the jaw's lower line level back to a squarer angle.
Round 12 (the round-11 judges, all three, every animation: the head small and shallow, a
box about a third of the body's depth, the throat a long diagonal from the chin to the
forelegs; they want a large deep head, a tall blunt block nearly as deep as the front of
the body, with a heavy jaw and cheek and the throat dropping almost straight behind it,
as Plate 746's and the lying photos' heads, deeper for the body than 028's): the trace
scaled 1.3 about the nose (it grows back into the neck, so the animal keeps its length),
the jaw and the cheek 2.6 px deeper, deepest under the eye and rounding up into the throat
round 14 (the round-13 judges, all three: a short low wedge whose top runs into the back;
overlaid on 028 at 1.15 nose-down the chin hung 8 px under the photo's and the nose top
4 px low): 1.08, held at the trace's angle so it overlays 028's head
round 15 (the round-14 judges, all three, every animation: a short rounded lump with a
bulb snout, its top flush with the neck; they want a large, long, deep box with a tall
flat blunt muzzle, about a third of the body's length, nose-down and clearly set apart):
1.22, the top line from the eye forward raised so the muzzle is nearly as deep as the
cheek, the front upright with tight corners
```

**`HEAD_K`** (line 105)

```text
round 14: 1.12 (the round-13 judges, all three: small; 028: 1.0); round 13: 1.15 (the round-12 judges read the 1.3 head as merged into the body,
```

**`HEAD_028`** (line 106)

```text
not small: overlaid on 028 it overran the photo's crown and jaw)
round 13 (the round-12 judges, all three, every animation: no neck, the chin line running
straight back into the chest; the head merged into the body): the jaw rises from the chin
to the throat as 028's, so a throat shows under the jaw's back
round 16 (the round-15 judges: a long level head with a rounded snout and a shallow jaw,
the throat stepping in under it; they want a deep box with a tall square front and a deep
jaw running smoothly into the chest): the front's corners tighter and the jaw level and
about 1-3 px deeper back to the throat
round 17 (the round-16 judges, all three: the head's top runs straight into the back with
the ear a notch inside the outline and no dip behind it; overlaid on the standing photo the
head sat about 9 px low, its chin at the belly line): the back of the skull rounded down
behind the ear, so with the head raised (`HEAD_DROP`) the ear stands clear over a dip
```

**`NOSE_028`** (line 125)

```text
round 19 (the round-18 judges, all three, every standing animation: a deep level box with
a flat top and an upright front, its jaw down at the chest line, so no neck shows; they
want the top sloping to a blunt rounded muzzle and the jaw well above the chest; overlaid
on 028 the jaw hung about 6 px low with a 15 px upright front against the photo's 9): the
jaw about 2.5 trace units higher and both front corners rounded as 028's
round 20 (the round-19 judges, all three: a rounded dome tapering to a soft point like a
hamster's; they want a flat top and a tall blunt upright square muzzle): the front upright
again with tight corners, the jaw kept at round 19's height
round 11 (the round-10 judges, all three: a narrow head tapering to a small rounded snout,
the chin cut back and a notch under the jaw; they want a deep box with a tall, blunt,
nearly upright muzzle, a full chin reaching nearly as far forward as the nose and the jaw
running straight back into a deep throat): the front upright with tight corners, the chin
full and forward, the jaw's lower line level back to the throat (no notch)
round 10 (the round-9 judges, all three: a shallow wedge running into the throat with no
jaw or chin; overlaid on 028's outline the jaw hung 3-7 px low and deepened backward): the
jaw as 028's, lowest at a heavy chin under the eye's front and rising to its angle, so the
head is a box about as deep at the muzzle as at the cheek with the throat notched in
behind the jaw; the snout's front rounded
round 9 (the round-8 judges, all three: the chin as low as the belly, no throat): the
jaw rises from the chin toward its angle as in 028, halfway back from round 7's level
jaw, so the throat shows under the jaw's back
```

**`EAR_STAND`** (line 166)

```text
a small round ear set at the very back of the crown, barely above the outline
round 6 (the round-5 judges: a tall thin post): a small rounded cup wider than it is
tall, low at the back of the crown, barely above the outline
round 7 (the round-6 judges: a tiny point lying down, a spike seated): a rounded cup
about as tall as it is wide above the crown, as in the photos
```

**`EAR_STAND`** (line 171)

```text
round 8 (the round-7 judges: a pointed peak or
```

**`EYE_STAND`** (line 172)

```text
a tall block): wider than it is tall, a rounded cup; round 10 (overlaid on 028: twice the
photo's width and 7 px behind it): a small round cup at the crown's front, rising about 4
px over it; round 11: 0.7 px higher, so it still rises two sextant rows over the crown of
the less nose-up seated head (`HEAD_STAND_A` 0.05); round 12 (the round-11 judges, all
three: seated a thin spike, lying a smudge): 4.0 by 3.4, round 10's 028 match grown
with the head (`HEAD_K` 1.12 to 1.3), 1 px higher so it still rises two sextant rows
round 13 (the round-12 judges, all three: a tall thin spike or tab far behind the eye;
they want it small and round, close to the skull, just behind and above the eye): 1.5 px
further forward, its top about 3 px (two sextant rows) over the crown, 4.2 by 3.0
round 14 (the round-13 judges, all three: a tiny flat bump far back on the head; they
want a distinct rounded flap just behind the eye): where it was (further forward put it
within a cell of the eye at 60x20), narrower and 0.3 px taller, 3.8 by 3.3
round 15: 0.6 px higher and 0.7 px further back, so it still rises two sextant rows over
the boxier head's raised forehead (`HEAD_028`'s top line from the eye forward) and stays
a cell behind the eye at 60x20 (the seated-head test)
round 7 (the round-6 judges: low and forward, close behind the nose): just under the top
line, about two thirds of the way back to the ear
```

**`EYE_STAND`** (line 189)

```text
round 20 (the round-19 judges, all three: the eye forward, a third of the way back; they want it far back by the ear): 1.3 further back (any more and the seated-head test finds it within a cell of the ear at 60x20);  # round 18 (the round-17 judges: the eye on the top outline; they want it about a third of the way down): 1.6 lower; round 13 (the round-12 judges: on the top edge of the head;
```

**`NOSTRIL_STAND`** (line 190)

```text
they want it high but inside the outline): 1.7 px lower, 0.8 further back; round 12 (the round-11 judges: low and toward the middle;
they want it high, about 0.6 of the way from the nose to the ear, as 028's): forward  # round 8 (the round-7 judges: close to the ear, on the flat
top): about 0.6 of the way from the nose to the ear, under the brow
```

**`NOSTRIL_STAND`** (line 193)

```text
round 18 (the round-17 judges: a dot at the top front corner; they want it on the flat front, a quarter to half way down): 3.2 lower; at the top front corner of the blunt muzzle (round 6;
```

**`EAR_AT_STAND`** (line 194)

```text
round 12, the round-11 judges: halfway down the front; they want it near the top;
round 13, the round-12 judges again: mid-height on the front): 1.3 px higher
```

**`EAR_N`** (line 199)

```text
the ear's superellipse power: a round leaf (round 12: 2.0's top was one pixel,
```

**`HEAD_STAND_A`** (line 200)

```text
a pin on the seated crown; 3.0 a rounded cup with a top three pixels wide)
Home (the seated frame) is the head turned back up by HEAD_STAND_A about its pivot; round
5 (the round-4 judges: the seated head level, the nose straight forward) turns it a further
0.2 nose-down instead, so the sitting head looks down past its chest like photo 028's.
Round 8 (the round-7 judges, all three: the seated head short, rounded and set high; they
want a long flat-topped block held level): turned 0.15 nose-up from the trace, its top
line level as in the sitting photo (Commons "Capybara Sitting Sideways").
Every pose's head_a is relative to it (HEAD_STAND_A + the turn from the traced head).
```

**`HEAD_STAND_A`** (line 208)

```text
round 11 (the round-10 judges: the seated head a level plank jutting over
```

**`HEAD_WALK_A`** (line 211)

```text
standing and walking, the head turned this much further nose-down than traced (round 8:
the round-7 judges, all three: the nose straight forward; they want the muzzle below the
eye line, as in 028 and Plate 746)
round 15 (the round-14 judges, all three: held level, its top in line with the shoulders;
they want it carried lower than the back, nose-down): 0.09, between round 13's drooping
0.16 and round 14's level 0.03, the head hung 3 px (`HEAD_DROP`)
```

**`HEAD_WALK_A`** (line 217)

```text
round 20 (the round-19 judges: held level; they want it nose-down): 0.2; round 17: 0.14 with the head raised; round 16 (the round-15 judges: level, the muzzle level with the eye; they want the face nearly upright): 0.17; round 14 (the round-13 judges, all three: low, drooping below
```

**`_home`** (line 218)

```text
the chest line; 028 and Plate 746: carried forward, nearly level): about the trace's angle
round 13 (the round-12 judges, all three: held level at the
shoulders' height; they want it tilted down, the nose lower than the ears, 028)
round 9 (the round-8 judges, all three: at +0.20 the top sloped down to a drooping snout
with the chin at the belly; they want the flat top nearly level, a square blunt front,
the chin well above the belly): 028's own angle, the top sloping about 16 degrees
```

**`BARREL_TOP`** (line 273)

```text
a thick neck as deep as the head, its top level from the crown to the shoulders (028);
the back rises from there to its peak over the loins and drops in a long round rump with
no tail into the thigh; the throat runs from under the jaw down into a deep chest, the
belly sags lowest in the middle and rises a little into the flank in front of the thigh
(028 traced at the pet's size, Plate 746)
Round 4 (the round-3 judges: the chest cut away in a long diagonal from the chin, a high
belly, the rump bulging past the hind legs): the throat drops from the jaw's angle into a
deep chest, the belly runs low and nearly level from the elbows to the stifle, the back
rises evenly from the ears to its peak over the loins and the rump drops off steeply.
Round 6 (the round-5 judges: a long low body with no neck; the rump a vertical wall): 028's
top line, the neck level with the crown back to the shoulders, then rising to the peak
over the loins and falling in a long round rump that sweeps down into the thigh.
round 13 (the round-12 judges: the rump a lobe past the hind legs with an upright rear):
a fuller rump rounding down into the hind leg
```

**`BARREL_BOT`** (line 293)

```text
Round 5 (the round-4 judges: a notch under the jaw, short stub legs, a level belly): a
thick throat as deep as the chin under the whole jaw, curving down into the chest with no
notch; the belly a little higher, sagging lowest between the legs, so the legs show from
the elbow and the knee down.
Round 6 (the round-5 judges: no neck, the throat merged into the chest; the belly a flat
high line): 028's throat, a little above the jaw behind its angle and running down in a
diagonal to the brisket in front of the forelegs; the belly sagging lowest mid-body.
round 13 (the round-12 judges: the belly high, flat and rising to the hind legs): sagging
lowest behind the forelegs as 028's
round 14 (the round-13 judges, all three: the belly hanging nearly to the knees, the legs
a third of the body's depth; they want about half; overlaid on 028 the belly hung 5 px
under the photo's mid-body): up to 5 px higher mid-body, the waist less tucked
round 16 (the round-15 judges, all three: no neck, the throat stepping in under the jaw;
they want a short neck as deep as the head, the jaw running smoothly into the chest): the
throat 1-2 px lower, down to the jaw's back
```

**`(file)`** (line 313)

```text
round 9 (the round-8 judges, all three: a flat high belly; they want it sagging lowest
```

**`WIDE`** (line 314)

```text
just behind the forelegs, 028): about 2.5 px lower from the elbows to mid-body  # round 6: the belly sags 3-4 px lower mid-body (the round-5 judges: a flat, high belly);
round 8 (the round-7 judges, all three: the legs a quarter of the height with the belly
hanging low between them, the forelegs a third of the way back behind a long empty
throat): the belly level about 4 px higher, so the legs are about a third of the height
(028: 36%), and the throat running down in one diagonal from the jaw into a deep chest
right over the forelegs
round 10 (the round-9 judges: the throat a straight line from the jaw into the chest;
overlaid on 028 it hung 4-7 px low): 028's throat, rising under the jaw's angle and
curving down into the chest in front of the forelegs
round 12 (the round-11 judges, all three: the belly high and flat; they want it hanging
lower between the legs, 028): up to 1.8 px lower mid-body, the ends unchanged
```

**`WIDE_K`** (line 326)

```text
round 16 (the round-15 judges, all three: on its side the body a flat slab of even
thickness with square ends, the neck as wide as the body, so head, neck and body make one
straight tube; they want a broad rounded body with a belly bulge and a neck narrowing
behind the jaw): the half-width graded along the body, narrow at the neck, broadest at
the belly (only the rolled body shows its width)
round 18 (the round-17 judges, all three: on its side and back a peanut, pinched at the
neck between a front lobe and a rear lobe; they want one even barrel with no waist): the
neck nearly as wide as the chest (0.62 and 0.72 before), the belly less broad (1.12)
```

**`FACE_BAND`** (line 387)

```text
round 19 (the round-18 judges J1, J2: a pale grey-tan face; they want the body's colour,
only the muzzle greyer): 4.85 and 0.4 before
```

**`FACE_BAND`** (line 389)

```text
round 20 (the round-19 judges, all three: still a pale greyish-tan head): 4.3 and 0.1, the cheek 0.15
```

**`head_shade`** (line 399)

```text
round 10 (the round-9 judges: a pale grey strip at the muzzle's tip): the muzzle the
head's own brown; the head a little paler than the dark neck behind it (028)
round 11 (the round-10 judges, all three: the face and the cheek paler than the
body): the head the flank's own shade, a little darker
round 11: between the dark back and the bright flank, as 028's head is; round 12: the
flank's own shade (the flank's light band gone)
round 14 (the round-13 judges, all three: the head merged into the body; 028: the face
paler than the dark neck): 4.85
```

**`head_shade`** (line 408)

```text
round 13 (the round-12 judges, all three: one even brown with no face; they want the
muzzle and the cheeks paler and greyer, 028): paler from the nose back past the eye,
fading out by the ear, the cheek under the eye too
round 14 (the round-13 judges, all three: a greyer, paler muzzle; 028's muzzle
87674F against an 6F4C33 cheek): 1.2 bands paler at the nose
round 15 (the round-14 judges, J1 in seven animations, J2: a pale pinkish-grey patch
over the front third; they want the muzzle the head's brown, only a little greyer):
0.4 bands paler at the nose
```

**`head_shade`** (line 418)

```text
round 7 (the round-6 judges: the head read as only its pale front, the back's dark
band running over the crown): the crown the head's own brown in front of the ear,
the back's darker top starting behind it, where the neck takes over
```

**`head_jaw`** (line 430)

```text
round 13 (028: a dark shadow under the jaw sets the head off the throat): 1.1 bands
```

**`head_raster`** (line 445)

```text
round 12: room for the 1.3 head
```

**`head_raster`** (line 465)

```text
the ear, a dark brown cup (the pet darkens the fold inside it; round 8:
```

**`head_raster`** (line 466)

```text
the round-7 judges want it darker than the head; round 12: 2.6 with the fold read
as a dark post seated and a smudge lying to all three round-11 judges)
```

**`(file)`** (line 477)

```text
round 12: both 1.16 wider with the 1.3 head  # the ears' offset to either side, their half thickness
```

**`FORE_R`** (line 562)

```text
------------------------------------------------------------------ legs
Joint radii (pixels): fore = shoulder, elbow, wrist, toe; hind = hip, knee, hock, ball, toe.
028's widths: the forearm about 10 px across at the elbow and 6 at the wrist, the hind
thigh a big mass that is part of the rump down to the knee, the shank about 12 px at the
knee and 8 at the hock; round 6 (the round-5 judges: thin even sticks, tiny nub feet):
the forearm wider at the elbow, the feet long and broad.
round 8 (the round-7 judges, all three: thin sticks with narrow tops, feet long pointed
paddles or slivers): the upper arm and the elbow thick where they leave the chest, the
forearm and the shank thick down to the wrist and the hock, the feet short, broad and
blunt (the toe as wide as the wrist, the foot wider than the leg over it)
round 9 (the round-8 judges, all three: even-width posts with no joints, feet round blobs
as wide as the leg): thick at the elbow and the knee, tapering to slim wrists and hocks,
the feet a little wider than the wrist and longer than tall
round 10 (the round-9 judges, all three: short stubby blocks blurring into the body; they
want longer, slimmer legs with an elbow and a hock; 028 at the pet's size: the forearm
about 7 px wide under the elbow, the hind shank 14 px under the stifle and 6 px at the
hock): slimmer below the elbow and the stifle, toward 028's
round 11 (the round-10 judges, all three: thin straight posts and struts; they want short,
thick, sturdy legs, a heavy thigh and broad feet): thicker all the way down
round 12 (the round-11 judges, all three: thin legs, the hind pair one lump): thicker
below the elbow and the stifle, the feet broader
```

**`FORE_R`** (line 583)

```text
round 20 (the round-19 judges, all three: thin straight posts): thicker;  # round 18 (the round-17 judges: thin stubs; they want a heavy forearm): the forearm and the wrist thicker; round 17 (the round-16 judges: the feet small round blobs; they want them long and flat): the paw 2.8 thick (3.6 before), FORE_TOE 5; round 13: slimmer below the elbow (the round-12 judges: stubs)
```

**`HIND_R`** (line 584)

```text
round 20: thicker below the hip;  # round 18 (the round-17 judges, all three: the rump a ball bulging behind the hind legs; the hip's 13.5 stood 7 px past the rump's end): the hip 10.5; round 17: the sole and toes flatter (3.6, 3.3 before)
```

**`SHOULDER`** (line 587)

```text
standing, world: in the chest, behind the throat (round 8: the
```

**`HIP`** (line 588)

```text
round-7 judges, all three: the forelegs a third of the way back; 028 and Plate 746 put
them just behind the head, under the chest)
```

**`HIP`** (line 590)

```text
round 16 (the round-15 judges: the rump bulging behind inset hind legs): 3 px further back; round 13: further back so the rump rounds into the hind leg; round 9 (the round-8 judges, all three: the rump a ball sticking out
```

**`HIND_META`** (line 595)

```text
round 14 (the round-13 judges, all three: long flat dark paddles sticking
```

**`HIND_TOE`** (line 596)

```text
forward; 028: the hock well up, the foot slanting down to short toes): 8.5; round 9: 10, a long narrow sole (the round-8 judges: round blobs; the lying photo's long hind foot); hock to the ball (round 8: short, the round-7 judges) (round 4: the round-3 judges saw long flat slabs; round
6: the round-5 judges saw nubs and want the long plantigrade hind foot)
```

**`HIND_TOE`** (line 598)

```text
the ball to the toes' middle (round 17: 4.5, the round-16 judges reading small round blobs; round 14: 3.0; 3.8 before)
```

**`HOCK_UP`** (line 599)

```text
the standing hock's height over the ground (round 14, 028: about 10.7; 6.8 before)
```

**`THIGH_BANDS`** (line 601)

```text
round 19 (the round-18 judges, all three, nearly every animation: a lighter orange patch
on the rump and the haunch; they want it the body's colour or darker): (4.8, 4.2) before
```

**`HEAD_DROP`** (line 605)

```text
standing, the head hangs this much lower than traced and the neck's top slopes down to it
from the shoulders (028, Plate 746: a thick neck sloping down, the head below the back;
the round-2 judges: no neck, the head stuck straight out at the back's height); the slope
runs from just behind the head to NECK_SLOPE_TO along the spine
```

**`HEAD_DROP`** (line 609)

```text
round 18 (the round-17 judges, all three: the head held high and upright on a thin neck behind a deep notch; they want it low and forward, its top level with the shoulders, 028 overlaid): 2; round 17 (the round-16 judges, all three: no neck, the chin at the belly line and the ear a notch inside the outline; the standing photo's crown 9 px higher): -5, the head raised over the chest; round 16 (the round-15 judges: the head held high, its top in line with the back): 4; round 15 (the round-14 judges: the top flush with the neck): 3; round 14 (the round-13 judges: low): 1; round 13 (the round-12 judges: the head at the shoulders' height): 3; round 9 (the round-8 judges: the chin at the belly line): 1; round 8 (the round-7 judges, all three: the head held high, level with
```

**`NECK_SLOPE_TO`** (line 610)

```text
the shoulders): 4.5 px lower, the neck's top sloping down to it; round 6: 0
```

**`NECK_SCRUFF`** (line 612)

```text
round 10 (the round-9 judges, all three: the head's top runs straight up into the back
with no step; overlaid on 028 the neck's top was 1-2 px high behind the ear): the neck's
top lowered 3 px behind the head and rising back to the shoulders by NECK_SLOPE_TO, so it
runs nearly level from the crown to mid-neck before the back rises (028); the head itself
hangs only HEAD_DROP
```

**`NECK_SCRUFF`** (line 617)

```text
round 18 (the round-17 judges, all three: a deep notch behind the ear; at most a shallow dip): 3; round 17 (the round-16 judges, all three: no dip behind the ear): 8, the nape low behind the raised head and rising into the back; round 16 (the round-15 judges, all three: the outline steps up behind the ear; they want one smooth line from the nape to the back): 0; round 15 (the round-14 judges: no step where the head meets the neck): 4
```

**`bands`** (line 655)

```text
round 4 (the round-3 judges: legs barely darker than the body): the lower legs
and the feet nearly black, the far ones darker still
round 5 (the round-4 judges: jointless black stubs): the forearm and the shank in
the coat at the elbow and the knee, darkening down to near-black wrists, hocks
and feet (028)
round 6 (the round-5 judges: near-black lower legs with a sharp change): the
thigh and the upper arm in the coat, the shank black from the knee and the
forearm darkening fast to black wrists and feet
round 7 (the round-6 judges, all three: still no sharp change): the forearm dark
from the elbow, the shank from the knee
round 8 (the round-7 judges, all three: the legs nearly the body's red-brown, dark
only at the bottom): near-black from the belly line (the elbow, the knee) down to
the feet; the far pair a shade lighter than the near so all four read apart
round 9 (the round-8 judges: the legs mid-brown (J2), an abrupt band (J3)): the
thigh's coat runs down to the knee and darkens along the upper shank and forearm
to near-black wrists, hocks and feet
round 10 (the round-9 judges, all three: the legs blur into the body, dark only
at the bottom): the forearm and the shank dark from the belly line down
round 11 (the round-10 judges: the lower legs darken faintly and gradually; they
want near-black lower legs and feet with a sharp change): the thigh and the upper
arm in the coat to the knee and the elbow, black below
```

**`bands`** (line 677)

```text
round 14 (the round-13 judges, all three: the lower legs only a shade darker;
they want them close to black): black from the knee and the elbow
```

**`bands`** (line 682)

```text
round 13 (the round-12 judges: four equal dark stubs): the far pair a dark brown,
not near-black, so the near legs stand out in front of them
round 15 (the round-14 judges J1, J3: the lower legs mid-brown, close to the body's
colour; the standing photo: all four lower legs near-black): the far pair black
below the elbow and the knee too, a shade off the near pair's
```

**`__init__`** (line 720)

```text
... this far into it (round 18: the jaw pressed into the ground, out of sight)
```

**`BARREL_FUR`** (line 907)

```text
the barrel's fur by where on the tube it is (0 on the ridge .. pi on the belly): round 4
(the round-3 judges: a light stripe along the middle of the flank with a dark band under
it, a dull grey-brown) a darker saddle along the back shading evenly down the flank to a
little paler belly, with no band anywhere
round 5 (the round-4 judges: a lighter band along the lower flank): the flank's tone held
down to the belly, which is no paler than the flank
round 6 (the round-5 judges, all three: one flat orange-tan): 028's dark greyish back
over the top quarter of the side, the red-brown flank, the lower flank a little darker
(no darker: a dark belly on the dark pane read as a high belly, round 3)
round 8 (the round-7 judges, all three: one even rusty orange with a thin darker band on
the back): the duller saddle (`BACK_DULL`) a little darker and reaching further down
round 10 (the round-9 judges, all three, every animation: a hard-edged dark stripe along
the back over a paler band; they want one even brown, only a little darker on the back
with soft edges): the saddle a third as dark, darkening evenly by height on the side
(4.7 - 1.3 cos^1.5 of the angle from the ridge), the lower flank barely darker
round 11 (the round-10 judges, all three: one flat tan-brown all over; 028 at the pet's
size: the back 5F4430 over a 76503E flank): the back a broad darker saddle, darkening
evenly from the mid-flank up (4.65 - 2.0 cos^1.5 of the angle from the ridge), no edge
round 11 (the round-10 judges, every animation: one flat shade from head to rump; 028 at
the pet's size, mid-body from the top: a 533A2B back, a 784E37 flank, the lower flank its
palest and reddest 895037, then the belly in shadow; the standing photo itself: a 6E4936
back, a 96563B flank, a 653724 lower flank, a 3D1E08 belly): a dark back shading into a
bright red flank (the warm `LIGHT`) below the middle, darker again under it, every step
soft
round 12 (the round-11 judges: a lighter orange band along the middle of the flank with a
darker back and belly; they want an even reddish brown over the whole body, darker only
on the lower legs): the round-10 spread on the deeper red-brown, the back a little darker
and softly, the flank and the belly one shade
round 13 (the round-12 judges, all three: one flat mid-brown; they want it darker along
the back, paler on the sides, the chest and the belly): about halfway back to round 11's
spread, but darkest on the ridge and paler all the way down, so there is no band
round 14 (the round-13 judges, all three: one even orange-brown with the belly paler;
they want the back and the rump darker and the belly no paler; 028: a dark back, a red
flank, the lower flank and the belly dark again): darkest on the ridge, brightest just
below the middle of the flank, a shade darker again underneath, graded with no edge
(the band at angle T shows at (1 - cos T) / 2 of the depth from the top, so the ridge's
dark under 0.8 was only the top sixth on screen): the back's darker, greyer band over the
top quarter of the depth, shading into an even red-brown flank by the middle, the belly a
shade darker
round 16 (the round-15 judges: a sharp dark saddle band over the flank; they want the
coat darkening gradually toward the spine): the ridge a little less dark and the shading
spread over more of the depth
```

**`BELLY_ROLL`** (line 953)

```text
round 6 (the round-5 judges, all three: no paler belly when it turns up in the flop): the
belly's sparse greyish hair (the lying photo's pale underside) shows paler as the body
rolls it toward the light, by (1 - cos roll) / 2: none standing or lying, all of it on its
back (bands added by where on the tube, as `BARREL_FUR`)
round 10 (the round-9 judges, two of three: on its back the belly is the same tan as
the back; the lying photo: the chest and the belly paler and thinner-haired): a broad
pale belly, the belly band at the top of the roll
round 12 (the round-11 judges, all three: on its back a bright pale orange belly; the
lying photo: the underside only a little paler, greyer): about 0.4 as much
```

**`BELLY_ROLL`** (line 962)

```text
round 16 (the round-15 judges: on its back the belly the sides' colour): paler
```

**`NECK_DARK`** (line 963)

```text
round 14 (the round-13 judges, all three: no neck, the head merged into the
```

**`RUMP_RIM`** (line 964)

```text
body; 028 at the pet's size: a greyer, paler face against a dark red-brown neck): 0.8 on
top, 0.5 under, the back's tones less greyed (`BACK_DULL`) so it reads red-brown
round 13: 0.35; bands darker over the neck behind the head (round 10: 0.9 all round;
round 11, the round-10 judges: a grey patch over the shoulders, a dark stripe down the
seated chest): the top only, a shade
```

**`RUMP_DARK`** (line 970)

```text
round 11 (the round-10 judges, all three: they want the coat darkest along the back and
the rump; the rump read as the palest part): the top of the rump darker, from the hip back
```

**`light_of`** (line 975)

```text
only (a dark belly against the dark pane read as a high belly, the round-3 judges)
```

**`barrel_points`** (line 1030)

```text
the neck behind the head a shade darker (028: long wet hair), fading into the flank
by the shoulder; the head is the flank's own band, so there is no edge between them
round 5 (the round-4 judges): the neck and the shoulders darker, fading into the
flank behind the forelegs; round 10 (the round-9 judges, all three: the head runs
into the body with no neck; 028 at the pet's size: a paler head against a dark
red-brown neck, the throat as dark as the nape): darker all round the neck, fading
by the shoulder
```

**`barrel_points`** (line 1038)

```text
the rump turns away from the viewer toward its end: darker there, so it reads as a
round dome rather than a flat wall (the round-2 judges; 028's rump in shadow behind)
```

**`JOWL_NEAR`** (line 1119)

```text
round 18 (the round-17 judges, all three: the lying head held up level as a box, the chin
off the ground; the sleeping photos: the head tipped nose-down, its heavy cheek and jaw
resting on the ground from the nose back to the throat): a head on the ground (its
lowest point within this many pixels of it) has the gap under its jaw filled down to the
ground in the fur of the jaw's underside
```

**`render`** (line 1203)

```text
round 17: fur sunk deeper than `SUNK_DROP` is under the ground, out of sight
(clamped, the low lying loaf's sunk rump spread back along the ground)
```

**`render`** (line 1211)

```text
the in-betweens rising to or leaving the seat (the owner, 2026-12-12: a dark
rectangle under the head while it sits up): the jaw's shadow (`head_jaw`) fades
with the seated throat, so the level head's underside is no dark strip
```

**`render`** (line 1217)

```text
round 18: a head pressed into the ground (`Pose.head_sink`) is cut by it
```

**`render`** (line 1223)

```text
round 18: the head resting on the ground lies on its jowls (behind everything,
so only the gap under the jaw fills)
```

**`MUZZLE_GREY`** (line 1236)

```text
round 6 (the round-5 judges, all three: one flat orange coat; 028 and the sleeping
photos: the snout greyer and pinker than the red-brown head): the head's front is the grey
muzzle, fully grey this many pixels from the nose and fading into the coat by the second
number (as many pixels as the eye is from the nose), which the pet draws in a pink-grey of
the same lightness (templates write its bands as letters `a`-`j`)
round 7 (the round-6 judges, all three: a pale grey patch on the muzzle; the head's colour
there, at most a little greyer at the lips): none
round 8 (the round-7 judges, all three, minor: the muzzle the head's colour; they want it
a little greyer and lighter): fully grey 3 px from the nose, gone by 13, mixed half as
strongly as round 6 (`MUZZLE_MIX`)
round 10 (the round-9 judges: a pale grey tip on the muzzle; they want no pale tip): none
round 13 (the round-12 judges, all three: they want the muzzle and the cheeks greyer):
fully grey only at the nose, fading evenly to none just behind the eye, no tip
round 14 (the round-13 judges: the muzzle the head's colour; 028 at the pet's size: the
whole face a paler grey-brown against the red-brown neck): fully grey to 5 px from the
nose, fading out by the back of the cheek, in a grey of the fur's own lightness
```

**`POCKET_MAX`** (line 1280)

```text
round 11 (the round-11 judges: stray black holes in the walking hind feet, frames 3, 5, 6
and 8): a pocket of empty pixels shut in between two legs, a few pixels across, showed as
one black sextant in the foot; a pocket up to this many pixels takes the mean band of the
fur around it (the gaps between the legs are hundreds of pixels and stay open)
```

**`fore_on_ground`** (line 1383)

```text
lifted, the wrist flexes and the paw curls back under it (Muybridge's lifted
forefoot; the round-4 judges: a lifted leg folds, the forefoot curled back)
round 8 (the round-7 judges: a foreleg looped round a hole): the paw hangs
down under the wrist, a little back, with no gap between it and the forearm
```

**`hind_on_ground`** (line 1426)

```text
the thigh's outline a shade darker on the flank, so the haunch reads as one heavy
mass with the rump down to the knee (028; the round-2 judges saw stick legs)
```

**`HIND_X`** (line 1442)

```text
round 18 (the round-17 judges: the hind legs under the middle of the rump; they want them at its rear, the thigh down its back edge): 3 px further back; round 17 (the round-16 judges, all three, in walk, graze and stretch: the hind legs slant back and the feet trail behind the rump; they want the shin near upright under the rump): the hock 6 px further forward, the shank 8 degrees off upright (26 before); round 9: the hock 3 px further back under the rump (6 px in all); round 8 (the round-7 judges: the hind feet trail behind the rump,
```

**`THIGH_RIM`** (line 1443)

```text
the shin slants back): the hock under the knee, the shin upright under the rump;
before: the hock under the hip, the shank nearly upright (round 6: the
round-5 judges saw the hind feet swing out behind the rump; the back-most foot now stops at
the rump's end, as 028's far hind foot); round 5 had it under the back of the hip
```

**`FORE_TOE`** (line 1450)

```text
round 17 (the round-16 judges: small round blobs): 5.0, the paw flatter (`FORE_R`); round 14 (the round-13 judges: long flat paddles): 3.6; 4.3 before; the standing forefoot, wrist to toe (round 9: a little longer than wide; round 8: short and blunt; round 6: long)
```

**`WALK_AH`** (line 1472)

```text
round 17 (the round-16 judges: the hind feet behind the rump): 12; round 9 (the round-8 judges: the legs should swing well forward and back): 15; the hind feet's swing either side (round 8: the round-7 judges saw the hind
```

**`graze`** (line 1509)

```text
round 5 (the round-4 judges: the whole front sagged): the back stays high and level
back to the hips and only the neck bends down; the head hangs from it, tipped down,
with the muzzle on the grass (photo 073's young one); the far legs well behind the
near ones so all four read
```

**`GRAZE_HEAD_A`** (line 1523)

```text
round 18 (the round-17 judges, all three: the lowered head a pointed wedge like a pig's
or dog's snout, its tip a single block at the ground, the nostril halfway up its side;
they want a deep blunt box with the flat-fronted muzzle pointing at the ground, the
nostrils and the mouth together at the ground): turned nearly upright, nose down (0.70
before), so the front's flat face meets the grass
```

**`GRAZE_HEAD_A`** (line 1528)

```text
round 19 (the round-18 judges: the ear at the front-top corner): 0.95; the grazing head turned this much nose-down of standing
```

**`STRETCH_DROP`** (line 1532)

```text
round 18 (the round-17 judges, all three: the forelegs one wide pale ramp from the chest
to the ground with no separate legs, elbow or wrist; a deep V behind the head; the head
held high while the front drops; a forward stretch would at most dip the shoulders gently
below the hips, the head pushed forward in line with the back): the shoulders and the
hips half as far (5, 10 and 2, 4 before), the back's dip half as deep (`STRETCH_BEND`),
the head lowered with the shoulders and pushed further forward (4, 7 forward and 1.5, 3
up before), the far foreleg reaching out ahead under the chin and the near one standing
bent under the chest (both reached forward, 12 and 21, 20 and 29, before) so two legs
show, in the standing legs' bands, black below the elbow (a paler forearm before)
```

**`fore_bow`** (line 1558)

```text
round 8 (the round-7 judges, all three: the foreleg a dark wedge with no elbow or
wrist) to round 17: the forearm in a lighter brown than the paw; round 18: the
standing legs' bands, black below the elbow (the round-17 judges read a pale ramp)
```

**`bend`** (line 1574)

```text
round 5 (the round-4 judges: one stiff slope): the back dips behind the withers
and rises to the rump
```

**`stretch`** (line 1592)

```text
the head pushed forward and a little up (round 5: the round-4 judges); round 6: less
far, so the back of the skull stays on the neck's full depth (a pushed head left a
pinched neck behind it)
round 8 (the round-7 judges, all three: the head stays high and level): the head
lower and forward, held nose-down like walking
round 9 (the round-8 judges, all three: the head a wedge drooping to a low snout, the
forelegs a shapeless block under the chin): the head pushed forward and held up,
nearly level, so the forearms reach out along the ground under the chin
```

**`lie`** (line 1634)

```text
round 5 (the round-4 judges: a flat slab): the back arched, the shoulders low, the
mound highest over the loins and the rump rounding down to the ground (bent no more
than keeps the barrel's length within a cell of the standing one's)
round 6 (the round-5 judges: a hump over the rump, a vertical rear): the belly flat
along the ground, so the deep middle is the top's peak and the rump rounds down
```

**`lie`** (line 1675)

```text
the forearm along the ground under the chest darkening to the paw, as the standing
legs (the round-2 judges took a pale forearm for a patch); the hind foot's sole dark
along the ground
```

**`LIE_DEPTH_K`** (line 1686)

```text
round 18 (the round-17 judges, all three: a long low slab about 3.5:1 barely taller than
the head, the head held up level as a box; they want a tall rounded loaf about 2:1,
highest at mid-back and well above the head, the head tipped nose-down with the chin and
the muzzle on the ground, the forehead sloping down to the nose): the spine rising from
behind the head into a dome over the middle (2.6:1) and curling down over the rump, the
body at nearly its standing depth and barely sunk (`LIE_DEPTH_K` 0.97, `LIE_SINK` 5),
the head 0.45 nose-down and pressed 8 px into the ground (`LIE_HEAD_SINK`) so its
underside lies flat along it, its crown 12 px under the back (`JOWL_NEAR` fills under
the jaw)
round 17 (the round-16 judges, all three: a tall dome peaking over the rear, about twice
the head's height, the head held off the ground; they want a long low loaf, its back
nearly level from the head's top to the rump, only a little higher than the head, the
chin and muzzle flat on the ground): the spine bent less behind the head and over the
rump, the body shallower and sunk lower (`LIE_DEPTH_K` 0.92, `LIE_SINK` 4.5), the head
0.06 nose-down so its underside lies flat on the ground
round 16 (the round-15 judges, all three: a tall dome highest near the rump, the chin
held off the ground; they want an even mound highest over the middle, the chin on the
ground): the spine rising more behind the head and curling down sooner over the rump, a
little shallower (`LIE_DEPTH_K` 0.98, `LIE_SINK` 2), the head back on the ground, 0.22
nose-down
round 15 (the round-14 judges, all three: a long low slab about 3:1, highest at the rear,
the head's top far below the back with no ears; they want a bulky mound about 2:1, high
over the shoulders and the middle, the head's top near the back's and the ears up): the
spine arched more so the peak moves forward to mid-back and the rump curls down sooner,
the body a little deeper (`LIE_DEPTH_K` 1.04) and barely sunk (`LIE_SINK` 1.5), the head
raised 4 px, tipped 0.16 nose-down, the nape no longer raised over the ear (`LIE_SCRUFF`)
round 14 (the round-13 judges, all three: a long low slab barely taller than the head;
they want a high rounded mound, tallest over the middle and the hips, much taller than
the resting head, the rump rounding down): the spine rising from behind the head and
the body barely sunk (`LIE_SINK` 2.5, `LIE_DEPTH_K` 0.95)
round 13 (the round-12 judges, all three: a tall loaf highest near the rear with a steep
rear drop; they want the back long, low and nearly level from the shoulder to the rump,
rounding gently down at the rump, the sleeping photo): the spine nearly level to the
loins, then bent down to the ground over the rump (round 12: [(0, -0.50), (20, -0.20),
(40, 0), (60, 0.16), (80, 0.32), (end, 0.85)])
round 9 (the round-8 judges, all three: the rump the highest point; they want the body
highest over the shoulders and the middle, sloping gently down to a rounded rump): the
spine rises sooner behind the head and falls from mid-back
round 7 (the round-6 judges, all three: a long low slab; a high rounded mound, with feet
showing and no dark blocks on the hip): the back rises from behind the ear to its
highest over the loins and the rump rounds down to the ground; the belly lifts a little
between the forefoot and the haunch, so the long hind foot shows along the ground under
it; the shank in the flank's shade (no dark block, no rim), only the feet dark
round 6 (the round-5 judges, all three: a tall hump over the rump, the rump much higher
than the shoulders): lying, the haunch spreads on the ground and the body is shallower
toward the rump (`Pose.depth_k`), so the top is an even loaf, highest at mid-back, about
a row over the crown of the resting head (the side-view sleeping photo)
```

**`LIE_DEPTH_K`** (line 1733)

```text
round 18: 0.97; round 17: 0.92; round 16: 0.98; round 15: 1.04; round 14: 0.95; round 13 (the round-12 judges: a tall loaf; long and low): 0.88; round 12 (the round-11 judges, all three: a long low wedge; they want a
```

**`LIE_LEN_K`** (line 1734)

```text
tall rounded loaf about twice the head's height): nearly the standing depth (0.88 before)
round 7: the arched mound's rump curls out behind, so its spine is a little shorter and
the lying body measures the standing one's length (the round-6 judges: the
body's length changes between poses)
```

**`LIE_LEN_K`** (line 1738)

```text
round 8: 0.945 with the round-8 mound (it measured 1.25 cells long at 0.97)
```

**`LIE_SINK`** (line 1739)

```text
round 18: 5; round 17: 13, the back a few rows over the crown as the lower sleeping photo (4.5 still stood 14 rows over it), the dark belly band under the ground; round 16: 2; round 15: 1.5; round 14: 2.5; round 13 (the round-12 judges: long, low): 6.5; round 12 (the round-11 judges: a long low wedge): 4.5; round 9 (the round-8 judges: the head small, its top well below the back): 6; round 7: 3 (taller); round 6: the belly spreads a little, the crown nearly as high as the back
```

**`LIE_HEAD_A`** (line 1740)

```text
(the side-view sleeping photo); round 5: the belly barely spreads, so the body keeps its depth as a mound
(round 4 sank it 11 and the judges saw a flat slab); before that: a low level mound
about as high as the crown of the big head resting on its chin (the side-view sleeping photo;
the round-3 judges: a small low head under a ramp of a body)
resting on the chin (round 6: tipped 0.5 nose-down so the crown stood high behind it;
round 8, the round-7 judges: the back of that tipped skull rose as a second bump behind
the ear, a block apart from the back): tipped 0.25, the long head low and flat on the
ground with its top running into the back (the kilby and resting photos)
```

**`LIE_HEAD_A`** (line 1748)

```text
round 19 (the round-18 judges, all three: a pointed rat-like head; they want a blunt box, chin down): 0.2; round 18: 0.45 nose-down, the jaw in the ground (`LIE_HEAD_SINK`); round 17: -0.06, the underside flat on the ground; round 16: 0.22, the chin on the ground; round 15: 0.16 (the crown up toward the back's line)
```

**`LIE_HEAD_SINK`** (line 1749)

```text
round 13 (the round-12 judges, all three: the lying head held level with the nose off the
ground; they want it resting chin-down with the nose on the ground, the sleeping photo):
tipped 0.24 nose-down
round 9 (the round-8 judges: the lying head small with its top well below the back and a
drooping snout): tipped 0.12, the top nearly level with the shoulders, the chin down
```

**`LIE_HEAD_SINK`** (line 1754)

```text
round 19: 3; round 18: the lying head's jaw pressed this far into the ground, out of sight
```

**`LIE_HEAD_OFF`** (line 1755)

```text
round 16 (the round-15 judges, all three: the chin held off the ground): on the ground; round 15: 4 px higher (the round-14 judges: the top far below the back)
```

**`LIE_SCRUFF`** (line 1756)

```text
round 8 (the round-7 judges, all three: the head a separate block with a step down behind
it): the neck's top raised behind the resting head, so the back runs from the crown up
into the mound (the kilby and resting photos)
```

**`LIE_SCRUFF`** (line 1759)

```text
round 17: -3, the nape raised a little so no notch parts the head from the low back; round 15 (the round-14 judges: no ears lying): the ear clear of the nape; -6 before
```

**`LIE_ELBOW`** (line 1760)

```text
round 13 (the round-12 judges, all three: the feet only dark smudges; they want the
forefoot tucked forward under the chin): the forearm along the ground further forward
```

**`lie_knee`** (line 1765)

```text
round 9 (the round-8 judges, all three: no hind foot, only a dark square under the
haunch; the lower sleeping photo): the near hind leg stretched forward under the flank,
the knee forward, the shank down and forward, the long foot flat along the ground
beside the belly, toes forward
```

**`LIE_HIND_R`** (line 1776)

```text
round 17: the lying haunch a little smaller (13.5 standing), so the sunk thigh does not fill the flank down to the ground
```

**`LIE_HOCK`** (line 1777)

```text
round 17: 105 (101 before), under the haunch of the lower, longer loaf; the heel on the ground under the haunch's front; the
```

**`LIE_TUCK`** (line 1778)

```text
knee found from it (folded up inside the flank), the long foot forward of it
round 11 (the round-10 judges, all three: a notch under the jaw, the neck a thin strip
with the chin lifted off the ground; they want the throat filling down to the ground):
the neck's underside lowered onto the ground from the chest to the jaw
```

**`LIE_TUCK`** (line 1782)

```text
round 9 (the round-8 judges, all three: a gap in the belly line): flat on the ground; round 8 lifted it
```

**`LIE_FORE_BANDS`** (line 1783)

```text
round 11 (the round-10 judges, all three: dark rectangles under the body with no shape;
the lying photos: the paws and the long hind sole a darker grey-brown than the coat, not
black): the feet a darker brown, so the sole and the paw read by their shape
round 13 (the round-12 judges, all three: faint dark smudges): the paw and the long sole
darker, against the coat (round 12: the paw 2.6 to 1.8, the sole 2.6 to 1.5)
```

**`LIE_FORE_BANDS`** (line 1788)

```text
round 16 (the round-15 judges: the lying feet dark blocks; the sleeping photos: grey, near the coat): lighter
```

**`LIE_HIND_BANDS`** (line 1789)

```text
round 19 (the round-18 judges: no feet lying): the sole darker
```

**`ROLL_FRONT`** (line 1795)

```text
the flop's legs: short and thick, bent at every joint, the upper bone mostly inside the
body, the forearm and the shank dark to near-black feet, the hind foot long; the pair
nearer the viewer in the standing legs' bands, the other pair in shadow
round 10 (the round-9 judges, all three: dark stumps, front and hind the same, feet dark
blobs; the lying photo: the legs the body's colour, the feet darker grey): the upper bones
and the forearm or the shank in the coat, darkening toward the feet, the feet darker
```

**`ROLL_R`** (line 1807)

```text
round 9 (the round-8 judges, all three: in frames 2 to 6 the legs are short, thick,
featureless wedges): the flop's legs slim where they leave the body, the elbow and the
knee no thicker than a forearm, so the bend at the knee and the hock and the foot read
round 10 (the round-9 judges: short thick stumps): slimmer still, the feet narrow
round 11 (the round-10 judges, all three: thin curved hooks like horns or a tail, the
forelegs flat flaps like wings; they want short thick legs with heavy joints and blunt
feet): nearly the standing legs' thickness, the upper bones a little slimmer where they
leave the body
round 12 (the round-11 judges, all three: long straight stalks as long as the body is
deep; they want short thick stubs): the standing legs' thickness less a little where they
leave the body, and each bone turned toward (or away from) the viewer
(`FLOP_FORESHORTEN`), so on screen the raised legs stand about two thirds as high
round 13 (the round-12 judges, all three: straight pegs of one length with no joints; they
want the hind legs longer, thick at the thigh and bent at the knee and the hock, with a
foot at the end): thick where they leave the body, slimmer below the elbow and the knee
(round 12: [8.6, 6.4, 4.2, 4.2] and [12.0, 8.6, 5.0, 4.2, 3.8]), and a little less
foreshortened up (0.7 in round 12), so the bends and the feet show
round 14 (the round-13 judges, all three: thin straight sticks of even width poking up like
posts; they want short thick legs, heavy at the top and tapering, with a distinct foot):
thicker where they leave the body and at the elbow and the knee, the paw and the toes a
little wider than the wrist and the ankle so the foot reads (round 13: [8.0, 5.0, 3.2,
3.6] and [11.0, 6.6, 3.4, 3.0, 2.9])
round 18 (the round-17 judges, all three: on its back long thin legs bent like a dog's,
sticking far up at the front and rear ends; they want short thick stumps barely clearing
the belly, the hind leg folded tight against the body): thicker (round 14: [10.0, 6.5,
4.2, 4.6] and [13.0, 8.5, 4.8, 4.2, 4.0]), turned further toward the viewer (round 13:
(0.8, 1.3)), and on its back the legs folded over the belly, the forelegs back from the
head and the hind knees forward with the long feet pointing forward
```

**`FLOP_HEAD_ROLL`** (line 1848)

```text
round 6 (the round-5 judges, all three: the legs thin stalks sprouting from the top line,
the head shrunk to a lump on its back, a pinched neck): the legs folded short at every
joint, the near ones toward the viewer so the thick upper bones show at the body's edge
and only the bent forearm or shank and the foot stand above it; the head stays near its
side view, resting on its cheek on the ground (turned at most `FLOP_HEAD_ROLL` with the
body), pushed back onto the neck so the throat runs into the chest without a waist.
Round 7 (the round-6 judges, all three: the head stays upright on a thin stalk while the
body rolls): on its back the head turns further with the body, the chin and throat
coming up, the box kept (the tipping frames keep their side view: rolled more, the eye
and the nostril turned out of sight)
```

**`FLOP_TIP_HEAD`** (line 1859)

```text
round 9 (the round-8 judges, all three: on its back the head stays upright with the eye
along its top edge, a blob with no ears): turned 2.9 radians, most of the way over with
the body, the chin and the jaw up and the eye low by the ground
round 10 (the round-9 judges, all three: in frames 2, 3 and 6 the head stays upright in
side view, the eye on top, while the body has rolled onto its side): the tipping head
turns with the body, the near cheek coming up and the jaw and the throat to the viewer
(tip, side, tip back; the body turns 0.85, 1.5 and 1.2)
round 11 (the round-10 judges, all three: the turned head a rounded blob with no ear, eye
or muzzle): turned only as far as keeps the eye on the face and the ear's shadow (rolled
0.3 or more the eye reaches the head's top edge and the ear lies along the crown)
round 14 (the round-13 judges, all three: in frames 2, 3 and 6 the head stays upright, eye
on top, while the body is on its side, then flips upside down in one jump; a front leg
sticks up out of the top of the head like a horn; they want the head turning with the
body through every stage): the head rolled most of the way with the body (0.85, 1.5 and
1.2), its chin and throat turning to the viewer, so the head and the body turn together
and nothing stands on the crown
round-13 loop round 9 (round 8's sets with the head upside down from the side frame on
had 1 and 3 roll majors, 2 judges: the head still upright in frame 2 over a body showing
its belly, then upside down in one jump in frame 3; they want it to roll over gradually
with the body): the first tipping frame's head turned further, the side frame's and the
tipping-back frame's most of the way over ((0.7, 1.2, 0.95) before; round 8 (0.3, 2.7, 2.7))
```

**`FLOP_TIP_PITCH`** (line 1881)

```text
round 13 (the round-12 judges, all three: in frames 2, 3 and 6 the head stays upright,
ear on top, while the legs stick up; they want the head turned back with the body, chin
and throat up): the tipping head thrown back, chin up, in its side view (tip, side, tip
back), so the eye, the ear and the muzzle still read
```

**`FLOP_TIP_PITCH`** (line 1885)

```text
round 14: less thrown back, as the head now turns (round 13: -0.35, -0.6, -0.45)
```

**`TIP_LEGS`** (line 1888)

```text
the tipping legs (far fore, far hind, near fore, near hind) as `flop_legs` offsets (along,
up, toward the viewer) for tip, side and tip back
round 14 (the round-13 judges, all three: a front leg rises from the neck right behind the
eye like a horn; they want the forelegs from the chest below and behind the head): the
forearms rise from the elbow behind the shoulder, the paws bent back toward the chest,
and all four legs folded shorter while the body tips (they want them folded close to the
body; round 13: the elbows 6 to 13 ahead of the shoulder, the paws forward over the neck,
the legs rising 14 to 20)
```

**`tip`** (line 1928)

```text
round 10 (the round-9 judges, all three: front and hind the same short stumps; the
fore short and bent, the hind longer with a sharp hock and a long foot): the forearm
folded toward the head with the paw drooping at the wrist, the hind shank back to a
sharp hock and the long foot standing up from it
round 11 (the round-10 judges, all three: a dark stub on top and a thin hook at the
rump, a sausage with no limbs): four stout legs lifting off the ground in pairs, the
forearms up with the paws bent forward at the wrist, the hind knees forward under the
haunch so the shanks rise from the belly ahead of the rump, the long feet forward
```

**`BACK_KNOTS`** (line 1953)

```text
round 14 (the round-13 judges: on its back a blob with the belly highest at the front;
they want an even oval deepest in the middle with the rump rounded at the rear): the
barrel bent less (round 13: -0.20, -0.04, 0.04, 0.24)
```

**`on_back`** (line 1961)

```text
round 14 (the round-13 judges: the hind leg in frame 4 reaches out far past the rump): the
near hind knee over the hip, not behind it (round 13: the knee 12 and the toe 19 behind)
```

**`on_back`** (line 1973)

```text
round 8 (the round-7 judges, two of three: the body swells into a tall dome on its
back): the belly keeps the lying depth; the head turned chin up with the body (its
nose lifted off the ground, the throat up)
```

**`on_back`** (line 1986)

```text
round 8 (the round-7 judges, all three: stubs at odd slants): the legs stand up
higher off the belly, so the bent forearm and shank show over it
round 10 (the round-9 judges, all three: the raised legs stumps of one length,
like antlers): the forelegs short, the forearm toward the head and the paw
drooping at the wrist; the hind legs longer, the shank back to a sharp hock and
the long foot standing up from it, soles up
round 11 (the round-10 judges, all three: the forelegs flat flaps spread like
wings, the hind leg one long curved hook like a tail; they want the legs pointing
up in pairs, short and stout, with blunt feet): the four legs stand up off the
belly in two pairs, the far leg of each pair a little behind the near one; the
forearms up with the paws bent forward, the hind knees forward under the haunch,
the shanks up and the long feet forward, soles up
```

**`SEAT_KNOTS`** (line 2013)

```text
sitting (round 6; the round-5 judges, all three: a pear with one straight slope from the
crown to the rump, no chest, shoulder or haunch, the head on the forelegs like a lid, no
hind leg, the feet slivers): the chest deep and nearly upright under the back of the head,
the head held out in front of it with the throat running down into it; the two forelegs
from under the chest, wide at the elbow and tapering to the wrist, the forefeet flat and
forward; the back straighter, sloping to a round rump on the ground; the thigh a heavy
oval of its own on the haunch, its edge darker, the knee forward and low; the long dark
hind foot flat on the ground from the hock under the haunch forward. Round 7 (the round-6
judges, all three: an upright hamster column, a square hump behind the ear like a second
head, stub forelegs): the back runs from the back of the skull in one even slope down to
a broad rump on the ground (no hump: the neck starts under the ear and runs back before it
bends down), the chest's bottom high (about two fifths of the way up), so the two forelegs
stand under it as straight, separate pillars; the thigh merges into the rump (no rim)
Round 8 (the round-7 judges, all three: a narrow diagonal band smaller than the head, the
forelegs long posts like a sitting dog, the haunch small): fitted to the sitting photo
(Commons "Capybara Sitting Sideways", traced to the seated grid, `seatfit3`): one big egg
whose back runs from behind the ear in a convex curve down to a broad rump on the ground,
no step behind the head, the chest low over short forelegs, the belly filled down to the
hind foot; the far foreleg just behind the near one, so they read as one thick pair
```

**`SEAT_HEAD_A`** (line 2036)

```text
round 13 (the round-12 judges, all three: the forelegs short stubs with the chest almost
on the ground; they want the chest propped up on straight forelegs with a clear gap
under it, the sitting photo): the chest's underside drawn up half its depth around the
forelegs (round 12: (0, (4.5, 52.7, 68.1)), the body full down to the haunch)
```

**`SEAT_HEAD_A`** (line 2040)

```text
round-13 loop round 5: the seated head turned this much nose-up of home
```

**`SEAT_FORE_RIM`** (line 2042)

```text
round-13 loop rounds 8-9 (the kept set, 2-3 judges on seated, situp and getup: the forelegs
one thick block from the chest to the ground; round 7's slim forelegs under a drawn-up
belly: a tall triangular gap, the body hollow; round 8's slim forelegs set back under a
chest that bulges over them, the belly not drawn up and the hind knee forward, had 3
sitting majors against the kept set's 7, one judge: no separate front leg, the chest
drops to the ground as a broad block): as round 8, and the near upper foreleg's edge
darker (`SEAT_FORE_RIM`) so the leg shows against the chest ((30.0, 70.0), radii
[7.0, 4.9, 3.5, 3.1], the far one -8.8, the belly (0.35, (-20.0, 5.0, 35.0)), the knee
(52.0, 80.0) before)
```

**`SEAT_FORE`** (line 2052)

```text
round-13 loop round 10 (the round-9 kept set, 3 judges on seated and 2 each on situp and
getup: no visible front leg, the chest runs straight down to the ground with a small
dark foot stub; the photo has a thin straight foreleg upright under the chest, clear of
the haunch, the foot flat in front): the near foreleg moved forward out of the body to
the chest's front edge and slimmer, the far one behind it, and the belly drawn up a
little behind the elbow (stations 25-70) so a narrow gap parts the leg from the haunch
((35.0, 76.0), radii [6.0, 4.2, 3.0, 2.9], the far one -6.4, the belly
(0.0, (-20.0, 5.0, 38.0)) before)
```

**`SEAT_FORE`** (line 2060)

```text
the near forefoot's wrist column and the elbow's row (round 13: 70, under the raised chest; 74 before)
```

**`SEAT_THROAT`** (line 2061)

```text
round 18 (the round-17 judges, all three, seated, getting up and sitting up: the head
perched on top as a separate block with the outline stepping in under the jaw, the
forelegs thin dark sticks behind a notch, no thigh or hind foot; they want the jaw
flowing into a deep chest, thick straight forelegs, a big folded thigh and a long hind
foot flat in front): the throat filled under the jaw down into the chest
(`throat_points`), the forelegs thicker (7.0, 4.8, 3.2) and further apart (11), the
thigh's edge darker, the belly less drawn up (0.5), the hind foot longer (1.15), from
further back, a dark brown rather than near-black
```

**`SEAT_FAR`** (line 2071)

```text
the far foreleg this far ahead of the near one (round 9, the round-8 judges: one dark stub; two legs with a gap)
```

**`SEAT_HOCK`** (line 2075)

```text
round 18: 76; the near hock's column, on the ground under the haunch
```

**`SEAT_SOLE`** (line 2076)

```text
round 18: 1.45; round 14 (the round-13 judges: the hind foot a long dark bar): 1.15; 1.35 before
```

**`SEAT_RIM`** (line 2078)

```text
round 18: 1.6, the thigh's edge darker so the folded thigh shows; the thigh's edge this many bands darker (round 7: none, the judges read a pale disc)
```

**`SEAT_HIND_BANDS`** (line 2079)

```text
round 8 (the round-7 judges: a dark blob for a haunch): the thigh and the folded shank in
the coat, only the hock and the long foot near-black along the ground
```

**`SEAT_HIND_BANDS`** (line 2081)

```text
round 18: the foot dark brown (0.6 to 0)
```

**`seated`** (line 2111)

```text
round 9 (the round-8 judges, all three: the forelegs a short dark stub under the
chest): two slim legs, the forearm in the coat down to dark wrists and feet
```

**`seated`** (line 2116)

```text
round 12 (the round-11 judges, all three: a dark column down the chest from the
jaw): the far foreleg's top, ahead of the chest, in the coat like the near one's
```

**`seated`** (line 2124)

```text
round 13 (the round-12 judges, all three: the hind foot a small dark block under
the haunch no longer than the forefoot; they want the long foot flat forward on
the ground from the hock): the sitting sole pressed flat, SEAT_SOLE times the
standing one
```

**`SOAK_KNOTS`** (line 2141)

```text
swimming: the barrel bent more and more toward the rump (knots along it, radians), so the
back runs from the back of the skull at about the crown's height, nearly level at first,
then curves down into the water a head behind the skull (round 5, the round-4
judges: a low gently curved line joined smoothly to the back of the head, no hump behind
the ear, no long straight ramp, no step down from the skull); round 6 (the round-5
judges: a fin or a slug, the head lost in it): the head's top level and most of what
shows, the back curving into the water well within a head behind the ear (the photo);
round 7 (the round-6 judges: a low wedge): the head higher out of the water, about two
thirds of its depth (the photo: the water at the chin), its top flat, the back bending
down into the water sooner behind it; round 8 (the round-7 judges, all three: the back
drops steeply into the water right behind the head): a long low slope about a head long
behind the ear before it meets the water (the swimming photo)
round 13 (the round-11 judges, all three: the floating head twice the standing one's
length, the eye and the ear crowded into its front third, the top flat and highest at the
ear, then a long slope): the head tilted nose-up so its top rises from the nose to the ear
and falls away behind it, the back starting under the crown and bent sooner, so it meets
the water about 0.9 of the nose-to-ear length behind the ear (the swimming photo: 0.86;
round 12: 1.5), and the nostril lower (the photo: about 6.5 px above the water)
round 15 (the round-14 judges, all three: the back drops steeply behind the ear): bent
less at first, so the back slopes evenly from the ear and meets the water about one
nose-to-ear length behind it (round 14: level for a short way, then a steep drop at 0.85)
round 16 (the round-15 judges: a short low hump, flat behind the ear and then a steep
drop; they want a long rounded wedge, the swimming photo): bent evenly, so the back
slopes in one line from the ear into the water, and the head tipped a little more nose-up
so its top rises from the nose to the crown
```

**`SOAK_BACK`** (line 2167)

```text
round 18 (the round-17 judges: a steep triangle behind the head; they want a low strip just breaking the surface): 9, with the lower head; round 14 (the round-13 judges: a hump behind the head): 12 (round 13: 15); pixels of the back's highest point (the neck) above the water
```

**`SOAK_HEAD_A`** (line 2168)

```text
round 18 (the round-17 judges, all three: a short tall head, the eye below the nostril; they want a long low head along the water, the eye high and the nostril on the front, the swimming photo scaled to the head): nearly the trace's angle; round 16: 0.26; round 13: nose-up (round 9: -0.08, nearly level)
```

**`SOAK_NOSE`** (line 2169)

```text
round 18: 4.5, the nostril lower on the head (`NOSTRIL_STAND`), the eye 2 px over it, the crown 15 and the nose 10 px over the water (the swimming photo at the head's size: 6.4, 10.3, 15.5, 10.9); round 14 (the round-13 judges, all three: the head above the water short and squat, the eye at mid-height and the nostril low; the swimming photo: the water at the chin): 10.5; round 13: 8; round 9 (the round-8 judges: the whole head out, the chin and cheek too): 10; the nostril this many pixels above the water (the swimming photo): the
```

**`soak`** (line 2170)

```text
water across the muzzle under the nostril, the chin, the jaw and the cheek under it, the top
half of the head (the nostril, the eye, the ears) out (round 5, the round-4 judges)
```

**`blend`** (line 2208)

```text
round 11 (the round-10 judges, all three: lying down, the rear half bent into a hook
curling to the ground; they want a stiff deep barrel whose rump lowers as the hind
legs fold under it): the back's curve follows the chest, so the body only tips
```

**`blend`** (line 2214)

```text
the belly's lift graded from one end's to the other's (round 7: both the lying and
the sitting belly are drawn up, each its own way)
```

**`blend`** (line 2225)

```text
the seated throat fades with the seated head (round 18)
```

**`blend`** (line 2237)

```text
the joints lerped, then redrawn with the standing bone lengths: a straight line
between a standing and a folded leg cuts the arc, and the leg would shrink to a
stub half way (the round-2 judges: the hind legs vanish lying down)
```

**`blend`** (line 2253)

```text
round 17: the lying haunch's own radii (`LIE_HIND_R`) reached gradually
```

**`planted`** (line 2287)

```text
live-motion fix (the owner, 2026-12-12: getting up from sitting and sitting up from
lying, "part of the capybara is phasing through itself"): across a row the joints
moved in a straight line in the template while the hip rode the bending body and
the pet slid each frame by the two silhouettes' middles, so the seated hind foot
ran 17 columns back under the haunch and the thigh. Now each joint keeps its own
offset from the shoulder or the hip, graded from one end's to the other's (across),
and its height over the ground (down), so the foot goes with the hip.
```

**`planted`** (line 2311)

```text
round 17: the knee or the elbow on the side the two ends' joints lie (the sunk lying
hip under its hock folds the knee forward; the default side put it behind the rump)
```

**`_LIE3`** (line 2377)

```text
lying down, (rump, chest, head) fractions at the sixth steps: the rump goes down first,
the chest follows and the head comes down last, so no step moves more than a third or so
of the body's cells as the pet places them (searched against its no-pop test). Steps 2, 4
and 6 are the three quarter steps the round-13 judges passed; the odd ones lie half way
between their neighbours and the ends (the live-motion round asked for 5 in-betweens
over 0.8 s; with 5 the first and the last step still moved the head 5 columns at 96x22,
over its own limit of 4, so there are 7)
```

**`SIT_STEPS`** (line 2397)

```text
round 8: later (the last step changed 42% of the cells)
```

**`(file)`** (line 2517)

```text
round-13 loop round 12 (4 of the kept set's 5 majors: the photos a pale greyish to golden
tan, the drawing a reddish brown; round 11's golden tan drew no coat fault from any
judge, its paler grey-tan read too pale): a golden tan a little greyer than round 11's
(764834, C48464 before)
```

**`BACK_DULL`** (line 2540)

```text
the back's tones this much greyer than the flank (round 8: 0.3; the
```

**`BACK_DARK`** (line 2541)

```text
round-13 judges, all three: darker and greyer along the back; round 17: 0.38)
```

**`BACK_DARK`** (line 2542)

```text
the back's tone this far toward the dark (round 17: 0.48; 0.42 before)
```

**`LEG_DARK`** (line 2543)

```text
round 11: 0.8; the legs' near-black: this far from the shadow tone to the dark (round 8)
```

**`LIE_DRY`** (line 2546)

```text
round 19 (the round-18 judges: a flat pinkish coat lying, the colour jumping between lying and sitting): 0.35; round 18: lying, the coat this far to `sandy` (the sleeping photos' coat)
```

**`MUZZLE_TINT`** (line 2591)

```text
round 14: the fur's own lightness, a neutral warm grey; round 9: (-8,
```

**`MUZZLE_MIX`** (line 2592)

```text
-10, -10), a darker grey, not a pale pink tip (the round-8 judges)
```

**`MUZZLE_MIX`** (line 2593)

```text
round 15 (the round-14 judges: a pale pinkish-grey muzzle): 0.35; round 14: 0.45; 0.4 before
```

**`(file)`** (line 2)

```text
The one capybara, defined once as parts and posed into every frame the pet shows.

Run from the repo root with the Pillow venv (round 12):

    plans/r8/venv/bin/python -I scripts/capy_parts.py preview OUT_DIR   # PNGs at 96x22
    plans/r8/venv/bin/python -I scripts/capy_parts.py splice            # src/capybara_frames.rs

The parts (template pixels: the seated sprite's grid, 100 x 93, ground under row 92):

* the barrel: a tube of elliptical cross-sections along a spine that can bend and roll. Its
  side outline (back peak over the hips, steep round rump, no tail, deep chest) follows Giles
  Laurent's 028 side-view photo and Muybridge Plate 746; nose to rump is about 2.7 times the
  depth.
* the head: a box head about a quarter of the length, as one side-view raster in the seated
  grid (tall blunt nose, mouth under it, deep jaw, small round ear at the top rear, eye high
  and 56% back). It is placed whole (turned, flipped) so the eye, ear and nostril the renderer
  draws land on it.
* four legs: chains of capsules (upper leg, lower leg, foot; the hind leg has a hock), short
  and dark below the belly, 4-toed blunt forefeet and longer flat hind feet.

One band map shades all of it (`0`-`9` dark to light): on the barrel by where on the tube a
point is (dark back ridge, red-brown flank, barely paler belly) and which way it faces (the
underside in shadow); on the head by region (crown, jaw shadow); legs and feet dark. Every
frame is these parts moved and drawn with a depth buffer: nothing is traced per frame.
```

**`head_shade`** (line 394)

```text
The head's fur (bands) at home offsets (X, Y) from the pivot: the flank's own band at
    the cheeks, so the head is the body's colour with no edge at the neck; the back's
    darker saddle carried forward over the crown and the eyes; the blunt muzzle paler and
    greyer (the round-4 judges); a faint shadow along the jaw's lower edge behind the chin.
```

**`ear_mask`** (line 435)

```text
The ear in standing coordinates: a superellipse's top half on a base as wide as its
    middle, down to where the superellipse would end (round 12: raised 1 px, the narrowing
    lower half undercut the crown in front of it, a notch under the ear's front).
```

**`throat_points`** (line 1131)

```text
Fur under the jaw (round 18, the seated head: the round-17 judges, all three, read a
    step in under the jaw to a narrow throat, the head a separate block perched on the body;
    they want the jaw flowing into a deep chest): each head column from `start` px behind the
    chin back filled from its lowest point down `slope` px for every px further back, at most
    `cap` px, behind everything, so the throat runs down into the chest as in the sitting
    photo.

    `w` < 1 (the sit/stand/lie in-betweens; the owner, 2026-12-12: a block of fur hanging
    under the jaw while it sits up, "that's not a throat"): no fill at all. Mid-change the
    chest is not yet under the jaw, so the full-depth fill hung in front of it as a
    flat-bottomed block; without it the head sits on the barrel's own neck sloping into the
    chest. The seated pose itself (w = 1) draws none either since 2026-12-13 (`THROAT_FILL`:
    the owner circled the seated wedge under the jaw as the block and picked the seated pose
    with no fill, the jaw overhanging the chest).
```

**`tidy`** (line 1263)

```text
Pinholes and specks out: an empty pixel with fur on three or four sides takes their
    mean band, and a lone near-black pixel among lighter fur takes the darkest of them (at
    the pet's size either shows as a stray hole or dark dot in a leg, the round-2 judges).
```

**`stretch`** (line 1565)

```text
The forward stretch, a bow (the round-2 judges): the chest lowered toward the ground,
    the forelegs reaching ahead of the shoulders to the ground, never longer than standing,
    the far one further ahead so both read (round 18: the near one under the chest); the rump up on the straightened hind legs, the
    back dipping behind the withers and rising to it; the head pushed forward and a little
    up at its full size (round 5, the round-4 judges).
```

**`lie`** (line 1627)

```text
On its belly (the sleeping photo, the round-2 judges): the body keeps nearly its full
    depth, a mound highest over the loins whose rump rounds down to the ground; the head
    rests on its chin and muzzle, nose tipped down, its crown about as high as the
    shoulders; the near forefoot tucked under the throat behind the jaw, the near hind leg
    folded with the knee forward under the flank, the shank back to the hock and the long
    foot flat along the ground beside the belly, toes forward.
```

**`lie_knee`** (line 1770)

```text
The folded near hind knee forward of the hip (round 17: with the hip sunk below the
    hock the knee would fold out behind the rump).
```

**`planted`** (line 2279)

```text
A leg between two upright poses with its wrist or hock and the foot moved in a
    straight line on the ground plane (world), not with the tipping body, so a foot on the
    ground at both ends stays on it and a folding hind leg shows under the lowering rump
    (round 11, the round-10 judges); the shoulder or the hip rides on the body, the elbow or
    the knee found between them for the standing bones' lengths.
```

### `scripts/capy_r13_report.py`

**`(file)`** (line 2)

```text
Round-13 report tables: writes plans/r13/REPORT.md from plans/r13/results.tsv,
faults.tsv and state.json (R16: score by round, majors per animation by round, the target
and three changes of each round with status, judge agreement per fault). Starts no judge.

    plans/r8/venv/bin/python -I scripts/capy_r13_report.py ["<note for the top>"]
```

### `scripts/capy_r9cut.py`

**`(file)`** (line 2)

```text
Cut the round-9 frames the round-12 panel calibrates on out of the round-9 GIFs.

    plans/r8/venv/bin/python -I scripts/capy_r9cut.py OUT_DIR

The round-9 recordings (plans/stills/capy-r9-*.gif, 960 x 440, the whole pane) show the
animal in its scene. Each animation's frames are cropped to the union of the animal's boxes
in them (the largest brown patch of each frame), so the animal does not jump between
frames, and written as OUT_DIR/<animation>-<i>.png for `capy_panel.sh --judge-dir`.
```

### `scripts/capy_refsheet.py`

**`(file)`** (line 2)

```text
The round-11 reference sheet: photos beside the pet's frames, every picture one height.

  plans/r8/venv/bin/python -I scripts/capy_refsheet.py ANS_DIR OUT.png

ANS_DIR holds the frame dumps `scripts/capy_panel.sh` writes (round-<N>/ans). Rows:
  1. photo 028 (side view, Giles Laurent) | the standing frame (getup, last frame)
  2. Muybridge Plate 746, frames 1-9
  3. the pet's walk, frames 1-8
  4. the lying photos (sleeping, resting, kilby) | lying frames (lie-down end, roll 1, nap)
```

### `scripts/capy_roto.py`

**`(file)`** (line 2)

```text
Rotoscope the standing capybara and its walk off a photo (round 10).

    plans/r8/venv/bin/python -I scripts/capy_roto.py [--preview DIR]

The standing body, its 8-frame walk and the grazing head are cut straight out of Giles
Laurent's side-view photo of a walking capybara (CC BY-SA 4.0, `plans/r8/ref/028.jpg`):
the animal is segmented off its background (colour threshold, then closing / filling /
largest blob), every template pixel takes the mean brightness of the photo pixels under
it, and the brightness is mapped to the fur bands 0-9 by its rank in the body, so the
sprite keeps the photo's own outline and light (dark legs, lit back, shadowed belly).
The legs are cut out below the belly and swung as rigid pieces about their tops (behind
the body, so a swung leg never opens a gap); the head is fitted to the seated head's eye,
ear and nostril so the renderer's eye, ear fold and nostril land on the photo's.
Writes the templates into `src/capybara_frames.rs`.
```

### `scripts/capy_sheet.py`

**`(file)`** (line 2)

```text
Judge sheet: capy_sheet.py POSE SPRITE.png OUT.png (run with plans/r8/venv/bin/python -I).

Row 1 the reference photo cropped to the animal (plans/r8/ref), row 2 the sprite (an
ansi2png render, cropped to its brown pixels) scaled to the same height, row 3 both
Gaussian-blurred at sigma = height/15. Photo boxes are fractions of the 1200x800 thumbnail.
```

### `scripts/capy_walk.py`

**`TORSO_PHOTO`** (line 108)

```text
r9 standing r13: the barrel as 3x long as deep (the trace's was 2.5x): the back lowered
toward the belly, fully at the rump and none at the chest
```

**`TORSO_PHOTO`** (line 112)

```text
r9 standing r14: one arch peaking over the hips, the back dropping to a lower head
```

**`TORSO_PHOTO`** (line 115)

```text
r9 standing r15: the chest set back under the jaw, so the chin overhangs it
```

**`HEAD_PHOTO`** (line 295)

```text
r9 standing r12: the head 1.2x as tall (about 2/3 of the body depth), nose kept
```

**`coat`** (line 319)

```text
r16: stronger ridge and paler belly
```

**`splice`** (line 672)

```text
a frame not drawn before: kept in key order, ahead of the first larger key
```
