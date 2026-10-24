# Capybara

<p align="center"><img alt="A brown ASCII capybara sitting on a grassy riverbank beside a steaming hot spring, with reeds, a ring of rounded stones and three floating yuzu" src="images/capybara-brown.png"></p>

Run it with `terminal-pet --pet capybara` (or `--pet capy`). The capybara lives on a riverbank with a hot spring: a grass bank along the bottom, a calm pool on the left with flat blue water, a few slow `~` ripples and one bright glint, a ring of rounded grey stones with a flat rock on the bank side, thin steam wisps rising and fading over it, two reeds and three yuzu bobbing on the water, and a patch of mud beside the pool. Its feet stand on the same row as the cat's paws and the dog's feet (3 + 68% of the rows), so cat, dog and capybara panes sit level.

It is a calm, round capybara: a barrel body, a blunt boxy snout, small ears, half-closed content eyes, a tiny nostril, whisker dots and a small smile. Seated, it is at least as tall as the cat (about 70-81% of the pane height) and is drawn in front of the props. It fits at 96x22 and 86x22 with the pool, reeds, footer and one-row hints, and scales down to 60x20 and up to 120x40.

![Seated, grazing, soaking, napping, a bird on its head, a melon, a chin scratch, the mud roll and sitting muddy, at 96x22](images/capybara-poses.png)

## What it does

It sits and blinks, and every so often does one of these (each one shows up within the first three minutes):

- **Graze**: it stands, puts its head down to the grass, its jaw moves and grass bits fly, and it takes a few slow steps ("*munch munch*").
- **Soak**: it walks to the hot spring and sits in it with only its head and back above the water, eyes closed, a yuzu bobbing by its nose and more steam rising, then climbs out dripping and walks back ("Hot spring time...").
- **Nap**: it flops onto its side, eyes closed, with z's above its head ("*flop* Zzz..."). Any key or a drag wakes it ("Mrr? *stretch*").
- **Bird on its head**: a small bird (`<°)` in flight) flies in, sits on its head, hops once and flies off ("Tweet!").
- It also yawns ("*yaaawn*") and looks left and right.

While it has guests it stays up and out of the water: it does not nap or soak, and a nap or soak in progress ends when a guest arrives.

## Keys

- `f`: a watermelon slice (`\▓.▓/`) arcs in from the side it faces and it chews it: jaw moving, crumbs falling, "Mmm... melon!".
- `p`: a chin scratch. It lifts its head, closes its eyes fully, smiles and hearts float up ("Chin scritch ♥"). More presses make it last longer.
- `space`: it waddles to the mud beside the pool, rolls in it (loaf, side, back, other side, belly, sit) and then sits with mud flecks on its lower body for a few seconds ("Mud roll!", then "Muddy and happy."). With neighbors around it also sends them a mud splash (see [Visits](Visits#mud-splash)).
- `c` cycles its look ("I'm a yuzu today!"), `v` visits a neighbor, `i` opens the [info card](Controls#info-card), `q` quits.

The bottom line reads `[f] melon  [p] pet  [space] roll  [c] breed  [drag] scratch  [i] info  [q] quit`; with neighbors around, `[v] visit` takes the place of `[drag] scratch`.

## Mouse

Click = boop (its nose wiggles, "Mrrp?"). Drag = scratch: eyes closed, a blissed smile, hearts and a lean toward your hand; it never rolls over (that is `space`), and the info card counts the seconds as "Scratched". Scroll = its fur puffs up ("Fluff!"). `--no-mouse` turns all three off.

## Looks

Twelve looks, in `c` order: brown, tan, dark, grey, pup (smaller), yuzu (a yuzu on its head), snowy (pale and sleepy-eyed), hat, bow, scarf, glasses and flower crown. Coats use different fill and fleck glyphs, so they stay distinct under `--ascii` and `NO_COLOR=1`. See the [Breed Gallery](Breed-Gallery#capybaras).

```
terminal-pet --pet capybara --breed snowy          # brown, tan, dark, grey, pup, yuzu, snowy, hat, bow, scarf, glasses, flower crown, random
terminal-pet --pet capy --breed "flower crown"
```

## Visiting

The capybara visits squids, cats and dogs, and they visit it. On its bank the guests line up on the grass right of the pool, beside the capybara; everyone shrinks only as much as needed to fit side by side.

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
