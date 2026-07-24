---
name: Ethereal Hearth
colors:
  surface: '#fff8f4'
  surface-dim: '#e0d9d3'
  surface-bright: '#fff8f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#faf2ec'
  surface-container: '#f5ece7'
  surface-container-high: '#efe7e1'
  surface-container-highest: '#e9e1db'
  on-surface: '#1e1b18'
  on-surface-variant: '#4e453b'
  inverse-surface: '#33302c'
  inverse-on-surface: '#f7efea'
  outline: '#80756a'
  outline-variant: '#d2c4b7'
  surface-tint: '#765934'
  primary: '#715530'
  on-primary: '#ffffff'
  primary-container: '#8c6d46'
  on-primary-container: '#fff8f4'
  inverse-primary: '#e6c093'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#585b5c'
  on-tertiary: '#ffffff'
  tertiary-container: '#717374'
  on-tertiary-container: '#f9fafb'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffddb6'
  primary-fixed-dim: '#e6c093'
  on-primary-fixed: '#2a1800'
  on-primary-fixed-variant: '#5c421f'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e1e3e4'
  tertiary-fixed-dim: '#c5c7c8'
  on-tertiary-fixed: '#191c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#fff8f4'
  on-background: '#1e1b18'
  surface-variant: '#e9e1db'
  misty-white: '#FDFDFD'
  charcoal-soot: '#2C2C2E'
  warm-walnut: '#5D4037'
  steam-gray: '#E5E5E7'
  brass-accent: '#C5A059'
typography:
  display-lg:
    fontFamily: EB Garamond
    fontSize: 48px
    fontWeight: '500'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: EB Garamond
    fontSize: 36px
    fontWeight: '500'
    lineHeight: '1.2'
  headline-md:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: EB Garamond
    fontSize: 24px
    fontWeight: '400'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  stack-sm: 0.5rem
  stack-md: 1.5rem
  stack-lg: 4rem
  section-padding: 8rem
---

## Brand & Style

The brand identity centers on the concept of "Mindful Transition"—the fluid movement between a bright, efficient premium lunch and a soulful, atmospheric evening experience. The design system bridges traditional Korean hospitality with modern urban sophistication, targeting professionals in Gangnam who seek a sanctuary from their fast-paced environment.

The visual style is a blend of **Minimalism** and **Tactile Modernism**. It prioritizes generous negative space to evoke a sense of calm (the "Cloud" aspect) while utilizing rich, organic textures and high-quality typography to represent the "Sot" (the earthen pot). The emotional response should be one of quiet luxury, warmth, and culinary precision. Key visual hallmarks include soft-focus photography, subtle grain textures reminiscent of Korean hanji paper, and a refined use of light to signify the passage of time from day to night.

## Colors

The palette is inspired by the materials of a traditional Korean kitchen and the ethereal quality of rising steam. 

- **Primary (Warm Walnut/Oak):** Represents the wooden trays and interior architecture. It provides the grounding warmth necessary for a dining brand.
- **Secondary (Brass/Gold):** Used sparingly for premium accents, such as interactive states, iconography, and high-tier menu highlights, mimicking the brass tableware (Yughi).
- **Misty White & Steam Gray:** These serve as the primary background and canvas colors. They are "off-white" to avoid clinical coldness, creating a soft, cloud-like atmosphere.
- **Charcoal Soot:** Reserved for typography and deep structural elements. It provides high-contrast legibility without being as harsh as pure black.

For the "Dual-Drive" transition, the interface should subtly shift its background luminance: using `misty-white` predominantly during the day and transitioning to `charcoal-soot` with `warm-walnut` accents for the evening "Pub" mode.

## Typography

This design system uses a classic pairing of a sophisticated Serif and a functional Sans-serif to represent the brand's "Tradition meets Modernity" ethos.

- **EB Garamond (Headlines):** Chosen for its calligraphic elegance and historical weight. It should be used for brand statements, menu titles, and section headers. Use "Optical Sizing" where available to maintain grace at large sizes.
- **Manrope (Body & Labels):** A modern, geometric sans-serif that offers exceptional readability. Its balanced proportions ensure that functional information (pricing, descriptions, location) feels contemporary and clean.

**Editorial Style:** 
- Use *Italic* Garamond for sub-captions or poetic brand messaging.
- Use Uppercase Manrope with increased letter spacing for small labels and utility links to provide a structured, "architectural" feel.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop to maintain an editorial, magazine-like feel, while transitioning to a fluid model on mobile. 

- **Whitespace:** Emphasize vertical rhythm. Use large `section-padding` to let hero imagery and typography "breathe," simulating the "Cloud" brand concept.
- **Grid:** A 12-column grid is used for the desktop. Menu items are typically arranged in 2 or 3 columns to ensure ample room for descriptions.
- **Mobile Adaptation:** On mobile, margins tighten to 20px, and large display types scale down to remain accessible. Complex tables (like the menu) should reflow into vertical cards to maintain legibility.
- **Asymmetry:** Occasionally break the grid with overlapping images or offset text blocks to create a more dynamic, "artisanal" visual interest.

## Elevation & Depth

To maintain a sophisticated and minimalist aesthetic, the design system avoids heavy shadows. Instead, it uses **Tonal Layers** and **Ambient Shadows**.

- **Surface Tiers:** Use subtle shifts in background color (e.g., `misty-white` on `steam-gray`) to define containers.
- **Soft Diffusion:** For cards and floating elements, use extremely diffused, low-opacity shadows (e.g., 4% opacity with a 30px blur) to create a "lifting" effect like a cloud, rather than a hard physical drop.
- **Glassmorphism:** Apply backdrop blurs on navigation bars and overlays. This mimics the appearance of steam on glass and allows the rich food photography to bleed through subtly as the user scrolls.

## Shapes

The shape language is **Soft (0.25rem)**. While the brand is "Cloud," it is also "Sot" (structure and pottery). 

- Elements like buttons and input fields use a subtle 4px radius to feel refined and intentional rather than "bubbly."
- **Featured Cards:** Larger containers may use `rounded-lg` (8px) to soften the layout.
- **Imagery:** Photography should occasionally use a larger radius or even a circular "organic" mask to represent the circular opening of a Sot-bap pot.
- **Icons:** Use thin-stroke (1.5px or 2px) icons with rounded caps to match the typography's elegance.

## Components

- **Buttons:** 
  - *Primary:* Solid `charcoal-soot` with `misty-white` text for high-impact CTA.
  - *Secondary:* Outlined `primary_color` (Warm Walnut) with a 1px stroke.
  - *Ghost:* `brass-accent` text with no border, used for secondary actions.
- **Cards:** Use a `misty-white` background with a very thin `steam-gray` border. Focus on "Product First"—the image should take up at least 60% of the card area.
- **Menu Lists:** Clean horizontal lines separating items. Use `headline-sm` for dish names and `label-md` in `brass-accent` for prices.
- **Inputs:** Minimalist style; only a bottom border that changes to `primary_color` on focus. No heavy boxing.
- **Chips/Badges:** Used for "Day" or "Night" indicators. Small, pill-shaped with `steam-gray` backgrounds and `charcoal-soot` text.
- **The "Cloud" Transition Toggle:** A custom UI element that allows users to switch between the Day (Lunch) and Night (Pub) menu, triggering a site-wide color mode shift from Light to Dark.