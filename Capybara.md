# Capybara

<p align="center"><img alt="A brown capybara drawn in sextant blocks, sitting side-on on a grassy riverbank beside a wide hot spring with reeds, a ring of rounded stones and floating yuzu" src="images/capybara-brown.png"></p>

Run it with `terminal-pet --pet capybara` (or `--pet capy`). The capybara lives on a riverbank with a hot spring: a grass bank along the bottom, a wide pool on the left that runs on past the left edge of the pane, with flat blue water, slow `~` ripples and one bright glint, a ring of rounded grey stones with a flat rock on the bank side, steam wisps over the water, two reeds and three yuzu bobbing on it, and a patch of mud on the bank. Its feet stand on the same row as the cat's paws and the dog's feet (3 + 68% of the rows), so cat, dog and capybara panes sit level.

## How it is drawn

The body is traced from photos (credits below) into pixel templates by `scripts/trace_capy.py`: one each for sitting, standing, lying, soaking and lying on its back. Each terminal cell holds 2x3 template pixels drawn with sextant glyphs (U+1FB00-U+1FB3B plus `▌▐█`), so the outline curves at three times the resolution of plain characters. Its shape: a long, blunt, box-shaped head with the nose at the lowest front point and the muzzle curving down to it; the eye high and well back on the head; small rounded ears upright on top of the skull; a deep barrel body with the rump higher than the shoulder, and short thick legs.

The shading is worked out from the shape, not copied from the photo. The coat is one colour all over and the light comes from the upper front, so each template pixel gets a tone from how much it faces that light, the way a round barrel would: the back and the top of the head catch it (highlight), the flank turns away (shadow), and the belly and chin sit in the reflected light from the ground. Five tones per look (back, flank, belly, highlight, shadow) are dithered into each other, so the same shape can be relit or turned without redrawing it. The eye, ear and nostril are always dark.

Fonts without sextants: `TERM_PET_BLOCKS=half` draws it with half blocks instead. `--ascii` uses `#` and `%`, and `NO_COLOR=1` keeps the outline whole.

Sitting, it takes up 70-81% of the pane height, is never shorter than the cat, and is never clipped from 60x20 up to 120x40. While it sits it blinks every 4-8 seconds and its back rises and falls as it breathes.

![Walking, grazing, lying down, napping, soaking, stretching, a melon, the mud roll on its back, muddy after the roll, head turned to you, a chin scratch and a bird on its back, at 96x22](images/capybara-poses.png)

## What it does

It sits most of the time, and every 10-25 seconds does one of these:

- **Walk**: it stands up (2-3 frames), walks along the bank with a four-step leg cycle, turns round by facing the other way at the pool's edge and at the right margin, and sits back down (4-8 s, "*waddle waddle*").
- **Graze**: it stands with its head down in the grass, a green sprig at its mouth (4 s, "*munch munch*").
- **Lie down**: it lowers itself flat onto the grass and rests (8 s, "*flop*").
- **Nap**: it lies flat with its eye closed and z's drift up beside it (8 s, "*flop* Zzz..."). Any key or a drag wakes it ("Mrr? *stretch*").
- **Soak**: it walks to the hot spring and wades in, tilting forward as the bank slopes. It floats half under the water line with a yuzu by its nose for 10 s, then climbs out dripping, shivers and walks back ("Hot spring time...").
- **Bird**: a small bird flies in, perches on its back, hops once and flies off ("Tweet!").
- Short ones (1-2 s): it **turns its head** toward you, **shakes its ears**, **stretches** (stands with its front legs forward and yawns, "*streeetch*"), **yawns** ("*yaaawn*") or **shivers** ("*brrr*").

Every change between sitting, standing and lying takes 2-3 in-between frames.

While it has guests it stays up and out of the water: it does not nap or soak, and a nap or soak in progress ends when a guest arrives.

To watch one now, start it with `CAPY_IDLE` set to `walk`, `graze`, `lie`, `nap`, `soak`, `bird`, `stretch`, `shiver`, `turn`, `shake` or `yawn`. It then does that idle a second after each time it sits down:

```
CAPY_IDLE=walk terminal-pet --pet capybara --solo
```

## Keys

- `f`: a watermelon slice (`\▓.▓/`) arcs in from the side it faces and it chews it: jaw moving, crumbs falling, "Mmm... melon!".
- `p`: a chin scratch. It lifts its chin, closes its eyes and blushes, and hearts float up ("Chin scritch ♥"). More presses make it last longer.
- `space`: the mud roll. It stands, rolls onto its back with its legs in the air, rolls back onto its feet and sits with mud specks (`▒`) on its coat for a few seconds ("Mud roll!", then "Muddy and happy."). With neighbors around it also sends them a mud splash (see [Visits](Visits#mud-splash)).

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
