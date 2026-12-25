# flipcard-html-css

Open [index.html](index.html) for the standalone CSS demo.

## Avoid making important card details hover-only

[index.html](index.html) places its information in the back face without a focusable trigger. [main.css](main.css) rotates the card on `.container:hover > .card` and `.card:hover`; no keyboard or persistent click state is defined. For a real interactive card, provide a focusable button and a persistent open state. Suggested check: try navigating to the card with Tab and activating it without a pointer.
