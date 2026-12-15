# Code notes: `src/social/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `src/social/messages.rs`

| Symbol | Note |
| --- | --- |
| `send_thrown` | The squid's ink or a cat's toy mouse, flung at a guest in the scene and a neighbor; A guest of another kind in this scene is the local target |
| `send_bark` | A bark: guests of other kinds in this scene react at once, neighbors get `Msg::Bark` |
| `send_splash` | A mud splash: guests of other kinds in this scene react at once (a squid guest gets a brown cloud it puffs away), neighbors get `Msg::Splash` |
| `mud_cloud` | A brown mud cloud at column `x` that drifts off (not on the squid rng stream); a big, slow brown cloud that hangs around for a few seconds |
| `squid_splash` | The squid's reaction to a splash: a brown cloud that it puffs away with a jet |
| `splash_at` | A splash lands on `pid` (the host or a guest in this scene) |
| `drop_peer` | A neighbor is gone (quit or lost): bring guests / visitors home |
| `on_req` | Both set off at once: the lower pid keeps its trip, the other hosts |
