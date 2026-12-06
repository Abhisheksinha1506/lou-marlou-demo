# Build Plan — The Adventures of Lou & Marlou

## Source evidence
- 2001 Tiao Productions point-and-click demo (Windows exe + data volumes + HTML help)
- Help docs: icon verbs (walk/look/talk/use/pick/work), right-click icon cycling, inventory + item combining, dialog questions, Escape to skip
- Changes.txt (Sept 2001): options F1, inventory remove, save/load quirks

## Tribute design
- 5 scenes: street, living room, kitchen, bedroom, backyard
- 4 icon verbs + inventory panel + item combining
- Dialog trees with flag-gated options
- Puzzle chain: key (sofa dialog) -> bedroom door -> fish/hotdog -> deluxe -> feed Catty -> balloon in toybox -> ending
- Pure-JS sim (headless-testable), canvas renderer

## Build commands
test: node game/tests/smoke.js
smoke: node game/tests/smoke.js
