# Controls

<p align="center"><img alt="A calico cat being dragged across with the mouse; its tail is mid-sweep behind the body" src="images/cat-tail-drag.png"></p>

## Keys

| Key | Squid | Cat | Dog | Capybara |
|---|---|---|---|---|
| `f` | feed: a fish drops, the squid grabs it and puffs up | treat: the cat watches it, bats it, eats it | biscuit: tossed in an arc, caught or picked off the grass | melon: a slice arcs in and it chews it ("Mmm... melon!") |
| `p` | pet: eyes close, it blushes, hearts float up | purrs | wags hard and rolls over, hearts | chin scratch: head up, eyes closed, hearts ("Chin scritch ♥") |
| `space` | play: ink cloud and a dart across the screen | laser dot: crouch, pounce, miss, zoomies; sends a toy mouse to a squid | ball: fetch, bring back, drop, wag; with a neighbor around it barks (`Msg::Bark`) | mud roll: waddles to the mud, rolls, sits muddy; with a neighbor around it splashes (`Msg::Splash`) |
| `c` | fade to the next color | cycle to the next breed | cycle to the next breed | cycle to the next look |
| `v` | visit another pet, or call a guest/visitor home | same | same | same |
| `i` | info card: age and session counts (`i` or `Esc` closes it) | same | same | same |
| `q`, `Esc`, Ctrl-C | quit (`Esc` closes the info card first if it is open) | quit | quit | quit |

Presses stack: pressing keys together or repeatedly layers the reactions and makes them last longer.

## Mouse

| Gesture | What you see |
|---|---|
| Click | Boop: the pet dips and rebounds. The cat says "Mrrp?", the dog tilts its head and says "Arf?", the capybara wiggles its nose and says "Mrrp?". |
| Drag across the pet | Cuddle (squid), scratch (cat), scritch (dog), scratch (capybara): hearts, a lean toward your hand, closed eyes and a blush. The squid's tentacles curl; the cat purrs; the dog wags, leans toward your hand and sticks its tongue out, with no roll-over (that is `p`). The capybara closes its eyes in bliss and never rolls (that is `space`); a drag also wakes it from a nap. |
| Scroll over the pet | Ruffle: tentacles (or the cat's ears) shake. The cat says "Mrow~"; the dog shakes its whole body ("Brrrr!"); the capybara's fur puffs up ("Fluff!"). |

The cat's tail swings smoothly from one side of its body to the other, passing behind it, over about 0.4 seconds when the pointer crosses the body while you drag. It swings back when you let go. This also applies to a guest cat drawn in a squid's tank.

Mouse capture is on by default; `--no-mouse` keeps your terminal's own text selection.

## Info card

Press `i` with any pet to open a card over the scene; the pet keeps animating behind it and every key and mouse gesture still works. Press `i` or `Esc` to close it (`Esc` then does not quit).

<p align="center"><img alt="The info card over a golden dog: Dog · golden, Age 8s, Fed 1, Petted 2, Booped 0, Ruffled 0s, Scritched 0s" src="images/info-card-dog.png"></p>

| Row | What it counts |
|---|---|
| title | the pet kind and its color or breed (`Squid · red`, `Cat · tabby`, `Dog · golden`, `Capybara · brown`) |
| Age | time since you launched it: `42s`, `3m 12s`, `2h 14m 05s`, `1d 02h 14m 05s` |
| Fed | every accepted `f` press, stacked presses included |
| Petted | every accepted `p` press |
| Booped | every click that makes the pet react; rapid clicks it ignores are not counted |
| Ruffled | seconds the pet is reacting to the scroll-wheel ruffle |
| Cuddled / Scratched / Scritched | seconds the pet is reacting to a drag (squid / cat and capybara / dog) |

The footer always shows `[i] info` and the age without seconds (`age 0m 07s`, `age 2h 14m`, `age 1d 02h`). The counts are for this session only: nothing is written to disk, and every launch starts at zero. A guest's reactions in your scene do not count toward your pet. The card fits a 60x20 pane and works with `--ascii` (a `+-|` border) and `NO_COLOR=1`.

<p align="center"><img alt="The info card over a tabby cat at 80x24" src="images/info-card-cat.png"></p>

## Options

```
terminal-pet [--pet squid|cat|dog|capybara] [--ascii] [--solo] [--no-mouse] [--seed N] [--color NAME | --breed NAME]
```
