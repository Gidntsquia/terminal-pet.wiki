# Development

The app is a Rust binary built on crossterm, ratatui and rand. `src/app.rs` is the shared state machine (`Kind::Squid|Cat`; `src/cat.rs` is its child module with breeds, cat timers and poses) (idle, feeding, petting, playing, idle behaviors), `src/art.rs` draws the squid and tank onto a canvas, `src/cat_art.rs` draws the cat and room, `src/social.rs`/`src/link.rs` handle visits, and `src/lib.rs` (`cli`) sets up the terminal and runs the ~16 fps loop.

## Build

```
cargo build --release     # binaries at target/release/terminal-pet and target/release/squid-pet
```

## Release binary (Linux x86_64)

```
cargo build --release
tar czf terminal-pet-x86_64-linux.tar.gz -C target/release terminal-pet squid-pet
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
- `src/lib.rs`: `cli()`. The bins are `terminal-pet` (`--pet`) and `squid-pet` (squid only).

## Golden test

The squid must stay byte-identical (golden test, `solo_seed_matches_old_build`). Never touch the squid's rng stream from cat code; effects that aren't part of the squid's own animation use the separate `vrng`.

## Try it headlessly

```
tmux -L x new-session -d -x 120 -y 40 ./target/release/terminal-pet --pet cat
tmux -L x capture-pane -p       # add -e to keep colors
```

`scripts/ansi2png.py` renders a `capture-pane -e -p` dump to a PNG (needs Pillow); the screenshots in the wiki were made that way. To run two pets that talk to each other without touching your real ones, give both a short private `XDG_RUNTIME_DIR` (the socket path is limited to about 100 characters).
