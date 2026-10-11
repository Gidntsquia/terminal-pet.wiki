# Controls

<p align="center"><img alt="A calico cat being dragged across with the mouse; its tail is mid-sweep behind the body" src="images/cat-tail-drag.png"></p>

## Keys

| Key | Squid | Cat | Dog |
|---|---|---|---|
| `f` | feed: a fish drops, the squid grabs it and puffs up | treat: the cat watches it, bats it, eats it | biscuit: tossed in an arc, caught or picked off the grass |
| `p` | pet: eyes close, it blushes, hearts float up | purrs | wags hard and rolls over, hearts |
| `space` | play: ink cloud and a dart across the screen | laser dot: crouch, pounce, miss, zoomies; sends a toy mouse to a squid | ball: fetch, bring back, drop, wag; with a neighbor around it barks (`Msg::Bark`) |
| `c` | fade to the next color | cycle to the next breed | cycle to the next breed |
| `v` | visit another pet, or call a guest/visitor home | same | same |
| `q`, `Esc`, Ctrl-C | quit | quit | quit |

Presses stack: pressing keys together or repeatedly layers the reactions and makes them last longer.

## Mouse

| Gesture | What you see |
|---|---|
| Click | Boop: the pet dips and rebounds. The cat says "Mrrp?", the dog tilts its head and says "Arf?". |
| Drag across the pet | Stroke: hearts, a lean toward your hand, closed eyes and a blush. The squid's tentacles curl; the cat purrs; the dog wags and leans in. |
| Scroll over the pet | Ruffle: tentacles (or the cat's ears) shake. The cat says "Mrow~"; the dog shakes its whole body ("Brrrr!"). |

The cat's tail swings smoothly from one side of its body to the other, passing behind it, over about 0.4 seconds when the pointer crosses the body while you drag. It swings back when you let go. This also applies to a guest cat drawn in a squid's tank.

Mouse capture is on by default; `--no-mouse` keeps your terminal's own text selection.

## Options

```
terminal-pet [--pet squid|cat|dog] [--ascii] [--solo] [--no-mouse] [--seed N] [--color NAME | --breed NAME]
```
