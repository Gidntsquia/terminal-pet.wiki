# Code notes: `src/`

What the comments that used to sit in these files said about the code as it is now, one line per symbol. See [[Development]] for the layout.

## `src/app.rs`

| Symbol | Note |
| --- | --- |
| the file | Animation state machine; No rendering here; `art` draws from this state |
| `State` | Key reactions are layered separately (`React`) |
| `Key` | The three stackable key reactions |
| `React` | A running reaction: seconds in, and total length (grows with repeat presses) |
| `Fish` | A fish on its way to the mouth; `born` is in feed-reaction time |
| `Flyer` | A thing flying sideways across the screen (tossed fish or ink puff) |
| `parse_color` | Case-insensitive color name lookup |
| `random_preset` | Preset picked by `--color random` for a seed |
| `Ptr` | A mouse event the app reacts to (left button only for Down/Up/Drag) |
| `PRESS_CAP` | Counted presses per key within `PRESS_WINDOW` seconds |
| `EXTEND` | Seconds a repeat press adds to a running reaction |
| `pet` | The pet trait object for this process; `None` for the squid |
| `init_color` | Set the starting preset; `announce` shows "I'm <name> today!" |
| `next_color` | Fade to the next preset (the `c` key) |
| `drag_label` | Info-card label for drag seconds: per pet via the `Pet` trait, "Cuddled" for the squid |
| `drag_verb` | The drag gesture as a verb ("cuddle" for the squid) |
| `card_title` | Info-card title: pet kind and color / breed, e.g; "Dog · golden" |
| `color_idx` | Current preset index (the target one while fading) |
| `flash` | 0..1 ring brightness: ramps in 0.3 s on pet/play, out at the end |
| `set_hit` | Record which body drew each cell in the frame just drawn |
| `who_at` | Like `owner_at`, but while a squid is ruffling its tentacles sway faster than the hit map refreshes, so accept a click within 2 cells of it |
| `pointer` | A mouse event at a cell; Misses (water, text, effects) do nothing |
| `count_press` | Seconds of unused window: true if the press counts (at most 5 per key per 3 s) |
| `count_slot` | Mouse gestures (3 = boop, 4 = stroke, 5 = ruffle) have their own caps so they combine |
| `press` | A feed / pet / play key press; repeats add and extend; Returns whether the press counted |
| `bump` | Start the reaction, or extend a running one; `need` = minimum seconds left |
| `spawn_x` | Where a spawned effect appears: the squid's resting center |
| `update` | Layered key reactions: each runs its own clock |
| `fish_age` | derived animation parameters |
| `offset` | (dx, dy) in cells: play dart offset plus idle bob |
| `scare_dx` | Sideways offset while the squid jets off-screen and back after a bark |
| `wander` | Horizontal offset in cells: rests, then drifts in a short burst |
| `lean` | Diagonal lean in columns per row; tilts toward the swim direction |
| `mouth_x` | Where the host squid's mouth is (columns) |
| `default_foods` | Food on its way to the host's mouth (the shared fall-and-eat path) |
| `host_body` | Draw data for the host squid |

## `src/art.rs`

| Symbol | Note |
| --- | --- |
| the file | Procedural drawing of the squid and its world onto a `Canvas` |
| `Palette` | A full body palette; `rings` > 0 means blue rings are drawn |
| `PRESETS` | Cycle order for the `c` key (random is not a preset) |
| `to_indexed` | 256-color cube index for an RGB value |
| `Geo` | Squid layout for a terminal size; Pure function of (w, h) |
| `narrow_eye_clamp` | The squid's eyes sit on the head edge, sized from head height |
| `Body` | Everything needed to draw one squid (the host's or a guest's) |
| `hints` | The bottom key hint line of the scene (without the info-card additions) |
| `frame` | A full frame: the scene from `render`, then the footer with `[i] info` and the age, and the info card when it is open; Kept apart from `render` so the squid scene stays byte-identical (golden test) |
| `CARD_H` | Rows and columns of the info card |
| `draw_card` | The `i` info card, centered over the scene: kind and breed, then the session stats |
| `draw_squid` | Draw the squid on a scratch canvas, then shear it (diagonal lean) onto `cv` |
| `draw_squid_upright` | mantle wobble: rows near the ruffle pointer shift sideways; mantle + fins; scaled by head height; pill-shaped shine, kept inside the oval; arms + 2 long tentacles; pointer columns in the unsheared drawing (the lean shear is applied afterwards) |

## `src/capybara.rs`

| Symbol | Note |
| --- | --- |
| the file | The capybara: variants, per-capybara animation state and the `App` methods that drive it; Drawing lives in `capybara_art`; Everything here only runs when `App::kind` is `Capybara` (or for a capybara guest's `Body`); `CapyPet` implements the shared `Pet` trait |
| `ROLL_TIMES` | Seconds each roll pose lasts: quick through the tip, a hold on its back |
| `ROLL_T` | Seconds the whole roll takes |
| `roll_start` | Seconds into the roll at which pose `i` starts |
| `MUD_T` | Seconds of mud flecks on the coat after a roll or a splash |
| `CHEW_T` | Seconds of chewing (three bites) |
| `BLINK` | Seconds a slow blink keeps the eye shut |
| `WALK` | Columns per second the capybara walks, at least (see `App::capy_pace`) |
| `WALK_FPS` | Walk frames per second at full pace: a stride of `WALK_N` frames in about 3.6 s |
| `GAIT_T` | Seconds the walk takes to reach its pace, and to slow to a stop |
| `GRAZE_WALK` | Columns per second while grazing |
| `DRAG_LEAN` | Lean (columns per row) toward a scratching hand |
| `Idle` | The capybara's own idles; Each rides on one of the shared `Behavior`s (so the shared loop, visits and stats see an ordinary idle) and keeps its own clock and length |
| `carrier` | The shared behaviour it rides on (one each, so the idle can be read back) |
| `length` | Seconds it lasts on its own clock (`None`: the shared `idle_duration` of its carrier); Walk is 4-8 s (drawn when it starts); the soak's 10 s are in the water |
| `SIL_T` | Seconds a change of silhouette takes (five in-between frames, eased) |
| `init_capy` | facing the pool on its left |
| `capy_pick_idle` | with guests on the bank it stays up, by them and out of the water |
| `capy_start_idle` | off toward the farther end first |
| `capy_end_idle` | Ends the running idle: the shared loop sees its clock run out on the next frame and sets the next idle time itself |
| `capy_home` | The column the capybara sits at when nothing calls it elsewhere |
| `capy_walk_range` | Columns the standing capybara's centre can walk between: from where its snout meets the pool's edge to where its rump meets the right margin |
| `wade_x` | Where the wading capybara stands: it walks from the pool's edge (`edge`) to the middle of the pool over the first `art::WADE_IN` of the wade, then settles there |
| `wade_rate` | How fast the wade moves on per second: at walking pace while it walks in or out, then over `art::SETTLE_SECS` while it settles into the water or rises out of it |
| `pool_x` | Where the capybara soaks: its soaking body over the middle of the pool |
| `capy_frame_cols` | Columns the body moves on per walk frame |
| `capy_pace` | Walk frames per second for a wish of `speed` columns per second: the full walk shows `WALK_FPS` frames a second (more on a pane so small that this would be under `WALK` columns a second), slower wishes (grazing) in proportion |
| `capy_target` | Where the capybara wants to be, how fast it goes there and which silhouette it wants once there; it walks there standing, lies down, and flops over from lying |
| `capy_blinking` | A slow blink: the eye shuts for `BLINK` s every 4-8 s; The gaps come from a hash of the blink count, so the shared rng stream is never drawn from |
| `capy_sil_toward` | Moves the silhouette toward `want`: a change runs over `SIL_T`, and turns back if the wish changes halfway; a third wish: carry on to `b` first |
| `capy_update` | an ear flick every 3-7 s, the gaps from the capybara's own generator (xorshift), so the shared rng stream is never drawn from; its own idles keep their own clock |

## `src/capybara_art.rs`

| Symbol | Note |
| --- | --- |
| the file | Capybara and riverbank drawing (step 4 of the wiki's Adding-a-pet.md: `src/<pet>_art.rs`) |
| `SUNK` | A submerged body: a deeper blue than the water, with a little of its own colour |
| `DRIP_SECS` | Seconds the capybara drips after climbing out of the pool |
| `g` | `unicode` normally, `ascii` under `--ascii` (for glyphs `asciify` would turn into `?`) |
| `draw_capy` | Paint the capybara's body on `sc` (a scratch canvas the size of the pane) |
| `draw_capy_dropped` | `draw_capy` with each screen column taken down by `drop` rows (see `Sprite::drop`) |
| `ruffle_puffs` | Fur puffs where the scroll wheel ruffles it |
| `draw_capy_into` | the water line: everything below it is under water; In its own pool the capybara also drops into the water so only the back and head stay above it |
| `WALK_FRAMES` | Walk frames in one stride |
| `roll_sils` | The roll-over's silhouettes, frame by frame (for tests) |
| `hush` | Tests: keeps the shared idle timer from starting an idle during a check |

## `src/cat.rs`

| Symbol | Note |
| --- | --- |
| the file | The cat: breeds, per-cat animation state and the `App` methods that drive it; Drawing lives in `cat_art`; Everything here only runs when `App::kind` is `Cat`; `CatPet` implements the shared `Pet` trait and routes the engine to the methods below |
| `Pat` | Coat marking style; Markings are drawn with glyphs as well as color |
| `BREEDS` | Cycle order for `c` |
| `parse_breed` | Breed index for `--breed NAME`; `Err(true)` is random |
| `random_breed` | Breed picked by `--breed random` for a seed |
| `CatState` | Per-cat animation timers that the squid does not have |
| `CatPose` | Everything about the cat's pose that is not already in `Body` |
| `init_cat` | Switch this process to the cat (call right after `App::new`) |
| `cat_motes` | Dust motes drifting up through the sunbeam |
| `cat_dx` | Horizontal play offset: pounce lunge, then zoomies across the screen |
| `laser_pos` | The red laser dot (cell coordinates) while it is on screen; it stops, the cat pounces; missed: it skitters away |
| `cat_pose` | shaking the ink off; treat: watch it fall, bat it, eat it; laser dot, pounce, zoomies |
| `cat_host_body` | Draw data for the host cat |
| `on_ink` | inked: dark splat on the fur, sneeze, shake it off |
| `on_bark` | arch up and puff the tail |
| `on_splash` | mud on a paw: hold it up, shake it, pull a face |

## `src/cat_art.rs`

| Symbol | Note |
| --- | --- |
| the file | Procedural drawing of the cat and its cozy room |
| `geo_cat` | Cat layout for a terminal size; `mh` is the head, `hh` the chest, `al` the rest |
| `Look` | Coat colors (blended while fading between breeds) plus the pattern/shape breed |
| `look_of` | cats do not glow: `body.bright` (the squid light pulse) is ignored |
| `fur` | Fur glyph and color for a cell of a body part |
| `draw_cat` | tail (behind the body); right paw: rests, bats a treat, or washes the face; a muddy paw held out to the side, shaken hard; ears first (behind the head); forehead M for tabbies; slit pupil follows the gaze |
| `draw_cat_into` | Copy a cat drawn on a scratch canvas into the scene, shearing it about the feet |
| `beam_at` | Sunbeam span (columns) at a row |

## `src/dog.rs`

| Symbol | Note |
| --- | --- |
| the file | The dog: breeds, per-dog animation state and the `App` methods that drive it; Drawing lives in `dog_art`; Everything here only runs when `App::kind` is `Dog`; `DogPet` implements the shared `Pet` trait and routes the engine to the methods below |
| `TOSS_CATCH` | Marker in `Fish::from.1`: the biscuit is tossed to be caught in the air |
| `TOSS_LAND` | or tossed to land on the grass |
| `PLAY_LEN` | Seconds the dog fetches the ball for |
| `CHASE_T` | Seconds the dog chases a toy mouse |
| `DRAG_LEAN` | Shear (columns per row above the feet) of a scritched dog at full lean, like the cat's |
| `TURN_T` | Seconds the head takes to turn from the side view to the front face after stopping |
| `DogState` | Per-dog animation state that the squid does not have |
| `DogPose` | Everything about the dog's pose that is not already in `Body` |
| `happy_on_the_move` | The default idle pose is sitting, facing the viewer; the dog gets up (side view) to walk, sniff, dig, fetch, spin or roll; A happy dog on the move: panting smile, tongue out, tail wagging |
| `RollPose` | The hand-drawn poses of the `p` roll-over, played in this order after the seated pose |
| `ROLL_TIMES` | Seconds in each roll pose, in order; Down and up take their time; the roll itself (side, over the back, other side) is one quick, continuous flop with only a short wiggle belly-up, so nothing stalls in the middle |
| `ROLL_LEN` | Whole roll-over (about 2.55 s) |
| `roll_pose` | The roll pose being shown and how far through it (0..1), or None when not rolling |
| `roll_at` | Flipbook position (`DogPose::roll`) at `st` seconds into a pet reaction: pose index + 1 plus the progress through that pose; 0 when not rolling |
| `window` | Smooth in at `a`, out at `b` (each over `r` seconds) |
| `init_dog` | Switch this process to the dog (call right after `App::new`) |
| `dog_start_asleep` | Start asleep in the doghouse (`--nap`) |
| `dog_start_idle` | the hole opens just ahead of the front paws |
| `dog_motes` | Dust motes and seeds drifting through the yard |
| `dog_update` | nap: walk to the door, stay in, walk out; the hole fills back in after a while; the ball is over: pant for a while; facing: follow the direction of travel, or the biscuit |
| `dog_play_dx` | Where the dog's play offset is (cells): runs to the ball, picks it up, brings it back |
| `dog_seat_dx` | Offset of the dog's resting spot: the idle drift, the guest layout shift and the walk off screen, kept so the seated dog (paws and haunches) is clear of the doghouse |
| `house_left` | First column clear of the doghouse |
| `guest_left` | First column the standing dog may reach on the left past a guest (a floating squid, a cat on the lawn) between the house and the dog, or past the house without one |
| `dog_extent` | Leftmost and rightmost columns of the dog drawn as `body` (without `clear_dx`), measured past the pane edges by probing it shifted back into view; the unshifted drawing answers both edges when the dog is in view: draw it once |
| `ball_shift` | Columns a ball at play offset `ball_dx` must move (right +, left -) so the dog fetching it (running there, then nose down at it) stays clear of the doghouse and inside the pane; the house always wins |
| `measure_guests` | Measure how wide each guest is drawn: the columns left of the dog that change when the guest is taken out of the scene; Keeps the widest seen per kind and pane size |
| `measure_guest` | the dog may stand somewhere else once the guest is gone (it keeps clear of guests): only columns left of the dog in both scenes count |
| `dog_keep_clear` | drift back toward no push while walking, never out of the allowed range |
| `yard_range` | The range of pushes (columns, right +) that keep the dog drawn as `body` (without `clear_dx`) clear of the doghouse, a guest, the tree and the right edge, in that order |
| `ball_pos` | The thrown ball in cell coordinates while it is on screen and not in the mouth; bounce and roll a little further; dropped at the feet |

## `src/dog_art.rs`

| Symbol | Note |
| --- | --- |
| the file | Dog and backyard drawing (step 3 of the wiki's Adding-a-pet.md: `src/<pet>_art.rs`); The dog is a side view built from ellipses in a local frame: `u` runs forward along the facing direction (columns), `v` runs up from the feet (rows) |
| `draw_stand` | The standing dog; `side` draws the head in profile, else the seated front face; turning to face the viewer: the whole body narrows with the head (three-quarter); front legs: dig alternates them backwards |
| `inside_body` | The napping dog: only its head, at the bottom of the door opening (chin on the house floor), eyes closed, body hidden behind the wall |
| `draw_zzz` | Zzz drifting up from the napping dog's head |
| `edge_pass` | Soft darker rim (`▒`) on cells that border empty space, like the cat's gray edge |
| `draw_dog_into` | walking into the house hides the body behind its walls and roof; asleep inside, only what the door frames shows; a scritch leans the whole dog toward the hand, sheared about its feet as the cat is |
| `mouth_pos` | Where the dog's mouth is (cell coordinates), for biscuits and the ball; the profile snout pokes out toward the way the dog faces |
| `draw_props` | a dog guest in a cat/squid room carries no props of its own; grass in front: tufts over the bottom row of the paws so they sink into the lawn |

## `src/lib.rs`

| Symbol | Note |
| --- | --- |
| `cli` | Run the pet, reading `--pet` (squid by default) and the other flags |
| `pet_names` | `squid, cat, dog`: the names `--pet` accepts |
| `all_breeds` | Every pet's breeds, for the `--breed` missing-value message |

## `src/link.rs`

| Symbol | Note |
| --- | --- |
| the file | Local-only datagram link between pets: one Unix socket per process in a private (0700) directory; Any setup problem means "run solo" |
| `open` | Join the local link, or `None` (run solo) if it can't be set up safely |
| `open_in` | On failure `link` drops here and removes the socket file |
| `send` | Left over from a dead process |

## `src/pet.rs`

| Symbol | Note |
| --- | --- |
| the file | The `Pet` trait: everything the shared engine (`app`, `social`, `art`, `lib`) needs to know about a non-squid pet; Each pet implements it in `src/<pet>.rs` (state, timers, reactions) and `src/<pet>_art.rs` (drawing) |
| `Throw` | What a pet sends to a neighbour on `space` (the squid sends ink) |
| `name` | Name used by `--pet` |
| `breeds` | Breed names in `c` cycle order; the index is the wire value in `Msg::Arrive*`/`Color` |
| `init` | state and timers; Set up pet-specific state right after `App::new` |
| `geo` | Layout for a terminal size and scale |
| `pick_idle` | Choose the next idle behavior |
| `start_idle` | An idle behavior just began |
| `update` | Per-frame pet timers (after the shared ones) |
| `msg_for` | messages shown on screen |
| `mote_chars` | Glyphs for dust, bubbles and the like that drift in this pet's scene |
| `stream_char` | Glyph of the bubble stream another pet sends |
| `hints` | Bottom key hint line |
| `drag_label` | Info-card label for seconds of drag on this pet ("Scratched"); the squid's is "Cuddled" |
| `drag_verb` | The drag gesture as a verb for `--help` and the footer ("scratch") |
| `on_press` | A counted feed / pet / play key press (the shared code has already set the message) |
| `on_ruffle` | Mouse scroll (ruffle) on the pet at a cell |
| `foods` | Positions of treats in flight (cell coordinates) |
| `arrive_msg` | Wire message announcing a guest of this pet with a breed index |
| `throws` | What `space` sends to neighbours |
| `on_mouse` | A toy mouse ran past the host; `dir` is its direction |
| `on_ink` | Ink hit the host at `ox` cells from its centre |
| `offset` | drawing data and drawing |
| `guest_fit` | Size factor and row shift for a guest of kind `guest` visiting this pet's scene, so e.g; a visiting cat is smaller than the dog and stands on the lawn |
| `stage` | Columns (left, right) of the scene that the host and its guests line up on, evenly spaced, e.g; the dog's lawn between the doghouse and the tree; The whole pane by default |
| `visit_scale` | Size factor everyone shrinks to with guests visiting, given the engine's `target` (from the pane width), so e.g; the dog and its guests fit on the lawn; `target` by default |
| `host_x` | Column the host settles at during a visit, given its evenly spaced slot `x`, so e.g; the full-size dog stays on the pane; `x` by default |
| `guest_x` | Column a guest of kind `guest` settles at, given its evenly spaced slot `x`, so e.g |
| `guest_drift` | How far (columns, right +) a guest of kind `guest` settled at `x` may drift during a play move, given the move's `dx`, so e.g; a squid in the yard stays on the lawn |
| `draw_scene` | Draw the background scene |
| `draw_fx` | Draw this pet's props in flight (treats, ball, laser dot...) |
| `treat_glyph` | Glyphs of a treat tossed to a neighbour |
| `pet` | The pet behind this kind; `None` for the squid, which has its own code path |
| `ALL` | Every kind, squid first |
| `breed_names` | Color / breed names of this kind |
| `breed_list` | `"a, b, random"` for `--breed` messages |
| `parse_breed` | Breed index for `--breed NAME`; `Err(())` means random; a name matches however its words are joined: "maine-coon", "maine coon", "maine_coon" |
| `random_breed` | Breed picked by `--breed random` for a seed |

## `src/social.rs`

| Symbol | Note |
| --- | --- |
| the file | Visits, messages between pets, the shared-window layout and play moves; Pure state logic: sockets live in `link`, drawing in `art` |
| `LEAVE_T` | Seconds to swim out of / into a window |
| `SEND_GAP` | Minimum seconds between sent fish, and between sent ink puffs |
| `BARK_T` | Seconds a pet reacts to a bark |
| `SPLASH_T` | Seconds a pet reacts to a mud splash |
| `SCARE_T` | Seconds a squid spends jetting away from a bark |
| `Fx` | Per-squid play offsets for the current move |
| `VISIT_MIN` | Own-visit interval (seconds) and cooldown after any visit |
| `jerk` | Sideways jerk (cells) of a startle |
| `enable_social` | Turn on visits and messages for this process |
| `shutdown` | Tell neighbors we are going (quit): guests are sent home, hosts drop us |
| `geo_full` | Unscaled layout of this process's own pet |
| `margin` | Cells beyond the window edge where a squid is fully out of sight |
| `home_ox` | Host squid's extra horizontal offset while swimming out of / into its window |
| `visit_key` | The `v` key |
| `after_press` | Called after a counted feed / space press: maybe send something to a neighbor |
| `update_flyers` | the mouse keeps running off-screen |
| `social_update` | Neighbors that stopped talking are gone |
| `order` | Left-to-right layout: `None` is the host, `Some(i)` is `guests[i]` |
| `guests_update` | Drop guests whose home went quiet; Shrink so everyone fits; ease about 0.7 s |
| `bark_at` | A bark lands on `pid` (the host or a guest in this scene) |
| `ink_at` | Squid ink lands on `pid`: pets get a splat and react; a squid is just inked |
| `move_events` | the cat's turn: it throws the toy mouse |
| `timers_update` | Involved in a visit (as guest or host): no own visit for the cooldown after it |
| `guest_fit` | Size factor and row shift for a guest of kind `k` in this pet's scene |
| `mv_fx` | Where participant `i` is in the current play move |
| `g_floor` | Row the toy mouse runs along (the floor, just above the status lines) |

## `src/stats.rs`

| Symbol | Note |
| --- | --- |
| the file | Kept in memory only (nothing is written to disk), shown on the `i` info card and as the age in the footer |
| `Stats` | Counters for one session; everything starts at 0 on launch |
| `update` | Frame update: `ruffling` is whether the ruffle effect is active this frame |
| `long` | `42s`, `3m 12s`, `2h 14m 05s`, `1d 02h 14m 05s` (seconds rounded down) |
| `secs` | Seconds for a gesture total: whole seconds rounded to nearest, `42s` / `3m 12s` / `1h 02m 03s` |
| `short` | Footer age: `0m 07s` under an hour, `2h 14m`, `1d 02h` past a day |

## `src/util.rs`

| Symbol | Note |
| --- | --- |
| the file | Small helpers the pets' state and drawing code share |
| `hash` | A repeatable pseudo-random number for a cell; `seed` picks an independent pattern |
| `ease` | Smoothstep of `x` clamped to 0..1 |
| `smooth` | Smoothstep of `x` between `a` and `b` |
| `tri` | A half sine bump over `a..b`, zero outside it |
| `shade` | `c` lightened for positive `k` and darkened for negative `k`; `strength` is how far a `k` of 1 goes toward white and a `k` of -1 toward black |
