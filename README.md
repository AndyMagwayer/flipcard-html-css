# flipcard-html-css

Open [index.html](index.html) for the standalone browser demo.

## Make a reduced-motion flip instantaneous

The `.card` rule in [main.css](main.css) animates its transform for 1500ms. A motion-sensitive adaptation should preserve the change of face but avoid the long 3D rotation. Under a reduced-motion preference, disable or shorten that transform transition while retaining the same selected-face state; compare both faces with animation disabled after supplying an accessible trigger.

Source-level review; browser behavior not tested.
