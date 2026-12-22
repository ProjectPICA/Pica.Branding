# Pica colours: the Magpie palette

A magpie is ink, white, and one flash of colour. The interface works the same way: ink frames the page, white holds
the work, teal marks data and selection, and terracotta marks the one thing to do next.

`PICA.WebApp/src/styles.scss` implements these values as `--pica-color-*` tokens; its contrast tests check every pair
marked below. Change both together.

## Which colour when

```mermaid
flowchart LR
  Q{"What does it say?"}
  Q -->|"Where am I in Pica?"| INK["Ink<br/>navigation, sign-in panel"]
  Q -->|"This is selected, or data"| TEAL["Deep Teal<br/>links, focus, toggles, progress"]
  Q -->|"Do this next"| CTA["Terracotta<br/>one main button per screen"]
  Q -->|"Someone has to act"| AMBER["Amber<br/>waiting for verification"]
  Q -->|"Finished"| GREEN["Green<br/>completed, approve"]
  Q -->|"Destructive or failed"| RED["Red<br/>delete, reject, error"]
```

There is no second accent. Indigo and purple left the palette in December 2026: they competed with teal and carried no
meaning of their own.

## Values

| Role | Name | Light | Dark | Token |
|---|---|---|---|---|
| Navigation, sign-in panel, overview band | Ink | `#12263D` | `#0F1E2E` | `ink` |
| Page background | Cloud Mist | `#F5F7FA` | `#0B1520` | `background` |
| Cards, work surface | Feather White | `#FFFFFF` | `#132130` | `surface` |
| Raised surface (menus, dialogs) | | `#FFFFFF` | `#1B2C3E` | `surface-elevated` |
| Selection, data, focus | Deep Teal | `#00838F` | `#35B5AB` | `primary` |
| Teal as text, links | | `#006872` | `#4DD0C4` | `primary-strong` |
| Tint behind a selection | | `#E0F2F3` | `#143A40` | `primary-light` |
| Main action | Terracotta | `#B94E27` | `#F08A5D` | `cta` |
| Main action, hover | | `#A3431F` | `#E8734A` | `cta-hover` |
| Text on the main action | | `#FFFFFF` | `#14202E` | `cta-contrast` |
| Waiting on someone | Amber | `#B45309` | `#F59E0B` | `attention` |
| Done, approve | Green | `#1B7A3D` | `#4ADE80` | `success-solid` |
| Destructive, late | Red | `#C62F3E` | `#F87171` | `error-solid` |
| Text | Obsidian | `#14202E` | `#EDF2F7` | `text-primary` |
| Secondary text | Slate | `#56657A` | `#A3B3C5` | `text-secondary` |
| Lines between things | Silver Mist | `#DFE5EC` | `#26394D` | `border` |
| Outline of a control | | `#7D8CA0` | `#64809B` | `border-strong` |
| Parcel line motif | | `#F08A5D` | `#F08A5D` | `parcel` |

On ink, in both themes: text `#FFFFFF`, secondary text `#B3C2D2`, highlight `#4DD0C4`, attention `#F5B544`.

## Rules

- One terracotta button per screen. Everything else is outlined.
- Text is at least 4.5:1 on its background; control outlines and focus marks at least 3:1. The pairs are tested in
  `PICA.WebApp/scripts/colour-contrast.node-test.mjs` and `status-contrast.node-test.mjs`.
- Colour never carries a meaning alone: a status has a word, a step has an icon and a word.
- Dark mode is tinted with ink. It is not black.
- White on `#E8734A` is 3.0:1. Never use it.

## The parcel motif

Thin cadastral lines on ink with one parcel outlined in terracotta: Pica answers questions about one plot of land.
Use it on the sign-in pages and the overview band. Never behind text that has to be read, and never on a work surface.
