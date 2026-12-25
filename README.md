# Drift | Salvage Patrol

[![CI](https://github.com/Jesster58/drift/actions/workflows/ci.yml/badge.svg)](https://github.com/Jesster58/drift/actions/workflows/ci.yml)

A five-wave, real-time arcade shooter written in Blood. Dodge incoming fire, break drone formations, and steer under falling power cells. The same simulation runs live, one tick at a time, or inside tests.

For the graphical sequel, see [Drift II](https://github.com/Jesster58/drift-godot).

**[Download the Linux x86-64 release](https://github.com/Jesster58/drift/releases/latest)** · [Contributing](CONTRIBUTING.md)

## In flight

```text
  D R I F T    WAVE 1/5     SCORE 65      BEST 65
  HULL 3       SHIELD ON    AUTO ON       SQD  2/3
      .            .                        .
        <v>               .|       <v> .    <v>     .
        .            .
                       <v>
                                <v>
            .            . |                      .
       .      <v>               .            .
              .            .            .

                           |
                  .            .
             .                        .            .
                    .            .            .
  .                        |
                           v
                          (A)
  ------------------------>!<------------------------
  A D  steer    SPACE  fire    F  auto    P  pause
  v  enemy fire    >!<  dodge lane    +  shield
   PAUSED  t=66   P resume   N tick   A/D/Space step
```

On tick 66, the incoming missile is one row above the ship. Move left or right to dodge it.

## Fly now

Install [Blood](https://github.com/anomalyco/blood) 0.0.21 and give the game at least **55 columns by 22 rows**. Use a truecolor terminal for the intended palette.

```sh
git clone https://github.com/Jesster58/drift.git
cd drift
blood pkg fetch
blood run
```

Press **Enter** to launch and **F** for automatic fire. Sweep across the formation, pausing briefly in each occupied lane. Enemy squads bank into formation and shoot at your current lane. Steer away from the red `>!<` marks. From wave three, watch for a second shot from a wingman.

| Key | Action |
| --- | --- |
| Enter | Launch or fly again after a win or loss |
| A / D or left / right arrows | Steer one lane per input, subject to the tick rate |
| Space | Fire when the cannon is ready |
| F | Toggle automatic fire |
| P | Pause or resume |
| N | Start in step mode from the title, or advance one tick while paused |
| A / D / arrows / Space while paused | Perform the action and advance one tick |
| R | Restart from pause, victory or defeat |
| Q | Quit and restore the terminal |

A smaller terminal pauses the game. Enlarge it and press P. The best score lasts until you quit.

| Symbol | Meaning |
| --- | --- |
| `/A\` or `(A)` | Your ship, unshielded or shielded |
| `<v>` | One-hit drone, worth 10 points |
| `[W]` | Armored drone, worth 10 points after two hits |
| `v` and `>!<` | Enemy missile and its locked landing lane |
| `{A}` | Brief protection after taking a hit |
| `+` | Catch it for 25 points and a shield with double damage that absorbs one hit. Shields do not stack. |
| `\|` and `*#*` | Bolt and impact flash |

## See how it works

Start with [the illustrated code walkthrough](WALKTHROUGH.md). Its first demonstration reproduces an actual collision in 14 ticks. No editing required.

## Build and verify

Tested with Blood 0.0.21 on Linux. The terminal package is pinned in [package.lock](package.lock). A fresh checkout needs the matching toolchain, a native build toolchain and access to fetch the locked packages.

```sh
blood pkg fetch
blood test
blood test --engine native
blood check
blood lint main.blood world.blood view.blood drift_tests.blood
blood build --release
./drift
```

The file list scopes lint to Drift. An unrestricted lint also reports advice in the upstream terminal package. The executable runs directly without a compiler, package fetch, network service or external art files.

## License

The original code and game assets are available under the [MIT License](LICENSE). Third-party components retain their own licenses. See the notices folder in each Linux download.
