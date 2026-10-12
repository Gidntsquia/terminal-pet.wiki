# Dog

<p align="center"><img alt="A golden retriever ASCII dog in a backyard with a doghouse, a tree and a fence" src="images/dog-golden.png"></p>

Run it with `terminal-pet --pet dog`. The dog lives in a backyard: a fence along the bottom, grass, a doghouse on one side and a tree on the other, with a sun and a drifting cloud. Leaves and dust drift down instead of bubbles.

The default pose is a tall, front-facing sitting dog (head, chest, two front paws, tail curling out to one side) sized from the pane height like the cat and squid. It stands up to walk, sniff, dig, fetch and spin, then sits again. Standing, it is drawn in the same cute style as the seated dog: the same big round head at the same size, a small round body with a light chest bib and stubby jointed legs, so it is as tall standing as sitting. On the move it is a happy dog: an open grin with its tongue out, its tail held high and wagging, and a little bounce in each stride. It faces you when it stands still, sniffs or digs, and turns to a profile (one eye, muzzle pointing the way it goes) when it walks, runs, fetches or spins.

![Seated, standing still with a front face, and walking in profile](images/dog-seated-vs-standing.png)

`p` plays a roll-over of about 3.4 seconds, drawn pose by pose the way a real dog rolls: it lies down on its belly, flops onto one side with its legs out, twists onto its back (legs bent and tucked, never straight up; belly showing, tongue out, a little leg wiggle), flops onto the other side, stands up and sits back down.

![The roll-over, pose by pose, captured at 120x40](images/dog-roll-flipbook.png)

## Side by side

Three equal panes (squid, dog, cat) and the dog at full width:

![Squid, dog and cat in three equal panes](images/dog-three-panes.png)

![The dog at full width](images/dog-full-width.png)

## Keys

`f` tosses a biscuit in an arc (the dog catches it, or picks it off the grass if it lands), `space` throws a ball (the dog fetches it, brings it back, drops it and wags; with a visitor present it also barks), `p` makes it wag hard and roll over with hearts, `c` cycles breeds ("I'm a corgi today!"), `v` visits a neighbor, `q` quits. Presses stack.

## Mouse

Click = boop (head tilt, "Arf?"), drag = scratch (wagging, a lean toward your hand, hearts), scroll = ruffle (a whole-body shake-off, "Brrrr!"). `--no-mouse` turns all three off.

## What it does

- It rests and wags, then takes short walks. Now and then it blinks, sniffs the ground, digs a hole (that fills back in), naps in the doghouse (only the head and tail show, eyes closed), scratches an ear, spins after its tail, or barks once ("Woof!"). It pants after play.
- A toy mouse from a cat makes it chase the mouse across the yard.
- Squid ink leaves a splat on its coat; the dog says "Pfft!" and shakes it off.
- Pressing `space` while another pet is around sends it a bark.

## Breeds

Eleven breeds: golden, lab (black), husky, corgi (visibly shorter legs), dalmatian, beagle, poodle (white), german shepherd, dachshund, bluey and bingo. Markings use different glyphs so they survive `--ascii` and `NO_COLOR`. See the [Breed Gallery](Breed-Gallery).

```
terminal-pet --pet dog --breed corgi    # golden, lab, husky, corgi, dalmatian, beagle, poodle, german-shepherd, dachshund, bluey, bingo, random
terminal-pet --pet dog --breed random   # Picks a breed at launch (respects --seed)
```

## Visiting

A dog visits cats and squids and they visit it; all three kinds can host each other. In a dog's yard a visiting cat is drawn smaller and stands on the lawn, and a visiting squid floats above the lawn between the doghouse and the dog, about 0.8 of the dog's height with all its tentacles showing.

![A golden dog hosting a calico cat](images/dog-hosts-cat.png)

![A golden dog hosting a red squid about 0.8 of its height](images/dog-hosts-squid.png)

A dog visiting a cat sits in the cat's room:

![A golden dog sitting in a tabby cat's room](images/dog-visits-cat.png)

The dog joins chase, high-five and tag. When you press `space` in a dog with a neighbor, it barks and the neighbor reacts. A cat arches and puffs its tail ("Hsss!"), a squid jets off-screen and comes back:

![A cat hops and puffs its tail at a bark](images/dog-bark-cat.png)

![A squid jets off to the side after a bark, then returns](images/dog-bark-squid.png)

A dog that gets a toy mouse from a cat chases it, and a dog that gets inked shakes it off:

![A dog running across the yard after a toy mouse](images/dog-chases-mouse.png)

![A dog with an ink splat shaking it off](images/dog-shakes-off-ink.png)

## Options

```
terminal-pet --pet dog [--breed NAME] [--ascii] [--solo] [--no-mouse] [--seed N]
```
