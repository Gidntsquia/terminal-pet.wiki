# Squid

<p align="center"><img alt="A red-orange ASCII giant squid filling a terminal window, with hearts floating above it after being petted" src="images/squid.png"></p>

The squid is drawn procedurally to fit the window and is redrawn when you resize it. Run it with `terminal-pet` or `terminal-pet --pet squid`.

## Keys

Press `f` to feed, `p` to pet, `space` to play, `c` to fade to the next color, `v` to send your squid to visit another pet, and `q`, `Esc` or Ctrl-C to quit.

`i` opens the [info card](Controls#info-card) (age and session counts).

## Mouse

Click the squid to boop it, drag across it to cuddle it (hearts, a lean toward your hand, curling tentacles), and scroll over it to ruffle its tentacles. Visiting guests react in their own color. Mouse capture is on by default; use `--no-mouse` to keep your terminal's own text selection.

## What it does

- Tentacles sway, the body bobs, the eyes blink, and bubbles drift up past seaweed and waves.
- The squid rests, then swims sideways in short bursts to a new spot.
- Feeding drops a small fish from the top of the screen; the tentacles grab it and the squid puffs up.
- Petting closes its eyes, makes it blush, and sends hearts floating up.
- Playing makes it squirt an ink cloud and dart around the screen.
- Every so often it yawns, looks around, or lets out a small ink puff on its own.
- Feed, pet and play stack: pressing them together or repeatedly layers the reactions, adding more and lasting longer.
- When a cat's toy mouse runs past, the squid jerks away, puffs up and shows a `!`.

## Colors

Comes in eight colors: red, purple, blue, pink, green, gold, ghost and blue-ringed. Pick one with `--color`, or press `c` to fade to the next one while it runs. The default red is based on photos of real giant squid. See the [Breed Gallery](Breed-Gallery) for each one.

```
terminal-pet --color purple   # red, purple, blue, pink, green, gold, ghost, blue-ringed
terminal-pet --color random   # Picks a color at launch (respects --seed)
terminal-pet --ascii          # Draws without Unicode glyphs
NO_COLOR=1 terminal-pet       # Monochrome
```

Uses truecolor when the terminal supports it and falls back to 256 colors. `NO_COLOR=1` gives monochrome. Truecolor is used when `COLORTERM` contains `truecolor` or `24bit`. Minimum terminal size is 40x12; smaller windows show a "terminal too small" message.
