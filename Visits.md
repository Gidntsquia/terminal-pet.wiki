# Visits

<p align="center"><img alt="A calico cat hosting a purple squid; a small toy mouse runs along the floor toward the squid" src="images/cat-toy-mouse.png"></p>

## How pets find each other

Several pets on the same computer find each other automatically (no network, no setup; `--solo` turns it off). A squid, a cat, a dog and a capybara can all visit each other, each drawn as itself. Link sockets live under `terminal-pet`.

## Visits

Press `v`, or wait 20-30 minutes, and your pet swims or walks out the side of its terminal and shows up in another one in its own colors. It plays there for about 20 seconds, then goes home. Your terminal shows empty water (or an empty room) meanwhile. Press `v` again to call it back. After a visit, pets don't start another on their own for 10 minutes.

## Games

Play moves adapt to who is there: chase, paw/tentacle high-five, tag (ink, a toy mouse thrown by a cat, a bark from a dog, or a capybara's mud splash), and a color/breed flash chat.

## Messages

- A fed squid sometimes tosses a fish to a neighbor, and pets send bubble or mote streams across to each other.
- A squid that plays sends a little ink puff. If it lands on a cat, the cat gets a dark splat on its fur, sneezes ("Pfft!") and shakes it off.
- A cat that plays (`space`) sends a toy mouse: a small `~o` that skitters across the floor to the squid. The squid jerks away, puffs up and shows a `!`, and the mouse keeps running off-screen. Squids never send the mouse and cats never send ink.
- A dog that plays (`space`) with a neighbor around barks: a `BRK` message (`Msg::Bark`). A cat that hears it arches and puffs its tail ("Hsss!"); a squid jets off-screen and returns. A dog that gets a toy mouse chases it, and a dog that gets ink shakes it off. Dog guests arrive with `ARRD`; builds that do not know a tag ignore it.
- A capybara that rolls in the mud (`space`) with a neighbor around sends a mud splash: an `SPL` message (`Msg::Splash`). Capybara guests arrive with `ARRY` (`ARRC` was already the cat).

## Mud splash

What each pet does when a capybara's mud splash lands on it (also when the pet is a guest in another scene; a guest reacts locally):

- **Cat**: squints with a disgusted face, holds up a muddy paw and shakes it, with drops flying ("Ew, mud! *shake shake*").
- **Dog**: rolls over happily in it, then sits back up.
- **Squid**: a brown cloud blooms around it and it puffs it away with a jet ("Blub?! *puff*").
- **Capybara**: unbothered; it just sits there with mud flecks ("Mud? Nice.").

<p align="center"><img alt="A tabby cat squinting and shaking a muddy paw with drops flying, after a mud splash" src="images/capybara-splash-cat.png"></p>

<p align="center"><img alt="A red squid inside a brown mud cloud, saying Blub?! *puff*" src="images/capybara-splash-squid.png"></p>

A capybara receiving the other messages: a toy mouse makes it watch and twitch its ears, ink splats it and it sinks into its hot spring to wash, a bark gets one ear flick. See [Capybara](Capybara#visiting).

- Messages are rate limited, so repeated presses don't flood the neighbor.
