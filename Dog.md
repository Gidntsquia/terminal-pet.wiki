# Dog

<p align="center"><img alt="A golden retriever ASCII dog sitting in a backyard in front of a small doghouse, with a tree, a fence and a sun behind it" src="images/dog-golden.png"></p>

Run it with `terminal-pet --pet dog`. The dog lives in a backyard sized to the dog: a doghouse on the left whose door is taller and wider than the seated dog, a tree on the right whose crown rises above the dog's head with a flowering bush at its foot, a picket fence behind about half the dog's height, a sun (at least 5 rows) and a wide drifting cloud. The dog is as tall as the cat would be in the same pane (about 70% of the pane height, more in short panes) and is drawn in front of the props; nothing covers the footer, down to 60x20. Leaves and dust drift down instead of bubbles.

The default pose is a tall, front-facing sitting dog (head, chest, two front paws, tail curling out to one side) sized from the pane height like the cat and squid. It stands up to walk, sniff, dig, fetch and spin, then sits again. In every pose it is the same chibi dog as the seated one: the head is the seated head, cell for cell and at the same size, with the same big eyes (dark iris with a white shine), blush and small nose; the body is as bulky as the seated body; every leg is as thick as the seated front leg and ends in the same round paw. Leg length goes with the breed (dachshund and corgi short; german shepherd, dalmatian and poodle long). On the move it is a happy dog: an open grin with its tongue out, its tail held high and wagging, and a little bounce in each stride. It faces you when it stands still, sniffs or digs, and turns to a chibi profile when it walks, runs, fetches or spins: the same round head with one eye, one blush cheek, the seated ear, and a short snout that pokes out one or two columns and ends in the nose. Its eye keeps its white shine in every stride (it doesn't blink mid-run). When it stops it turns its head to you over about half a second, through a three-quarter view, instead of snapping from side to front, and stays on its feet until the head has turned. For a nap it stays where it sits, at its full size, and dozes there: dimmed, eyes closed, with Zzz above its head.

![Seated, standing still with a front face, and walking in profile](images/dog-seated-vs-standing.png)

![Stopping after a fetch: the head turns from side view through three-quarter to the front](images/dog-turns-to-face.png)

Only `p` plays a roll-over (a mouse drag never does: it is a seated scritch) of about 2.5 seconds, drawn pose by pose the way a real dog rolls: it lies down on its belly, flops onto one side with its legs out, twists onto its back (legs bent and tucked, never straight up; belly showing, head tipped back so the face is upside down, tongue out), flops onto the other side, stands up and sits back down. The whole roll is in chibi side view: one eye with its shine, the blush, the seated ear and the short snout, upside down on its back. Its eyes stay open through the roll, and the lying dog is the seated dog laid down: the same head, about as long nose to rump as the seated dog is tall. As it sits it turns its face to you.

![The roll-over, pose by pose, captured at 120x40](images/dog-roll-flipbook.png)

![Asleep in place: the seated dog, dimmed, eyes closed, with a z above its head, captured at 120x40](images/dog-nap.png)

## Side by side

Three equal panes (squid, dog, cat) and the dog at full width:

![Squid, dog and cat in three equal panes](images/dog-three-panes.png)

![The dog at full width](images/dog-full-width.png)

## Keys

`f` tosses a biscuit in an arc (the dog catches it, or picks it off the grass if it lands), `space` throws a ball (the dog fetches it, brings it back, drops it and wags; with a visitor present it also barks), `p` makes it wag hard and roll over once with hearts (extra presses add wag, not rolls), `c` cycles breeds ("I'm a corgi today!"), `v` visits a neighbor, `i` opens the [info card](Controls#info-card), `q` quits. Presses stack.

## Mouse

Click = boop (head tilt, "Arf?"), drag = scritch (wagging, a lean toward your hand, tongue out, hearts, no roll), scroll = ruffle (a whole-body shake-off, "Brrrr!"). `--no-mouse` turns all three off.

## What it does

- It rests and wags, then takes short walks. Now and then it blinks, sniffs the ground, digs a hole (that fills back in), naps where it sits (eyes closed, Zzz), scratches an ear, spins after its tail, or barks once ("Woof!"). It pants after play.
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

A dog visits cats and squids and they visit it; all three kinds can host each other. In a dog's yard the whole pane is the lawn and nobody shrinks while everyone fits side by side: a visiting cat stands on the grass beside the dog, about 3/4 of the dog's height, and may stand in front of the doghouse or tree; a visiting squid floats beside the dog at about the same size with all its tentacles showing.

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
terminal-pet --pet dog [--breed NAME] [--ascii] [--solo] [--nap] [--no-mouse] [--seed N]

`--nap` starts the dog already asleep (stays asleep until you feed, pet or click; ignored for other pets).
```
