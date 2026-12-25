# Contributing

Start with the [walkthrough](WALKTHROUGH.md) and the [build instructions](README.md). For gameplay changes, include a short sequence of keys, the tick where the behavior changes and what you expected to see. A failing regression test makes the problem easier to review.

Keep each change focused. Preserve the deterministic step mode, keep rendering separate from simulation and explain any change to the opening shot at tick 14 or shield pickup at tick 54. Please keep generated binaries, caches and personal settings out of commits.

Run `blood test --engine native`, `blood check`, `blood lint main.blood view.blood world.blood drift_tests.blood` and `blood build --release`. For display changes, check a 55 × 22 terminal, resize while flying and verify Q restores the shell.
