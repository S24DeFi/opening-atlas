# Opening Atlas

A lamplit 3D chessboard that names every opening as you play it.

[![Opening Atlas demo: the Najdorf Sicilian plays out, the board turns, the compass brings it home, and a postcard is made](demo.gif)](demo.mp4)

**[Play it on Claude](https://claude.ai/artifact/RJ23SmkZ6K1orkKPHZCvCv)** · [Case study](CASE-STUDY.md) · [Full-quality demo video](demo.mp4) · by [Andre Spencer](https://www.linkedin.com/in/andredspencer)

## What it is

Every chess game starts on a mapped road. Opening Atlas puts 3,177 named openings on one walnut board and shows you where you are on the map as you move.

- **Routes you can see.** From any position, glowing arcs run from each piece to every named continuation, labelled with the opening it leads to.
- **A quiet suggestion.** The most mapped road is lit in vermilion. You always choose the move.
- **An atlas card.** It shows the opening's name and ECO code, how many named lines lie ahead, the roads from here, and the named openings you passed on the way.
- **Famous roads, one tap.** Najdorf Sicilian, Italian Game, Ruy Lopez, Queen's Gambit Declined, Caro-Kann, King's Indian, London System.
- **A postcard to keep.** Any position becomes a 4:5 image with the board, the opening's name, its ECO stamp and the moves.
- **A compass.** The pale end of the needle always points to White's side, however far you turn the board. Press it to come home.
- **Off the map.** Leave the named lines and the atlas tells you where you left them. The rest is your own game.

It works with a mouse or a finger: tap a piece then a square, pick a road, drag to turn the board, scroll or pinch to lean in.

## How it is built

Opening Atlas is one self-contained file, [`index.html`](index.html). There is no build step and no server.

| Part | What it does |
|---|---|
| three.js r128 | The 3D scene: lathe-turned pieces, wood textures drawn in code, a spotlight with soft shadows |
| chess.js 0.10.3 | Move rules and legality, bundled inline |
| Opening map | 8,059 positions and 3,332 named lines, embedded as JSON and looked up by a hash of the position |
| Postcard | The scene is rendered once at a fixed angle and composed with the opening's details on a 2D canvas |

The page makes no network calls of its own. It loads three.js from cdnjs and two typefaces from Google Fonts, so it needs a connection the first time it opens.

## Run it yourself

```sh
git clone https://github.com/S24DeFi/opening-atlas.git
open opening-atlas/index.html
```

Any modern browser with WebGL will do.

## Make your own

[`remix-prompt.md`](remix-prompt.md) holds the prompt that describes the Atlas. Paste it into Claude to start your own version, or choose "Make your own" on the published artifact.

## Credits

- Opening names: the [lichess chess-openings](https://github.com/lichess-org/chess-openings) list, CC0
- [chess.js](https://github.com/jhlywa/chess.js) by Jeff Hlywa, BSD-2-Clause
- [three.js](https://threejs.org), MIT
- Typefaces: Newsreader and Instrument Sans, SIL Open Font License

## License

[MIT](LICENSE) © 2026 Andre Spencer. Bundled and linked third-party work keeps its own terms; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Made by Andre Spencer, built in conversation with [Claude](https://claude.ai).
