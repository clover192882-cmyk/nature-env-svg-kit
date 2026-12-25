# Modular 2D Nature Environment SVG Kit

A clean, **reusable, project-agnostic kit of 34 modular SVG assets** inspired by the warm golden savannah and deep emerald forest palette of `full.fla`.

Unlike baked shot layers, every asset is built for **any** 2D animation, game, or motion graphics project:
- **Standalone props** (trees, bushes, grass tufts, rocks, decals, clouds, dust puff, mote) with clean origin-zero `viewBox="0 0 W H"`.
- **Rig-ready `<g>` layers**: trees split into `<g id="ground-shadow">`, `<g id="trunk">`, and `<g id="canopy">` so canopies can sway independently.
- **Seamlessly tileable strips** (`hills-*`, `plains-golden`, `treeline-*`, `ground-*`, `trail-dirt-straight`, `grass-strip-seamless`, `mist-veil`) where left & right edges match identically.

## Categories

| Folder | Count | Notes |
| --- | ---: | --- |
| `sky/` | 3 | Full 1920×1080 gradient backdrops |
| `backgrounds/` | 5 | Seamless tileable hills, plains, and treelines |
| `terrain/` | 4 | Tileable savannah/forest ground, straight trail & curve |
| `trees/` | 5 | Standalone trees (separate trunk/canopy) & mirrorable branch |
| `foliage/` | 6 | Bushes, grass tufts, and seamless grass strip |
| `ground-details/` | 6 | Rocks, pebbles, large footprint, dirt scuff, fallen leaves |
| `atmosphere/` | 5 | Cloud, fog bank, tileable mist veil, dust puff, light mote |

## Browsing

- Open `preview.html` in any browser to filter by category, show **Tileable only**, toggle Checker/Dark/Light backgrounds, and copy paths.
- Use `manifest.json` for programmatic loading (`layerRole`, `suggestedParallax`, `tileable`, `width`, `height`, `tags`).
