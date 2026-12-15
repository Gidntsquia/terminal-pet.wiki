# Code notes: `src/dog/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `src/dog/breeds.rs`

| Symbol | Note |
| --- | --- |
| `BREEDS` | Cycle order for `c` |

## `src/dog/pet.rs`

| Symbol | Note |
| --- | --- |
| `guest_drawn_x` | Column a guest is drawn centred on (a squid also jerks aside when startled) |
| `guest_span` | A guest's drawn width (columns, at the current scale), from the half that faces away from the dog: the measured half towards the dog can run into the dog's own cells |
| `SEAT_REACH` | How far (in seated widths, `seat_dims().0`) the seated dog reaches from its centre to the left (floppy ears and paws); the tail reaches a little further right |
| `DOG_REACH` | Half the seated dog's whole drawn width (ears, paws and tail), in seated widths |
| `squid_guest_size` | A squid guest's size factor (absolute, not relative to the host's) and height in rows: about 0.8 of the seated dog's height |
| `update` | no wander across the yard during an action or right after it: the dog sits a moment first, so e.g; a roll-over does not run on into a walk; side view while moving, spinning or rolling |
| `on_press` | toss from a random side; alternate catching it and letting it land; the ball lands where the dog can fetch it without covering the doghouse or running out of the pane |
| `on_mouse` | chase the toy mouse across the yard |
| `on_ink` | inked: a splat on the coat, shaken off |
| `on_bark` | another dog barks: tilt the head and bark back |
| `on_splash` | mud! roll in it happily, and wear the flecks a while |
| `guest_fit` | a visiting cat is smaller than the host and stands on the lawn; a visiting squid floats over the lawn, about 0.8 of the seated dog's height (as in the cat room) with all its tentacles above the grass |
| `guest_drift` | a guest between the doghouse and the dog keeps to its stretch of lawn: never over the house, never into the room the dog runs and fetches in |
| `visit_scale` | the dog and its guests keep their solo size while they fit side by side across the pane; only a crowd shrinks, and never below the engine's `target` |
| `host_x` | keep the seated dog on the pane with room for the guests on each side of it |
| `guest_x` | keep the guest (a squid's tentacle tips, a cat's tail included) on the open lawn, clear of the doghouse and of the seated dog; next to the house, leaving the standing dog the most room to play |
| `guest_body` | rolling in a capybara's mud splash |

## `src/dog/pose.rs`

| Symbol | Note |
| --- | --- |
| `dog_pose` | walks its bursts, and walks to the doghouse door and back out for a nap; boop: head tilt; stroke: wag and lean in; shake-off after ink, and the scroll ruffle; pet: wag hard, roll over |
| `dog_host_body` | Draw data for the host dog; face is carried in `dir` of the pose via spin sign; eyes stay open (the seated eye with its shine) through the whole roll-over |
| `lean_dir` | -1..1: which way a scritch leans the dog; a hand a little off center is a full lean |
