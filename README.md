# HTML/CSS flip card

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Center back copy while keeping spacing responsive

The back face uses a flex column with a fixed `gap: 5rem`, center alignment and no padding. Longer replacement text can crowd the vertical space or touch the sides even when the card dimensions have not changed. Check both a one-line and multi-line heading, and adjust the internal gap and padding separately from the 3D transform.
