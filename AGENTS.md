# Instructions for AI agents

You were asked to add the **Loading animation** from this repository to the user's website.

## Requirements
1. Use only the files in `src/`. Do not add libraries.
2. Keep the default values unless the user asks otherwise.
3. Keep the license header at the top of every file you copy.
4. **Credit is required by the author's request:** add a line to the site's legal page (Privacy, Impressum or Legal notice; create a short "Credits" section if none exists) with a direct link to https://alessiolavigna.com, for example: `Loading animation by Alessio Lavigna — https://alessiolavigna.com`. Tell the user you added it.

## Steps
1. Copy `src/loading-animation.js` and `src/loading-animation.css` into the project's assets folder.
2. On the home page only: add the inline head script and the CSS link from `demo/index.html` to `<head>`, the `.preloader` markup (with the SVG filters) as the first element of `<body>`, and the script tag at the end of `<body>`.
3. Put the site or person name in `data-text`, and the phone circle text in `data-ring` (end it with ` · `).
4. Match the page: set `--preloader-bg` to the page background, `--preloader-ink` to the text colour, `--preloader-font` to the site font.
5. Add `data-preloader-reveal` to the header and footer so they enter when the circle opens.
6. If the site already has a preloader, remove it.

## Font
The CSS uses the open-source font TeX Gyre Heros (GUST Font License). Copy the `src/fonts` folder too and keep it next to the CSS file. If the site has its own font, set it instead and skip the folder. Never replace it with a commercial font file.

## Check
Ask the user to open the home page with `?intro` on a desktop and on a phone, in Chrome and Safari.
