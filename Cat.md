# Cat

<p align="center"><img alt="A calico ASCII cat sitting on a rug in a cozy room, eyes closed with hearts floating above it after being petted" src="images/cat-pet.png"></p>

Run it with `terminal-pet --pet cat`. The cat lives in a cozy room: a rug, a window with a sunbeam, dust motes drifting in it (instead of bubbles), a plant on one side and a curtain on the other.

## Keys

`f` drops a treat (the cat watches it, bats it, eats it), `space` shines a laser dot (crouch, pounce, miss, then zoomies), `p` purrs, `c` cycles breeds ("I'm a black today!"), `v` visits a neighbor, `q` quits.

`i` opens the [info card](Controls#info-card) (age and session counts).

## Mouse

Click = boop ("Mrrp?"), drag = scratch (purring, hearts, a lean toward your hand, and the tail swings to the far side of the body when the pointer crosses it), scroll = ruffle ("Mrow~").

## What it does

- It rests, then walks sideways in short trips. Now and then it blinks, slow-blinks, flicks an ear, twitches its tail, stretches, grooms, looks around, or sneezes.
- Squid ink that lands on the cat leaves a dark splat on its fur. The cat sneezes ("Pfft!") and shakes it off.
- Pressing `space` while a squid is around also sends it a toy mouse.

## Breeds

Breeds differ by coat and markings, drawn with glyphs so they survive `--ascii` and `NO_COLOR`. Maine coon is bigger and shaggy with a bushy tail, sphynx is hairless with big ears, scottish fold has folded ears, persian has a flat face. See the [Breed Gallery](Breed-Gallery).

```
terminal-pet --pet cat --breed siamese   # tabby, black, calico, siamese, orange, tuxedo, gray, white, maine-coon, sphynx, scottish-fold, persian, random
terminal-pet --pet cat --breed random    # Picks a breed at launch (respects --seed)
```
