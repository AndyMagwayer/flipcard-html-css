# flipcard-html-css

Open [index.html](index.html) to inspect the browser demo.

## Tune the photo fill without changing the flip

The `.front` rule in [main.css](main.css) declares a background URL without an explicit size, repeat or position. If a differently sized replacement photo tiles or only shows one corner, set an intentional `background-size` and position on that face. The 1500ms card turn does not determine image fit.
