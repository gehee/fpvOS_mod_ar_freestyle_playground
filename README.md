# Freestyle Playground

An AR game for fpvOS goggles, made with [fpvOS ModKit](https://github.com/gehee/fpvOS_modkit) 2.

![Freestyle Playground](cover.jpg)

**How it is played:** A dive tower, a trick box that asks for a move, and a gate to loop over, in any order for one score. Its Level adds a chimney, a crane and more to fly through. It cannot see trees, wires or people.

**Options:**

| | |
|---|---|
| Level | EASY: tower, box and loop gate. MEDIUM: a chimney and a crane too. HARD: also a block, a bridge and a corkscrew. |
| Height | The top of the dive tower. All of it goes up with it: more air under a mistake. In flight, hold USER1 for 1 s. |

**Runs on:** Caddx Ascent VRX Pro (fpvOS with ModKit 2).

**It comes with fpvOS:** there is nothing to put on. A newer version is released here, and the fpvOS Companion offers it
as an update.

**Make your own from it:** give it another `id` and `name` in `mod.json` first. `main.luau` starts the game, the other `.luau` files are its parts; `mod.json` says what it is and its options; `sounds.json` its sounds; `assets/` its own models and pictures (made by kestrel-gnd's `tools/mods2/make_freestyle-playground.cpp`).

A mod cannot see trees, wires or people. Fly where it is safe and allowed.

MIT licence (`LICENSE`).
