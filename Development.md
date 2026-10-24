# Development

The app is a Rust binary built on crossterm, ratatui and rand. `src/app.rs` is the shared state machine (`Kind::Squid|Cat|Dog|Capybara`; `src/cat.rs`, `src/dog.rs` and `src/capybara.rs` are child modules with breeds, timers and poses) (idle, feeding, petting, playing, idle behaviors), `src/art.rs` draws the squid and tank onto a canvas, `src/cat_art.rs` draws the cat and room, `src/dog_art.rs` draws the dog and yard, `src/capybara_art.rs` draws the capybara and riverbank, `src/social.rs`/`src/link.rs` handle visits, and `src/lib.rs` (`cli`) sets up the terminal and runs the ~16 fps loop.

## Build

```
cargo build --release     # binary at target/release/terminal-pet
```

## Release binary (Linux x86_64)

```
cargo build --release
tar czf terminal-pet-x86_64-linux.tar.gz -C target/release terminal-pet
```

Pushing a `v*` tag runs `.github/workflows/release.yml`, which builds and attaches the same tarball to a GitHub release.

## Tests

```
cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --check
```

## Colors

`NO_COLOR=1` gives monochrome. Truecolor is used when `COLORTERM` contains `truecolor` or `24bit`; otherwise colors are mapped to the 256-color palette. Minimum terminal size is 40x12; smaller windows show a "terminal too small" message.

## Module layout

- `src/app.rs`: the shared state machine (idle, feeding, petting, playing, idle behaviors).
- `src/art.rs`: `Canvas` and the squid and tank drawing.
- `src/social.rs` and `src/link.rs`: visits and messages between pets. `link.rs` has the `Msg` line format over Unix sockets.
- `src/cat.rs`: child module of `app`; cat breeds, poses and timers.
- `src/cat_art.rs`: cat and room drawing.
- `src/dog.rs`, `src/dog_art.rs`: the dog (breeds, poses, timers) and the yard.
- `src/capybara.rs`, `src/capybara_art.rs`: the capybara (looks, poses, idles, melon, mud roll) and the riverbank with the hot spring.
- `src/pet.rs`: the `Pet` trait every non-squid pet implements. To add a pet, follow [Adding a pet](Adding-a-pet).
- `src/lib.rs`: `cli()`. The bin is `terminal-pet` (`--pet`, squid by default).

## Golden test

The squid must stay byte-identical (golden test, `solo_seed_matches_old_build`). Never touch the squid's rng stream from cat, dog or capybara code; effects that aren't part of the squid's own animation use the separate `vrng`.

## Try it headlessly

```
tmux -L x new-session -d -x 120 -y 40 ./target/release/terminal-pet --pet cat
tmux -L x capture-pane -p       # add -e to keep colors
```

`scripts/ansi2png.py` renders a `capture-pane -e -p` dump to a PNG (needs Pillow); the screenshots in the wiki were made that way. To run two pets that talk to each other without touching your real ones, give both a short private `XDG_RUNTIME_DIR` (the socket path is limited to about 100 characters).
