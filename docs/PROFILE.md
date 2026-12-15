# Profile maintenance

This repository renders the public GitHub profile for `@HarryJame3004`.

## Animated assets

- `assets/hero.svg` contains the Matrix rain, tilted terminal, golden K orb, orbit rings, and technology chips.
- `assets/city.svg` contains the isometric contribution city, blinking windows, moon, stars, and light sweep.
- Both assets are self-contained SVG files with SMIL animation because GitHub README files do not run JavaScript or WebGL.

## Editing checklist

1. Keep each SVG valid XML and self-contained; do not depend on external fonts, scripts, or images.
2. Preserve a readable static state so the profile still looks complete if animation is blocked.
3. Check text contrast and layout at desktop and mobile widths before merging.
4. Keep project names and links in `README.md` current, and avoid unverified statistics.
5. After merging, open the public profile and confirm both SVG assets load and animate.
