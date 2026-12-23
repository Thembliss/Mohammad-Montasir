# Mohammad Montasir portfolio

A static site with no build step. Open it through any web host (GitHub Pages works: Settings, Pages, deploy from branch). Keep `index.html`, `photos/` and `vendor/` together.

To add a photo, put `name.webp` (about 1800 px) and `name-s.webp` (about 760 px) in `photos/`, then add a line to the `shots` list in `index.html`. The notes above that list explain each value: title, filter (Sky, City or Life), caption line, card crop and caption tint.

The background lines and the glass panels are drawn in code. Each section's composition is one line in `SCENES`; any element with the class `glass` becomes a clear glass panel.

`vendor/lenis.min.js` is Lenis 1.3.32 (MIT licence, https://github.com/darkroomengineering/lenis), used for smooth wheel scrolling.
