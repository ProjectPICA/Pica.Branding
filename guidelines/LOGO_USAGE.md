# Pica logo

A magpie in flight, cut into plots of land. Pica is Latin for magpie, the bird that collects; the cuts are the parcel
lines of the cadastral map. One wing feather is teal, the beak is terracotta, the rest is ink or white.

![Pica logo](../assets/logos/pica-logo-on-light.svg)

## Which file when

```mermaid
flowchart TD
  Q{"Where does it go?"}
  Q -->|"Next to nothing else"| LOGO{"Background"}
  Q -->|"The name Pica already stands beside it"| MARK{"Background"}
  Q -->|"Smaller than 32 px, or a browser tab"| SMALL["pica-tile-small.svg"]
  Q -->|"App icon, avatar"| ICON["pica-tile.svg<br/>pica-app-icon.svg when the system cuts the shape"]
  LOGO -->|"White or light"| L1["pica-logo-on-light.svg"]
  LOGO -->|"Ink or dark"| L2["pica-logo-on-ink.svg"]
  MARK -->|"White or light"| M1["pica-mark-on-light.svg"]
  MARK -->|"Ink or dark"| M2["pica-mark-on-ink.svg"]
  Q -->|"One colour only: stamp, engraving, fax"| MONO["pica-mark-black.svg<br/>pica-mark-white.svg"]
```

All files are in `assets/logos/`. SVG is the source; `pica-logo-on-light`, `pica-logo-on-ink` and `pica-tile` also
exist as PNG for places that do not take SVG.

## Colours

| Part | On light | On ink |
|---|---|---|
| Bird, name | Ink `#12263D` | White `#FFFFFF` |
| Wing feather | Deep Teal `#00838F` | `#4DD0C4` |
| Beak | Terracotta `#B94E27` | `#F08A5D` |
| Tile | | Ink `#12263D` |

The gaps between the parts are open, so the background shows through.

## Size and space

- Keep a quarter of the logo's height free on every side.
- The full bird: at least 32 px (8 mm in print). Smaller: `pica-tile-small.svg`, which has one body, wider gaps and a
  larger beak. It stays readable at 16 px.
- `pica-app-icon.svg` has no rounded corners and keeps the bird inside the middle 80% circle, so Android can cut it.

## Do not

- Stretch, rotate, mirror or recolour it, or add shadows, glows or outlines.
- Put the light version on dark or the dark version on light.
- Put it on a photo or on the parcel motif where a line runs through the bird.
- Use the logos from before December 2026: the chick with headphones and the illustrated magpie.

The name is set in Schibsted Grotesk Bold and is drawn as outlines in the files; never retype it.
