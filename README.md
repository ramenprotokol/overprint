# overprint

**Turn any photo into a two-ink risograph-style print in your browser, with the photo never leaving your device.**

**[Try it in your browser](https://overprint-1iy.pages.dev)** (no install, no sign-up) · [How it works](#how-it-works) · [What it can and can't do](#what-it-can-and-cant-do) · [Run it yourself](#run-it-yourself)

[![overprint showing a sample poster of a sun, a blue disc, hills and headline bars printed in fluorescent pink and blue with visible dot grain and registration marks, beside a job ticket of controls](docs/demo.gif)](https://overprint-1iy.pages.dev)

<sub>A recording of the live app on its built-in sample poster, with the real controls beside it. The poster is drawn in code, so it carries no photo.</sub>

The engine is written in Rust and compiled to WebAssembly (a compact program format browsers run at near-native speed), and a plain-JavaScript port gives byte-for-byte the same output. [More than 1,000 comparisons](tests/equality.test.mjs) across inks, dithers, grain, registration and seeds all match. The ink colours are on-screen approximations of risograph inks, not measured ink data.

## What you can do

- **Drop, paste or choose a photo**, or start from the sample poster that is already on the press.
- **Pick an ink pair:** fluorescent pink and blue, teal and yellow, or red and black.
- **Pick a screen:** Floyd-Steinberg, Atkinson or blue-noise dithering (ways of turning smooth tones into dots), at 400, 600 or 900 dots on the long edge.
- **Slide plate B out of register**, add ink grain, change each plate's density, or proof one plate on its own.
- **Export a PNG** of at least 2400 px on the long edge, with each dot as a crisp square of whole pixels.
- **Race plain JavaScript** against the Rust engine on your own machine and check the two outputs are identical.

## How it works

```mermaid
flowchart LR
  A[Photo] --> B[Resize in browser]
  B --> C[Split into two plates]
  C --> D[Grain]
  D --> E[Dither to dots]
  E --> F[Shift plate B and overprint]
  F --> G[Preview and PNG]
```

| Step | Code | What it does |
|---|---|---|
| Separate | [`separate.rs`](src/separate.rs) | Solves for how much of each ink best explains every pixel, clamping colours the inks cannot print |
| Grain | [`grain.rs`](src/grain.rs) | Adds seeded fine and coarse noise, proportional to ink, so bare paper stays bare |
| Dither | [`dither.rs`](src/dither.rs) | Floyd-Steinberg, Atkinson, or a 64 by 64 blue-noise map generated in code |
| Overprint | [`compose.rs`](src/compose.rs) | Shifts plate B by whole dots and multiplies the inks over the paper |
| Page | [`web/app.js`](web/app.js) | File loading, canvas drawing, layout and export |
| Reference | [`web/reference.js`](web/reference.js) | The plain-JavaScript port, used for the race and as a labelled fallback |

Every step uses integer maths and seeded randomness, so the same pixels and settings give the same bytes on every device. The method, the file checks and the Rust choices are in [docs/details.md](docs/details.md#how-it-works).

## What it can and can't do

- **Ink colours are approximations** chosen by eye. Real spot inks, paper and presses look different, and no screen can show fluorescent ink.
- **The separation is a simple fit,** not a colour-managed one. A colour the two inks cannot make, such as saturated green from pink and blue, is clamped to the nearest printable mix.
- **"Same result everywhere" starts after resizing.** The browser's own canvas resizes the photo, and that can differ slightly between browsers.
- **Mis-registration is a whole-dot shift of plate B only.** There is no rotation, skew or paper stretch.
- **Large or unusual files are checked first.** Files over 80 MB or 100 megapixels are refused with a message, and SVG is not supported.

The [complete list of limits](docs/details.md#honest-limitations) covers timings, phones and image formats.

## Run it yourself

You need Rust 1.88 or later with the `wasm32-unknown-unknown` target, `wasm-bindgen-cli` 0.2.129 (it must match the version pinned in [`Cargo.toml`](Cargo.toml)) and Node 20 or later. There are no npm dependencies.

```sh
rustup target add wasm32-unknown-unknown
cargo install --locked wasm-bindgen-cli --version 0.2.129
npm run build   # compiles Rust to WebAssembly, generates bindings, copies web/ into dist/
npm run serve   # previews dist/ at http://127.0.0.1:8080
npm test        # cargo test, build, then the Node and browser tests
```

The tests are 35 Rust tests and 56 Node tests, including a run in headless Chrome. Deployment and the full list of what each test covers are in [docs/details.md](docs/details.md#test).

## Credits

Typefaces: Archivo and IBM Plex Mono, both under the SIL Open Font License 1.1. The compiled module contains the Rust standard library and `wasm-bindgen` (MIT or Apache-2.0). Full notices are in [docs/details.md](docs/details.md#credits-and-third-party-notices). overprint is independent and not affiliated with any printer or ink maker. "Risograph-style" only describes the look.

Built by [Ramen Protocol](https://ramenprotokol.pages.dev) with AI agents. [MIT license](LICENSE).
