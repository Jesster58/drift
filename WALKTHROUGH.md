# Drift, from one row to a running arcade game

Read this alongside Zed. Open [the game loop](main.blood), [the simulation](world.blood), [the renderer](view.blood) and [the tests](drift_tests.blood). Use Ctrl+F to jump to each function name. The [original one-row lesson](lesson01.txt) is preserved as plain text so the compiler never sees two entry points.

## 1. Watch a real calculation happen

Run `./drift` from the project folder. At the title press **N**. You now control time. The counter below the ship should read **t=0**. Press **Space** once, then tap **N** thirteen times. Stop at the rows in this table.

| Tick | What you see | What happened in memory |
| --- | --- | --- |
| 0 | The first squad leader | The leader flies in from the left. The player starts in lane 8, row 15. |
| 1 | A bolt just above the ship | Space creates a bolt at row 14. Its cooldown starts at 4. |
| 5 | The bolt is at row 10 | Four updates have passed. The cannon could fire again. |
| 10 | The squad banks | The third drone reaches lane 4, row 3. The bolt reaches row 5. |
| 13 | The drone is about to cross the shot | The drone is in lane 7, row 2. The bolt is in lane 8, row 2. |
| 14 | A flash and 10 points | The bolt reaches row 1. Both objects become inactive and a power cell appears behind the flash. |
| 18 | The flash has faded | The gold plus is falling. Stay in lane 8. |
| 54 | The ship gains a shield | The cell reaches row 15. The score is 35. |

Press **P** to run in real time. Press **F** and steer. You can pause again at any moment. The counter resets at the start of each wave.

The last test in [drift_tests.blood](drift_tests.blood) repeats the opening through tick 14. You can watch the same event on screen and read the exact code that checks it.

## 2. Follow the call chain

The program has three jobs. The terminal supplies events and time, the simulation changes the world, and the renderer turns that world into text.

```text
main                      acquire and release the terminal
  play                    wait for input or the next 50 ms deadline
    press                 interpret a key
    advance               consume one set of controls
      step                change the world once
        salvage           age flashes and catch power cells
        shoot             use a free bolt slot
        impacts           check collisions after the bolts move
        fly / spawn       move each fighter along its own path
        impacts           check again after drone movement
        barrage           advance enemy missiles and launch volleys
    draw                  paint the new world onto the grid
    present / show        encode and send the changed cells
```

The loop paints at its top. After an update, the next pass shows the result before waiting for more input. In step mode, `press` calls `advance` directly. During live play, the clock calls it.

## 3. Read the Blood syntax through movement

Open [world.blood](world.blood) at `move_left`.

```blood
pub fn move_left(x: u64) -> u64 {
    if x == 0 { 0 } else { x - 1 }
}
```

- `pub fn` declares a public function. A helper marked `priv` stays internal.
- `x: u64` accepts an unsigned 64-bit integer. Subtracting one at zero would underflow, so the guard runs first.
- `-> u64` gives the result type. The last expression supplies the return value.
- The conditional works like a SQL CASE expression. It chooses a value. The caller decides where to store it.

The original lesson used 21 one-character positions. Each new sprite is three characters across. We use 17 lanes, indexed 0 through 16. Starting at lane 8 leaves eight lanes on either side. The player stays on row 15. Bolts move toward zero and drones move toward 15.

## 4. Understand the state before the loop

Find `World`. A struct groups fields into a single value. A field with a default can be omitted when constructing the value. For example, `World { phase: .Flying }` starts with three lives, an empty score, and all the normal defaults except the phase.

| Type | What it stores | Why it exists |
| --- | --- | --- |
| Phase | Title, Flying, Paused, Lost or Won | One value rules out incompatible states such as winning and losing simultaneously. |
| Body | Lane, row and strength | The shared position format for drones, bolts, cells and flashes |
| Controls | Left, right and fire flags | Both directions cancel, but steering and shooting can happen together. |
| World | Everything needed to simulate one flight | A test can run it with no terminal. |
| Session | World, pending controls, best score and quit flag | A restart can discard the flight and preserve the high score. |

In `[Body; 15]`, the semicolon separates the element type from the fixed length. In `[Body {}; 15]`, it repeats the default value fifteen times. Each slot has a stable index. Strength zero means free. A drone uses strength for hit points. A flash uses it for remaining frames.

A database analogy helps here. Think of the drone index as a key shared with the cell and flash arrays. When drone 2 dies, the code writes the flash into slot 2 and may write a cell into slot 2. Those are direct memory accesses. There is no lookup table or join to execute.

## 5. See ownership at the call site

Compare these two calls in [main.blood](main.blood).

```blood
step(mut s.world, s.keys)
draw(mut u.grid, s.world, s.best)
```

In the first call, `mut` grants exclusive access to change the world for the duration of the call. In the second, the grid can change and the world is borrowed for reading. Drawing twice cannot advance the game. The small types marked `@derive(Copy)` can be copied by value. For example, `let d = w.drones[j]` takes a snapshot of the drone before its strength changes.

The terminal has stricter ownership. Its host contains a linear guard. `play` borrows the host, then `h.close()` consumes it. Even when a read or write fails, control returns to `main` for cleanup. The `provide` block supplies terminal and operating-system capabilities. The `needs` list on `play` declares what that routine uses. The simulation has no such requirements.

## 6. Trace Space from keyboard to projectile

1. The host reads bytes into the same 1,024-byte buffer each time. The terminal decoder handles arrow sequences that span reads.
2. `press` maps Space to `s.keys.fire = true`. During live play this records intent for the next tick. Multiple taps in one tick collapse into one request.
3. `advance` passes the controls into `step` and clears them afterward. Auto-fire lives on the world so it remains on.
4. `step` moves old bolts before creating a new one. This gives a new bolt a full frame immediately above the ship.
5. `shoot` returns early when the cooldown is positive. Otherwise it fills the first unused slot and sets a four-tick cooldown. A manual shot during cooldown is ignored.

A tick lasts 50 ms, giving 20 updates per second. Four ticks between launches gives at most five shots per second. A bolt occupies rows 14 through 0 for 15 ticks. Shots launched on ticks 1, 5, 9 and 13 fit in four slots. By tick 17 the first slot is free. This is why the array length is four.

## 7. Resolve collisions in the right order

Find `impacts`. Each active shot checks the active drones for matching x and y. The first match consumes the shot. An unshielded hit removes one point of armor. A one-point drone disappears, adds ten points, starts a flash, and may drop a cell.

Consider this arrangement just before an update.

```text
row 6     <v>    drone moving down
row 7      |     bolt moving up
```

Moving both first would leave the drone on row 7 and the bolt on row 6. An equality test would miss the crossing. Drift moves the bolt, checks for impact, then moves the drone when due and checks again. The first check consumes the shot so a single bolt cannot deal damage twice.

The collision loop checks at most 4 × 15 pairs per pass. There are two passes per tick. At this scale a spatial index would add maintenance and memory costs for at most 120 simple comparisons.

## 8. Squadron flight and return fire

Each wave has three five-ship squads. Leaders enter at ticks 0, 48 and 96. The next four fighters follow three ticks apart. They sweep in from alternating edges, bank across the upper field and peel off toward individual lanes. Once assembled, the rows sway together. Flying past a coordinate never costs hull.

The first volley launches at tick 40. The lead shooter records your current lane. The projectile moves one row every two ticks and follows a straight path to that lane, even after you move. Look for the red warning below your ship. Steering one lane away is enough for a single aimed shot. From wave three, a second surviving fighter also fires straight down its own lane.

| Wave | Ticks between volleys | Seconds | Maximum shots per volley |
|---|---:|---:|---:|
| 1 | 32 | 1.6 | 1 |
| 2 | 28 | 1.4 | 1 |
| 3 | 24 | 1.2 | 2 |
| 4 | 20 | 1.0 | 2 |
| 5 | 16 | 0.8 | 2 |

Only a missile landing in the ship's lane can hurt you. A hit consumes the shield first, otherwise one hull point. Twelve ticks of protection prevent simultaneous hits from draining multiple lives. A charged shield doubles outgoing damage. The last squad of wave five escorts a six-hit flagship.

**Watch a dodge.** Start with N, press Space once and advance with N to tick 54. You have 35 points and a shield. Move left once, then press N thirteen times. At tick 68 the missile lands in your old lane and the shield stays on. Repeat the sequence without moving to see the shield absorb the hit.

## 9. Follow the renderer

Open [view.blood](view.blood) at `draw`. The board measures 55 × 22 cells. The renderer checks the terminal size before subtracting dimensions, then divides the spare space by two to center the board.

For a lane numbered 8, the left edge of the sprite is 2 + 8 × 3 = 26 columns from the board origin. The bolt is centered one column farther right. Two status rows sit above the playfield, so game row 0 maps to board row 2.

The drawing order is background, stars, salvage, drones, bolts, flashes, ship and overlays. Later layers can hide earlier ones. That explains why the cell exists during the first flash but becomes visible only as it fades. Pause leaves the board visible so you can inspect it.

The stars come from the tick counter and simple arithmetic. The HUD writes live numbers directly into cells with `terminal.put_u64`. The renderer repaints the in-memory grid on each requested frame. The terminal package compares frames and sends changes. Grid memory scales with terminal size. Game object storage stays fixed.

## 10. Understand timing and responsiveness

Find `play` in [main.blood](main.blood). A monotonic clock measures elapsed time. `h.read` waits for a key or a deadline, so the processor does not spin between frames. While flying, the next deadline advances by exactly 50 million nanoseconds. Advancing from the previous deadline avoids adding the rendering cost to each tick.

After a delay the loop performs at most three catch-up ticks. A longer delay resets the deadline. That trades elapsed-time accuracy after a stall for a fairer game when a computer wakes from sleep. Menus use a longer wait and redraw only when requested. Resizing below the minimum pauses a live game and clears pending actions.

## 11. Verify the complete flight

Run `blood test` to exercise the simulation. The tests cover both walls, staggered arrivals, dodging, simultaneous hits, shields, pause, restart, automatic fire, victory and the opening demonstration. Run `blood test --engine native` to check native execution too.

The full-flight test is a useful second way to watch the design. Its pilot follows the first active drone with continuous fire and steers away from imminent impacts. It supplies only normal controls to `step`. It has no way to teleport, award points or skip a wave. The test checks for victory and at least 750 points. It demonstrates that a complete run is possible under these rules.

For a repeatable terminal check, run `./drift`, press N, Space and thirteen N taps, then look for tick 14 and a score of 10. Resume with P, shrink the terminal, enlarge it, and confirm the game is paused. Quit with Q. The shell should return with normal typing and a visible cursor.

## 12. Know what is reusable

The input decoder, fixed-step timing, screen lifetime, palette helpers and drawing primitives can serve another terminal game. Packs, salvage, shields and scoring belong to Drift. The boundary is a useful place to start a future graphical renderer. A window could read the same World and draw sprites while the tests continue to exercise the same rules.

The deliberate limits are a fixed board, deterministic formations, keyboard repeat supplied by the terminal, and a session-only best score. The project stays small enough to follow from a keypress to the final screen update in three source files.
