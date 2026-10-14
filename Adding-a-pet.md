# Adding a pet

The dog was added with this checklist, so every step points at the dog code that did it (line numbers are from the commit that added the dog; search for the names if they drifted). Everything the engine needs from a pet goes through the `Pet` trait in `src/pet.rs`. The squid is the original and stays off the trait.

1. **Create the files.** `src/<pet>.rs` holds state, timers, breeds and reactions (a child module of `app` via `#[path]`, so it can use app's private helpers); `src/<pet>_art.rs` holds the drawing. Dog: `src/dog.rs`, `src/dog_art.rs`. Declare the module next to `cat`/`dog` at the top of `src/app.rs`.
2. **Add the `Kind` variant.** `Kind` in `src/app.rs:32` (`Squid`, `Cat`, `Dog`) and the `Kind::pet()` / `Kind::ALL` entries in `src/pet.rs`. This is the only place besides `--pet` parsing and the arrive-message mapping that names the kind; engine code must not match on `Kind::Cat` or `Kind::Dog`. Check: `grep -n "Kind::Cat\|Kind::Dog" src/app.rs src/social.rs src/lib.rs src/art.rs` should show only the arrive mapping in `src/social.rs`.
3. **Implement `Pet`.** `impl Pet for DogPet` in `src/dog.rs:715` (`pub static DOG` at line 713; `breeds` 722, `geo` 728, `hints` 756, `foods` 809, `throws` 862). Required methods:
   - identity: `kind`, `name` (the `--pet` word), `breeds` (names in `c` cycle order; the index is the wire value);
   - state: `init`, `geo` (layout, uses `geo_dog` in `src/dog_art.rs:44`), `pick_idle`, `start_idle`, `update` (per-frame timers);
   - text: `msg_for`, `boop_msg`, `mote_chars`, `stream_char`, `hints` (bottom key line), `drag_label` (the info card's drag row, e.g. the dog's "Scritched") and `drag_verb` (the drag word in `--help` and the footer, e.g. "scritch");
   - reactions: `on_press` (f/p/space), `on_ruffle`, `foods` (default is the squid-style drop; the dog overrides it with a biscuit arc);
   - visits: `arrive_msg`, `throws` (what `space` sends), `on_mouse`, `on_ink`, `on_bark`, `guest_fit`; optional `stage` (the columns host and guests line up on; the dog uses the lawn between its doghouse and tree) and `visit_scale` (shrink everyone further so they fit that stage);
   - drawing: `offset`, `host_body`, `guest_body`, `draw_scene`, `draw_body`, `draw_fx`, `treat_glyph`.
4. **Write the art.** `src/<pet>_art.rs`: `draw_yard` (`src/dog_art.rs:79`, scene), `draw_dog` (`src/dog_art.rs:642`, body, used for host and guests, with the owner id for mouse hits), `draw_props`. Breeds must survive `--ascii` (blocks become `#%:.`) and `NO_COLOR` (colors are dropped), so markings need different glyphs, not only different colors.
5. **Wire `--pet` and `--breed`.** `src/lib.rs`: `--pet` is parsed in `src/lib.rs:86` from `Kind::ALL` and each pet's `name()`; `--breed` goes through `pet::parse_breed` and `pet::breed_list`; an unknown breed lists the choices; the squid keeps rejecting `--breed`. Add the pet and its breeds to `help()` (`breeds_of("dog")`).
6. **Add the arrive message.** `Msg::Arrive<Pet>(u8)` in `src/link.rs` with its wire tag (dog: `ARRD`), in `encode` and `decode` (`src/link.rs:24`, `:48`, `:77`); map it to the kind in `src/social.rs` (`Msg::ArriveDog` at `src/social.rs:433`). Unknown tags are ignored by older builds, so new tags are safe.
7. **Add a new visit message if the pet sends something new.** The dog's bark is `Msg::Bark` (tag `BRK`): `Pet::throws` returns `Throw::Bark`, `send_bark` (`src/social.rs:364`), `queue_in(In::Bark)` (`:460`) and the `In::Bark` handler (`:1055`); wire tag in `src/link.rs:56` and `:85`. If your pet only reuses mouse or ink, skip this step.
8. **React to every existing message.** For each of `Msg::Mouse`, `Msg::Ink`, `Msg::Bark` (and fish/bubbles) the pet needs behavior: `on_mouse` (`src/dog.rs:865`, dog chases it), `on_ink` (`:870`, dog gets a splat and shakes it off), `on_bark` (`:875`). And every other pet needs to react to the new message: the cat arches and puffs its tail (`on_bark` in `src/cat.rs:655`), the squid jets off-screen and returns (`App.scare`, `In::Bark` in `src/social.rs`). Guests of your kind in someone else's scene need `guest_body` and `guest_fit` (`src/dog.rs:891`). Add the pet to the guest-in-host paths (mouse, ink, bark are reacted to locally through `Guest.startle/splat/bark`).
9. **Idle behaviors.** Reuse `Behavior` values and take durations from `App::idle_duration` so the shared cadence applies. Never touch the squid rng stream from pet code.
10. **Unit tests.** Breeds in order, `c` cycle message, each key sequence, each reaction (see the tests at the bottom of `src/dog.rs`, and `msgs_round_trip` in `src/link.rs`), and wire round trips in `src/link.rs`.
11. **Headless capture check.** Run it in tmux and read the output:
    `tmux -L x new-session -d -x 120 -y 40 ./target/release/terminal-pet --pet dog` then `tmux -L x capture-pane -p`. Render images with `tmux capture-pane -e -p` and `scripts/ansi2png.py`. Also check `--ascii`, `NO_COLOR=1` and a resize. For visits run three terminals with a short `XDG_RUNTIME_DIR` (socket paths are limited to about 100 characters).
12. **Golden test.** `cargo test golden` (`src/art.rs:878`) must still pass: the squid is byte-identical. Also compare `capture-pane -p` of `--pet cat --seed 7 --solo` before and after your change; it must be unchanged.
13. **Docs.**
    - the wiki page `wiki/<Pet>.md` (structure of `Cat.md` and `Dog.md`);
    - a section in `Breed-Gallery.md` with one image per breed (`wiki/images/<pet>-<breed>.png`);
    - a hero image `docs/<pet>-pet.png` in the README row, and the README feature list;
    - `Controls.md` and `Visits.md` for new keys and messages;
    - links from `Home.md` and `Development.md`;
    - an AGENTS.md note naming the new files.
14. **Run the checks.** `cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --check`.
