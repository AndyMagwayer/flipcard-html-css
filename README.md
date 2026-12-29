# flipcard-html-css

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Avoid duplicate hover triggers if the flip state changes

[main.css](main.css) applies the Y rotation both through `.container:hover > .card` and directly through `.card:hover`. The two selectors currently agree. When adding a persistent active state, review both selectors together; removing or changing just the direct hover rule leaves the container-triggered transform active. Keep a single state owner rather than tuning two independent transforms.

Source-level review; browser behavior not tested.
