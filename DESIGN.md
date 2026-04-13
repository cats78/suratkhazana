# Design Brief

## Direction

Warm Analog Premium — editorial, spacious, luxury fashion aesthetic with tactile warmth and refined restraint.

## Tone

Editorial refinement with organic warmth; every section intentionally composed with breathing room, never cluttered or promotional.

## Differentiation

Zero visual noise (no banners, badges, discount codes), intentional surface zone elevation, and classic serif-sans pairing creates premium fashion boutique presence.

## Color Palette

| Token      | Light OKLCH      | Dark OKLCH        | Role                    |
|------------|------------------|-------------------|-------------------------|
| background | 0.96 0.015 75    | 0.14 0.015 50     | Warm cream (light), charcoal (dark) |
| foreground | 0.2 0.03 50      | 0.92 0.01 60      | Deep warm brown, soft warm |
| primary    | 0.35 0.15 40     | 0.72 0.17 70      | Luxury leather brown, warm gold |
| accent     | 0.5 0.1 160      | 0.58 0.14 25      | Muted sage green, dusty coral |
| card       | 0.98 0.01 75     | 0.18 0.018 50     | White-warm, dark charcoal |
| muted      | 0.92 0.02 75     | 0.22 0.02 50      | Soft gray, secondary dark |
| destructive| 0.5 0.2 25       | 0.55 0.22 25      | Warm red throughout |

## Typography

- **Display**: Fraunces — luxury serif for hero, section headings, editorial presence
- **Body**: General Sans — clean, spacious sans-serif for labels, descriptions, UI
- **Scale**: Hero `text-5xl md:text-7xl font-bold tracking-tight` | Section `text-3xl md:text-5xl font-bold tracking-tight` | Label `text-sm font-semibold tracking-widest uppercase` | Body `text-base`

## Elevation & Depth

Cards elevated via subtle shadow (0.2px offset, 4px blur) on cream; deeper elevation (8px shadow) for modals/popovers. No dramatic elevation; surfaces breathe together.

## Structural Zones

| Zone    | Background           | Border                      | Notes                               |
|---------|----------------------|-----------------------------|------------------------------------|
| Header  | card (0.98 0.01 75)  | border-b 1px border-border  | Clean nav, spacious padding         |
| Content | background (0.96)    | —                           | Alternating card (0.98) for sections |
| Footer  | secondary (0.92)     | border-t 1px border-border  | Grounded, light tone                |
| Forms   | card (0.98)          | input border (0.88)         | Controlled density, clear hierarchy |

## Spacing & Rhythm

Spacious (2rem–3rem gaps between sections); content groups use 1rem–1.5rem inner padding. No cramped layouts; white space reinforces luxury.

## Component Patterns

- **Buttons**: Primary (brown bg, cream text) with rounded-lg, secondary (outline) for actions; no gradients
- **Cards**: Rounded-lg (0.75rem), subtle shadow, card background; hover: elevated shadow (transition-smooth)
- **Inputs**: Input bg (0.88), subtle border, focus: ring (primary color), no harsh contrast
- **Badges**: Accent background (sage), destructive for alerts; sparingly used, never on products

## Motion

- **Entrance**: Fade-in 0.3s ease-out on page load, stagger 0.1s for lists
- **Hover**: Subtle elevation shift via shadow + transition-smooth (0.3s)
- **Decorative**: None; motion serves function only

## Constraints

- No promotional badges, discount codes, or offer banners anywhere
- No gradients; solid OKLCH colors only
- Minimum 0.7 lightness gap (foreground/background) for AA+ contrast
- Cards never use same color as background (always card token)

## Signature Detail

Editorial section breaks with visible borders and intentional background color shifts (not flat monotone) create perceived premium quality without visual excess.
