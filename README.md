# First Slice Atelier

Concept site by Amity Luna Studio — a fictional business, created as a studio concept piece.

A cake studio where you build the cake by tasting it. The signature: turn the cake with a circular drag, and the slice that stops on top comes away and becomes your flavour.

## How it is built

- `index.html`: one HTML file with all CSS and JS inline. The motion libraries are inlined into the file, not loaded from a CDN: GSAP 3 with ScrollTrigger, Draggable and InertiaPlugin, and Lenis (GSAP standard "no charge" licence, Lenis MIT).
- `assets/`: the photos, as optimised WebP. The hero image is preloaded and the rest are lazy-loaded.
- Fonts come from Google Fonts.
- The site respects `prefers-reduced-motion`: smooth scrolling is turned off and idle motion slows down, but it never stops.
- Published with GitHub Pages from `main`, root.

## Imagery

Imagery is stock photography from Pexels (free licence, https://www.pexels.com/license/), cropped and recompressed. Pexels photo ids: 8104140, 7525177, 15071187, 4252560, 7499247, 14350755, 5945563, 3302494, 4686833. The footer says "Imagery: stock/AI-assisted".
