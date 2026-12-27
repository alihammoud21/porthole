<div align="center">

# Porthole

**Bring your own game files. Walk away with an iPhone app.**

[![License](https://img.shields.io/badge/tooling-MIT-blue.svg)](COPYING.md)
[![Shell](https://img.shields.io/badge/shell-GPL--3.0-blue.svg)](COPYING.md)
[![Recipes](https://img.shields.io/badge/recipes-CC0-blue.svg)](COPYING.md)
[![Status](https://img.shields.io/badge/status-pre--alpha-orange.svg)](docs/ROADMAP.md)
[![Games](https://img.shields.io/badge/recipes-27-green.svg)](docs/COMPATIBILITY.md)

</div>

---

Porthole takes a folder of game files you already own and turns it into an app that
runs on your iPhone — with touch controls, controller support, and saves that sync.

You point it at a directory. It figures out what the game is, picks a runtime that can
play it, wires up controls, and hands you something installable.

## Quickstart

```bash
git clone https://github.com/alihammoud21/porthole
cd porthole
python3 -m porthole scan ~/path/to/your/game     # works today



```
porthole/
├── porthole/          CLI — scan, plan, build, sign, install
├── runtimes/          registry of engines & cores, per-platform build recipes
├── recipes/           one TOML per game: detection, layout, assets, notes
├── layouts/           touch control schemes
├── shell/             the iOS app (Swift) that hosts a runtime
└── docs/              architecture, legal posture, install paths, compatibility
```


</div>
