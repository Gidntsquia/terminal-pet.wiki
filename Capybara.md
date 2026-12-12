# Capybara

<p align="center"><img alt="A brown capybara drawn in sextant blocks, sitting side-on on a grassy riverbank beside a wide hot spring with reeds, a ring of rounded stones and floating yuzu" src="images/capybara-brown.png"></p>

Run it with `terminal-pet --pet capybara` (or `--pet capy`). The capybara lives on a riverbank with a hot spring: a grass bank along the bottom, a wide pool on the left that runs on past the left edge of the pane, with flat blue water, slow `~` ripples and one bright glint, a ring of rounded grey stones with a flat rock on the bank side, steam wisps over the water, two reeds and three yuzu bobbing on it, and a patch of mud on the bank. Its feet stand on the same row as the cat's paws and the dog's feet (3 + 68% of the rows), so cat, dog and capybara panes sit level.

## How it is drawn

Every frame, sitting included, comes from one capybara defined once as parts in `scripts/capy_parts.py`: a barrel body that bends and rolls, a big box-shaped head about a quarter of the body's length with a tall blunt muzzle, a small dark eye high and back on the head (a straight slit when shut), a nostril notch and a small rounded ear, and four legs with blunt dark feet. Proportions come from photo 028 (credits below) and the walk from Muybridge's Plate 746. A pose is a set of joint angles; the script renders each pose at the pet's size and `splice` writes the frames into `src/capybara_frames.rs`. Each terminal cell holds 2x3 pixels drawn with sextant glyphs (U+1FB00-U+1FB3B plus `▌▐█`), so the outline curves at three times the resolution of plain characters.

One band map shades all of it: a golden-tan coat (reddish-brown until the round-13 loop's round 12), darker along the back, the muzzle in the head's colour, legs in the body colour at the top that turn near-black toward the feet, and a paler belly when it rolls onto its back. Wet, the coat is a darker, duller brown. The light and dark looks use the same bands with their own colours. When it rolls in the mud the head turns over with the body, so the eye, ear and nostril stay where they belong on the rolled head.

Fonts without sextants: `TERM_PET_BLOCKS=half` draws it with half blocks instead. `--ascii` uses `#` and `%`, and `NO_COLOR=1` keeps the outline whole.

Sitting, it takes up 70-81% of the pane height, is never shorter than the cat, and is never clipped from 60x20 up to 120x40. It blinks every 4-8 seconds. In every pose (sitting, standing, grazing, lying, soaking) its back rises and falls as it breathes, twice every 3.2 seconds, and while it is awake an ear flicks every 3-7 seconds. Every look, whatever its fur pattern, keeps an open eye while awake; the dark look's eye has one light glint beside it.

![Walking, grazing, lying down, napping, soaking, stretching, a melon, the mud roll on its back, muddy after the roll, head turned to you, a chin scratch and a bird on its back, at 96x22](images/capybara-poses.png)

## What it does

It sits most of the time, and every 10-25 seconds does one of these:

- **Walk**: it stands up, walks along the bank with 16 leg frames to a stride, and sits back down. The body moves forward only when the leg frame changes, by one sixteenth of the stride, so a planted forefoot stays on its column; the legs change about 4.5 times a second and the pace eases in and out over 0.3 s. At the pool's edge and at the right margin it stops, stands for 0.2 s, then faces the other way (4-8 s, "*waddle waddle*").
- **Graze**: it stands with its head down in the grass, a green sprig at its mouth (4 s, "*munch munch*").
- **Lie down**: it lowers itself flat onto the grass and rests (8 s, "*flop*").
- **Nap**: it lies flat with its eye closed and z's drift up beside it (8 s, "*flop* Zzz..."). Any key or a drag wakes it ("Mrr? *stretch*").
- **Soak**: it walks to the hot spring and into the water, then settles in place: its back sinks into a low slope from behind the ears to the water and its whole head stays out, as a swimming capybara does. It soaks with a yuzu by its nose for 10 s, then climbs out dripping, shivers and walks back ("Hot spring time...").
- **Bird**: a small bird flies in, perches on its back, hops once and flies off ("Tweet!").
- Short ones (1-2 s): it **turns its head** toward you, **shakes its ears**, **stretches** (stands with its front legs forward and yawns, "*streeetch*"), **yawns** ("*yaaawn*") or **shivers** ("*brrr*").

Every change between sitting, standing and lying takes 0.8 s through 7 in-between frames, eased at both ends. The head going down to graze and back up, the stretch, and the swap to the swimming body when it wades in each pass through in-between frames too. Record any of them at real timing with `plans/r8/venv/bin/python -I scripts/capy_record.py [walk|getup|liedown|situp|lie|nap|graze|stretch|soak|roll]` (a sheet of frames every 62 ms in `plans/stills/capy-motion-<animation>.png`), or watch one with `scripts/capy_demo.sh <animation>`.

While it has guests it stays up and out of the water: it does not nap or soak, and a nap or soak in progress ends when a guest arrives.

To watch one now, start it with `CAPY_IDLE` set to `walk`, `graze`, `lie`, `nap`, `soak`, `bird`, `stretch`, `shiver`, `turn`, `shake` or `yawn`. It then does that idle a second after each time it sits down:

```
CAPY_IDLE=walk terminal-pet --pet capybara --solo
```

## Keys

- `f`: a watermelon slice (`\▓.▓/`) arcs in from the side it faces and it chews it: jaw moving, crumbs falling, "Mmm... melon!".
- `p`: a chin scratch. It lifts its chin, closes its eyes and blushes, and hearts float up ("Chin scritch ♥"). More presses make it last longer.
- `space`: the mud roll. It stands, lies down, tips onto its side and onto its back with its legs in the air, twitches, and rolls back onto its feet: seven poses held 0.45, 0.3, 0.25, 0.7, 0.3, 0.3 and 0.45 s, with one in-between frame at each jump. Then it gets up and sits with mud specks (`▒`) on its coat for a few seconds ("Mud roll!", then "Muddy and happy."). With neighbors around it also sends them a mud splash (see [Visits](Visits#mud-splash)).

The melon and the chin scratch happen where it is: sitting, standing or lying, it eats or gets scratched without getting up or sitting down first.
- `c` cycles its look ("I'm a yuzu today!"), `v` visits a neighbor, `i` opens the [info card](Controls#info-card), `q` quits.

The bottom line reads `[f] melon  [p] pet  [space] roll  [c] breed  [drag] scratch  [i] info  [q] quit`; with neighbors around, `[v] visit` takes the place of `[drag] scratch`.

## Mouse

Click = boop (its nose wiggles, "Mrrp?"). Drag = scratch: eyes closed, a blissed smile, hearts and a lean toward your hand; it never rolls over (that is `space`), and the info card counts the seconds as "Scratched". Scroll = its fur puffs up ("Fluff!"). `--no-mouse` turns all three off.

## Looks

Twelve looks (each one a set of five tones over the same body), in `c` order: brown, tan, dark, grey, pup (smaller), yuzu (a yuzu on its head), snowy (pale and sleepy-eyed), hat, bow, scarf, glasses and flower crown. Coats use different fill and fleck glyphs, so they stay distinct under `--ascii` and `NO_COLOR=1`. See the [Breed Gallery](Breed-Gallery#capybaras).

```
terminal-pet --pet capybara --breed snowy          # brown, tan, dark, grey, pup, yuzu, snowy, hat, bow, scarf, glasses, flower crown, random
terminal-pet --pet capy --breed "flower crown"
```

## Visiting

The capybara visits squids, cats and dogs, and they visit it. On its bank the guests line up on the grass to the right of the pool, beside the capybara; everyone shrinks only as much as needed to fit side by side.

![Three panes at the same ground line: the capybara, the dog and the cat, at 88x30 each](images/capybara-three-panes.png)

![The cat and the dog visiting the capybara: all three on the bank beside the hot spring](images/capybara-hosts-cat-and-dog.png)

What the capybara does when a neighbor sends something:

- A toy mouse from a cat: it watches the mouse go by and its ears twitch ("*watches the mouse*").
- Squid ink: it gets a splat ("Pfft! Bath time."), walks into the hot spring and sinks in to wash it off ("*washed clean*").
- A dog's bark: one ear flick and nothing more ("*ear flick*"); it never startles.
- Another capybara's mud splash: it sits there unbothered with mud flecks ("Mud? Nice.").

A capybara guest in someone else's scene reacts the same way, locally. Dragging across a capybara guest closes its eyes and makes it blush.

## Options

```
terminal-pet --pet capybara [--breed NAME] [--ascii] [--solo] [--no-mouse] [--seed N]
```

## Photo credits

The templates are traced from these photos (all allow derivatives):

- Sitting: [Capybara Sitting Sideways](https://commons.wikimedia.org/wiki/File:Capybara_Sitting_Sideways_(18114724916).jpg), Eric Kilby, CC BY-SA 2.0
- Standing and walking: drawn after Eadweard Muybridge, *Animal Locomotion* Plate 746, [Capybara Walking](https://commons.wikimedia.org/wiki/File:Animal_Locomotion_Pl.746_-_Capybara_Walking.webm) (1887, public domain), by `scripts/capy_walk.py`: a body about twice as long as it is deep, a long nearly level back, and an 8-frame lateral-sequence walk (near hind, near fore, far hind, far fore).
- Standing (earlier rounds, still used by the in-between poses): [Capybara and Pink Ipê trees, Encontro das Águas State Park](https://commons.wikimedia.org/wiki/File:028_Capybara_and_Pink_Ip%C3%AA_trees_in_Encontro_das_%C3%81guas_State_Park_Photo_by_Giles_Laurent.jpg), Giles Laurent, CC BY-SA 4.0
- Lying: [Capybara Resting](https://commons.wikimedia.org/wiki/File:Capybara_Resting_(21995770022).jpg), Eric Kilby, CC BY-SA 2.0
- Soaking and standing (round 9 reference): [Capybara swimming in Encontro das Águas State Park](https://commons.wikimedia.org/wiki/File:055_Capybara_swimming_in_Encontro_das_%C3%81guas_State_Park_Photo_by_Giles_Laurent.jpg), Giles Laurent, CC BY-SA 4.0
- On its back: the standing torso turned belly up and relit (no on-back photo allows derivatives).

## Round 9 notes

Standing, lying and soaking were reworked against the anatomy checklist (brick head, no neck, one arch over the hips, short legs, reddish coat) with a scripted judge (`scripts/capy_judge.sh`, a fresh headless Opus per round, 12 rounds per pose). Reference photos: Giles Laurent (028, 055, 073), CC BY-SA 4.0; Eric Kilby (Capybara Resting), CC BY-SA 2.0; walk timing from the CC0 Berlin zoo clip on Wikimedia Commons. Outcome: standing STUCK at r22 (best, 4 of 6 items met), lying STUCK at r11, soaking STUCK at r12; see `plans/JUDGE_LOG.md`.

## Round 12: the fault-finding panel

Rounds 11 and 12 rebuilt every frame from the parts in `scripts/capy_parts.py`. Round 12 is gated by a panel told to find faults: `scripts/capy_panel.sh "<what changed>"` commits the capybara sources, captures every frame at 96x22 through the `dump_panel` test into `plans/r12/round-<N>/`, and asks three fresh headless Opus judges with `scripts/capy_panel_prompt.txt`, which never names the animal. Each judge first sees one walk frame with no photo and answers `ANIMAL=<one word>`. Then it is told the owner rejected the drawing and sees each animation beside uncaptioned photos (photo 028 and Plate 746 for standing; the lying photos for lying and the roll; photo 028 and the swimming photo for wading in), and names at least the three worst faults per animation, each tied to a part (back, neck, head, face, legs, feet, coat) and rated major or minor. A round passes only when all three judges say capybara blind and rate no fault major in any animation. Before any round counted, the panel was calibrated (`--calibrate`): all three judges had to fail the round-11 and round-9 frames the owner rejected, and they did. `--judge-dir <folder>` judges a folder of dumps without committing or capturing. Every round is one line in `plans/r12/JUDGE_LOG.md`.

## Round 13: a worker/judge loop that keeps only measured gains

Round 13 replaced the round-12 panel with a loop that scores every change and keeps it only if the score falls (`scripts/capy_panel.sh`, work in `scripts/capy_panel.py`, files in `plans/r13/`). The judges are no longer made to name three faults per animation: each fresh headless Opus judge answers the blind `ANIMAL=` step, then per animation one `OVERALL=` line and zero or more `FAULT=<photos show> | <drawing shows> | <part> | <major or minor> | <confidence 1-5>`, then ranks the animations worst first. A second conversation per set (`scripts/capy_panel_filter.txt`) answers `CONFIRM` or `REJECT` for every major, and the score is the number of confirmed majors. The sitting animations are judged beside the Commons photo "Capybara Sitting Sideways".

- `--calibrate` runs the whole pipeline on the two sets the owner rejected (round 11, round 9); every judge must fail both before round 1 and after any prompt change. Both prompts are then frozen and their hashes logged on every line of `plans/r13/JUDGE_LOG.md`.
- `--baseline` scores the kept best.
- Each round builds three candidates from the kept best, each handed over with `--cand K "<fault>" "<change>"`: it refuses a parameter within 5% of a value an earlier discarded row tried, runs `capy_parts.py measure` (which also prints posture lines: spine length against standing, the hip's move between frames of sitting up and getting up), commits on branch `r13/r<N>-c<K>` and captures the frames.
- `--judge-round` judges the three; the lowest score is kept and `main` moved to it only if it is below the kept best's, all three judges named the animal and its posture failures are no more. Otherwise `main` stays. The next target is the animation most judges rank worst among those with a confirmed major.
- `plans/r13/results.tsv` has one row per candidate, `faults.tsv` the confirmed majors by how many judges named them, `state.json` the kept best and the 8-hour clock. `--status` and `--history [animation]` print them.

The run of 2026-12-11 and the night after (twelve rounds, 36 judged candidates, PASS in round 12 at 1:38 AM ET on 2026-12-12; baseline 15 confirmed majors):

| round | target | scores | kept |
| --- | --- | --- | --- |
| 1 | roll | 13, 12, 19 | candidate 2, 12: the tipping frames' far legs folded low behind the body |
| 2-4 | seated | 13-21 | none |
| 5 | seated | 14, 19, 11 | candidate 3, 11: the seated head a little nose-up, the forelegs slimmer, closer and in the coat's colour |
| 6 | roll | 21, 20, 15 | none: legs hanging across the belly read as dark smudges |
| 7 | roll | 15, 17, 21 | none: legs reaching out below the body read as an upright crouch |
| 8 | roll | 11, 17, 19 | none |
| 9 | roll | 8, 12, 15 | candidate 1, 8: the rolling head turns over gradually; the seated forelegs slim and set back under the chest |
| 10 | seated | 16, 5, 14 | candidate 2, 5: a longer, thinner seated foreleg at the chest's front edge, the hind foot just behind it |
| 11 | roll | 9, 24, 11 | none: the grazing head sunk into the grass read as a head with no neck; a pale grey-tan coat read too pale |
| 12 | roll | 0, 12, 7 | candidate 1, 0 (PASS): the coat a golden tan (`BROWN` 8A5E44, `LIGHT` CA9672), nothing else changed |

The first day stopped after round 7, 6 hours into its 8, when the daily usage guard refused further launches; the owner then let it run until 8 AM ET and it passed in round 12: all three judges named the animal blind and no major fault was confirmed in any of the ten animations. A set's total moves by about 5 confirmed majors on animations nobody changed (round 10's three near-identical sets scored 16, 5 and 14), so the passing 0 is one draw of three judges, not a proof that every set of judges would pass it. The passing strips are `plans/stills/capy-r13-<animation>-strip.png`. `scripts/capy_r13_report.py` writes the five tables of `plans/r13/REPORT.md`.
