# gab.ro

The source of [gab.ro](https://gab.ro/), published with GitHub Pages from the `main` branch.

`index.html` is the whole site: one page that says what I do and points to the projects index at
[gabriel-berzescu.github.io](https://gabriel-berzescu.github.io/). No build step, no script.
`404.html` sends every other address to the front page.

`CNAME` holds the custom domain; GitHub Pages reads it on every build.

`llms.txt` is a short note addressed to AI agents, with the site's links. The same note sits in `index.html` as the
hidden `#ai-note` block, for an agent that reads the page and never asks for the file; when one changes, change the
other.

## The look

The synthwave dusk of the projects index: the striped sun going down behind a grid, the name as a neon sign, the same
colours. The two sites are served from different addresses and cannot share a stylesheet, so the scene is copied into
`index.html`; when it changes there, change it here.

The only thing that moves is a rare flicker in the name; with "reduce motion" set, nothing does.

The two typefaces are served from `fonts/`, not from a font service: [Tilt Neon](https://github.com/googlefonts/Tilt-Fonts)
for the name and [Oxanium](https://github.com/sevmeyer/oxanium) for everything else, both under the SIL Open Font
License (the licence texts are next to them).
