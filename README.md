# Loading animation

![loading-animation](preview/loading-animation.jpg)

A page loader where text behaves like wet ink. No libraries, plain JavaScript, CSS and SVG filters.

- **Desktop** — the word rises letter by letter into masks. The ink merges the letters and also the mask edges: a neck forms when a letter crosses an edge, and the edge bumps up to meet it. After a second round a circle closes to the centre and cuts the screen and the word away, with ink necks on the circle edge.
- **Phones** — the text sits on a small circle that keeps rotating, then the same circle closes.
- The close waits until the page has loaded.

Open `demo/index.html` to try it. Add `?intro` to the URL to replay it.

## Use it

1. Copy `src/loading-animation.css` and `src/loading-animation.js`.
2. Copy from `demo/index.html` the head script, the CSS link, the `.preloader` markup (first thing in `<body>`) and the script tag.
3. Set the text:
   - `data-text="Your name"` — the word on desktop (default: the page title).
   - `data-ring="Your name · "` — the text on the phone circle (default: `data-text` + ` · `).
4. Mark the elements that should slide in when the circle opens with `data-preloader-reveal`.

CSS variables: `--preloader-bg`, `--preloader-ink`, `--preloader-font`.

## Settings

```html
<script>
  window.LOADING_ANIMATION = {
    ink:  { blur: .028, dil: .006, et: .045, st: .26, dt: .35 },
    ring: { kern: -.135, size: 6, radius: 8.5, turn: 9 },
    close: 760
  };
</script>
```

| Option | Meaning |
|---|---|
| `ink.blur` | how much letters merge (× font size) |
| `ink.dil` | how swollen the ink is |
| `ink.et` | thickness of the ink strip on the mask edges (em) |
| `ink.st` / `ink.dt` | strength / depth of the pull towards the top edge (em) |
| `ring.kern` | letter spacing on the phone circle (em) |
| `ring.size` | letter size on phones (% of screen width) |
| `ring.radius` | circle radius on phones (% of screen width) |
| `ring.turn` | seconds per turn |
| `close` | ms the closing circle takes |

It plays once per browser session and is skipped with reduced motion. In Safari the ink works, but the pull near the edges and the necks on the closing circle are off.

## Font

The default font is **TeX Gyre Heros**, an open-source Helvetica clone, included in `src/fonts/` with its licence (GUST Font License, free to use and embed on the web). No commercial font is used or shipped.

## Credit

MIT licensed. If you use it, please credit the creator in your legal pages (Privacy or Impressum) with a direct link to **https://alessiolavigna.com**, for example:

> Loading animation by [Alessio Lavigna](https://alessiolavigna.com)
