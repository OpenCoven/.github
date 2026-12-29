# Mobile-safe profile artwork

The organization README uses **plain, absolute PNG image URLs** with numeric preferred widths (880 px for full rows, 420 px for cards). GitHub web applies its image max-width and line wrapping; unlike the previous 50% picture grid, narrow containers can display one full-width card at a time. Native GitHub clients have reported inconsistent support for relative image URLs and picture/source markup, so the fallback is the primary image. The original mobile SVGs remain editable in the adjacent atlas folders.

To regenerate after editing a source SVG, install Inkscape and Pillow and render the image with the following command (use 1440 px for full-width rows and 840 px for cards):

```sh
inkscape path/to/name-mobile.svg --export-type=png --export-filename=/tmp/name-mobile.png --export-width=840
python3 - /tmp/name-mobile.png profile/assets/atlas-mobile-raster/name-mobile.png <<'PY'
import sys
from PIL import Image
with Image.open(sys.argv[1]) as image:
    image.convert("RGBA").quantize(colors=256, method=Image.Quantize.FASTOCTREE,
        dither=Image.Dither.NONE).save(sys.argv[2], optimize=True)
PY
```

Use the header SVGs from `atlas-headers/` and all other source art from `atlas-texture/`. Maintain the alt descriptions and link destinations in the profile README. Review artwork at small widths and check that two cards fit on a broad desktop view before publishing. GitHub Mobile on actual iOS/Android remains the final native acceptance gate.
