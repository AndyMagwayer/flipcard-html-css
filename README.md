# flipcard-html-css

Open [index.html](index.html) for the standalone CSS demo.

## Keep typography portable

The body rule in [main.css](main.css) declares `font-family: 'system-ui'`. Quoting it turns the generic keyword into a literal font-family name. On a system without a font actually named system-ui, the browser may use its default instead. For predictable text, prefer the generic keyword without quotes and a fallback such as `sans-serif`; check the back-face text after changing the font.
