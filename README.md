# The Adventures of Lou & Marlou — Tribute

![Concept art: Lou and his cat Marlou plan how to rescue a red balloon snagged high in the backyard oak.](docs/concept-art.svg)

A playable HTML5 tribute to the 2001 Tiao Productions point-and-click adventure demo. Guide Lou and his cat Marlou through five hand-drawn scenes using the classic icon-verb interface — Walk, Look, Talk, Use — with an inventory, item combining, and branching dialog trees.

## Overview

The original archive contains a Windows executable, multi-volume data files, and a full HTML help system documenting the interface. The help files describe an icon-driven adventure: select a verb icon, click on the scene, right-click to cycle through icons, manage an inventory, combine items, and talk to characters through dialog trees. Release notes from September 2001 mention an options key (F1), inventory item removal, and save/load quirks.

This tribute recreates that interface and a representative puzzle chain in a self-contained browser game. It uses no original artwork, audio, or code — all scenes are drawn procedurally on a canvas in a warm storybook style.

## Features

- **Icon-verb interface** — Walk, Look, Talk, Use verbs selectable via the top icon bar or keys 1–4, faithful to the original's interaction model.
- **Five connected scenes** — street, living room, kitchen, bedroom, and backyard, each with multiple clickable hotspots.
- **Inventory system** — pick up items, select them, and use them on hotspots; the brass key opens the locked bedroom door.
- **Item combining** — fish combined with a hotdog produces a deluxe feast, which Catty requires.
- **Branching dialog** — Catty's conversation tree grows as story flags are set; some questions only unlock after meeting her or feeding her.
- **Flag-driven state** — the sim tracks story flags that change Look descriptions, gate dialog options, and unlock the ending.
- **Headless testability** — all game logic lives in a pure-JS simulation with no DOM dependencies, exercised by a 29-assertion Node smoke test.

## How to Play / Controls

- **Click** a hotspot to interact with the active verb.
- **Icon bar** (top of screen): Walk, Look, Talk, Use — or press **1–4**.
- **Escape** clears the selected item or returns to the Walk verb.
- **Inventory** (right panel): click an item to select it, then click a hotspot to use it on that hotspot.

### The verbs

Every hotspot responds differently depending on the selected verb:

- **Walk** — moves Lou toward the hotspot (or simply acknowledges it).
- **Look** — returns a descriptive line about what Lou sees. Descriptions change as story flags are set.
- **Talk** — opens a dialog tree. Lines advance with clicks or Enter; Escape skips.
- **Use** — applies the default action: doors open, items are picked up, locked doors report that they need a key. If an inventory item is selected, it is used on the hotspot instead.

## Getting Started / Run

```bash
# open directly
open game/index.html

# or serve the folder
python3 -m http.server
# then visit http://localhost:8000/game/
```

## Verification

```bash
node game/tests/smoke.js   # 29 passed, 0 failed
```

The smoke test runs the entire puzzle chain programmatically — verb selection, hotspot responses across all five scenes, dialog gating, inventory, item combining, the key-door chain, feeding Catty, and the ending — so regressions in any mechanic are caught immediately.

## Game Content

### Walkthrough

1. On the street, **Talk** to Catty to meet Marlou.
2. Enter the house through the front door into the living room.
3. **Talk** to the sofa — Lou finds a brass key under the cushion.
4. Select the key in your inventory and **Use** it on the upstairs door to enter the bedroom.
5. In the kitchen, take the **fish** from the fridge and the **sandwich** from the counter. Combine fish with a hotdog to make a **deluxe feast**.
6. Select the deluxe feast and **Talk** to Catty — she eats happily and story flags update.
7. Return to the bedroom and open the **toybox** — Catty has fetched the red balloon from the tall oak tree.
8. Taking the balloon triggers the ending.

The puzzle chain deliberately mirrors the original's teaching loop: each new verb or inventory mechanic is introduced by the scene itself, and every step depends on something learned earlier.

## Project Structure

| File | Purpose |
|---|---|
| `game/js/data.js` | Scene definitions, hotspot rectangles, items, dialog trees, combine recipes |
| `game/js/sim.js` | Pure-JS game simulation — all logic, no DOM dependencies |
| `game/js/render.js` | Canvas renderer — scenes, icon bar, inventory panel, dialog box, message line |
| `game/js/game.js` | Shell — input handling, mouse/keyboard, animation loop |
| `game/tests/smoke.js` | Headless Node test — 29 assertions covering the full game |
| `docs/` | Build plan, playtest notes, known issues |
| `wiki/` | Source project, mechanics, scenes, characters, build documentation |

## Roadmap / Known Issues

- The original demo is Windows-only with multi-volume data; this tribute recreates the interface and puzzle structure in HTML5, not the full story or original art.
- No save/load system (the original's was quirky per Changes.txt); progress is session-only.
- Scenes are stylized vector art, not the original painted backgrounds.
- The demo's full quest chain is condensed into a single representative puzzle path.

## Background

Point-and-click adventures of the late 1990s and early 2000s established the icon-verb interaction model that this tribute recreates: a small set of universal verbs applied to a rich scene graph, with inventory and dialog providing depth. The Lou & Marlou demo is a charming example — a boy and his cat exploring a neighborhood, documented thoroughly enough in its HTML help files to reconstruct the interface faithfully.

## Credits

- Game design and implementation: Game Factory pipeline
- Source material: 2001 Tiao Productions demo archive (publicly preserved)
- Engine: vanilla HTML5 canvas + JavaScript, no dependencies

## Disclaimer

This is a non-commercial fan tribute created for preservation and education. It is not affiliated with or endorsed by Tiao Productions or the original developers. All code, art, and text in this tribute are original works created for this project; no assets from the source game are included.

## License

MIT — see `LICENSE`.
