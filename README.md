# Pica Branding

Central repository for Project Pica's design guidelines, branding assets, and visual identity resources.

## Brand Overview

Pica is a modern platform designed to deliver exceptional user experiences. Our brand identity reflects innovation, reliability, and clarity.

### Brand Values

- **Innovation**: We embrace modern solutions and forward-thinking approaches
- **Reliability**: Consistent, dependable experiences our users can trust
- **Clarity**: Clear communication and intuitive design
- **Community**: Building connections and enabling collaboration

## Repository Structure

```
├── assets/
│   ├── logos/          # Logo files (light and dark mode variants)
│   ├── icons/          # Icon library
│   ├── colors/         # Color palette exports
│   ├── fonts/          # Typography files (if licensed for distribution)
│   └── images/         # Marketing and promotional images
├── guidelines/         # Brand and design guidelines
│   ├── COLORS.md       # Color palette documentation
│   ├── TYPOGRAPHY.md   # Typography guidelines
│   └── LOGO_USAGE.md   # Logo usage guidelines
└── templates/          # Design templates and POC examples
```

## Quick Links

### Guidelines
- [Color Palette](guidelines/COLORS.md) - Magpie Palette for light and dark modes
- [Typography](guidelines/TYPOGRAPHY.md) - Font families, type scale, icons, and best practices
- [Logo Usage](guidelines/LOGO_USAGE.md) - Logo versions, clear space, and usage rules

### Templates
- [Light Mode Dashboard POC](templates/dashboard-light-poc.html) - the first sketch; shows the palette before December 2026

## Voice and Tone

### General Principles
- Be clear and concise
- Use active voice
- Be helpful, not condescending
- Maintain professionalism while being approachable

### Writing Style
- Use sentence case for headings
- Avoid jargon when possible
- Be inclusive in language choices
- Prefer shorter sentences

## Visual Identity

### The Magpie palette

Ink frames the page, white holds the work, teal marks data and selection, terracotta marks the one main action.

| Role | Light | Dark |
|------|-------|------|
| Ink (navigation, sign-in panel) | `#12263D` | `#0F1E2E` |
| Page background | `#F5F7FA` | `#0B1520` |
| Work surface | `#FFFFFF` | `#132130` |
| Deep Teal (selection, data) | `#00838F` | `#35B5AB` |
| Terracotta (the main action) | `#B94E27` | `#F08A5D` |
| Text | `#14202E` | `#EDF2F7` |

All roles, values and rules: [Colours](guidelines/COLORS.md).

### Logo Variants

| Version | File | Use |
|------|------|-------|
| Logo with name, light | `assets/logos/pica-logo-on-light.svg` | White and light backgrounds |
| Logo with name, dark | `assets/logos/pica-logo-on-ink.svg` | Ink and dark backgrounds |
| Bird only | `assets/logos/pica-mark-on-light.svg`, `pica-mark-on-ink.svg` | Where the name already stands beside it |
| Tile | `assets/logos/pica-tile.svg`, `pica-tile-small.svg` below 32 px | Avatar, browser tab |
| App icon | `assets/logos/pica-app-icon.svg` | Where the system cuts the shape itself |

For detailed logo usage rules, clear space requirements, and approved backgrounds, see the [Logo Usage documentation](guidelines/LOGO_USAGE.md).

## Usage

### For Developers

When implementing UI components, refer to:
- [Color Palette](guidelines/COLORS.md) for color values and CSS variables
- [Typography](guidelines/TYPOGRAPHY.md) for font stacks and type scale
- Logo assets in `assets/logos/`
- POC templates in `templates/`

### For Designers

Design templates and examples can be found in the `templates/` directory. Refer to the [guidelines](guidelines/) folder for brand specifications.

## Do's and Don'ts

### Do
- Use official brand colors consistently
- Maintain proper logo spacing
- Follow typography guidelines
- Keep messaging clear and on-brand
- Use the correct logo variant for light/dark contexts

### Don't
- Alter logo proportions or colors
- Use unapproved color combinations
- Mix brand fonts with unapproved typefaces
- Use casual or overly informal language in official communications
- Use light mode logo on dark backgrounds (or vice versa)

## Contributing

When adding new assets or updating guidelines:
1. Ensure all assets are optimized for web use
2. Provide multiple formats where applicable (SVG + PNG for logos)
3. Update relevant documentation
4. Follow the existing naming conventions

## License

All brand assets are proprietary to Project Pica. Free to use for referential purposes only (identifying or linking to Project Pica). See [LICENSE](LICENSE) for full terms.
