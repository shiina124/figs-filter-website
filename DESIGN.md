---
name: Fig & Filter Narrative
colors:
  surface: '#fff8f8'
  surface-dim: '#e1d8d9'
  surface-bright: '#fff8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf1f2'
  surface-container: '#f5eced'
  surface-container-high: '#efe6e7'
  surface-container-highest: '#e9e0e1'
  on-surface: '#1e1b1c'
  on-surface-variant: '#4d444b'
  inverse-surface: '#342f30'
  inverse-on-surface: '#f8eeef'
  outline: '#7e747c'
  outline-variant: '#cfc3cc'
  surface-tint: '#755377'
  primary: '#331736'
  on-primary: '#ffffff'
  primary-container: '#4a2c4d'
  on-primary-container: '#ba94bb'
  inverse-primary: '#e3b9e3'
  secondary: '#7d5700'
  on-secondary: '#ffffff'
  secondary-container: '#ffc55f'
  on-secondary-container: '#755100'
  tertiary: '#1b2500'
  on-tertiary: '#ffffff'
  tertiary-container: '#303b0f'
  on-tertiary-container: '#98a66f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6fe'
  primary-fixed-dim: '#e3b9e3'
  on-primary-fixed: '#2c1030'
  on-primary-fixed-variant: '#5b3c5e'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#f5bd58'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5f4100'
  tertiary-fixed: '#dbe9ac'
  tertiary-fixed-dim: '#bfcd92'
  on-tertiary-fixed: '#161f00'
  on-tertiary-fixed-variant: '#404b1e'
  background: '#fff8f8'
  on-background: '#1e1b1c'
  surface-variant: '#e9e0e1'
  fig-deep: '#4A2C4D'
  amber-glow: '#D9A441'
  paper-white: '#FAF6F0'
  ink-black: '#221E1F'
typography:
  headline-xl:
    fontFamily: EB Garamond
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: EB Garamond
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 42px
  headline-lg:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  headline-md:
    fontFamily: EB Garamond
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Source Sans 3
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Source Sans 3
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Source Sans 3
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
  price-display:
    fontFamily: Source Sans 3
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  max-width-content: 1100px
---

## Brand & Style

The design system for Fig & Filter is built on a "Warm Editorial" aesthetic. It balances the artisanal, tactile nature of a local roastery with a dry, plainspoken wit. The brand avoids the typical high-tech minimalism of modern SaaS in favor of a look that feels "baked-in"—authentic, slightly intellectual, but deeply welcoming.

The style is **Minimalist with a Tactile Edge**. It prioritizes heavy whitespace and superior typography to evoke a premium feel, while using a warm color palette to ensure the brand remains approachable rather than cold. The dry-humoured personality is expressed through a rhythmic layout and the juxtaposition of serious serif headings with "unfiltered" photography.

- **Primary Motif:** Clean, structured columns that feel like a high-end food journal.
- **Visual Tone:** Grounded, unpretentious, and reliable.
- **Art Direction:** Photography should be warm-toned, focusing on the textures of flour, coffee crema, and the physical shopfront.

## Colors

This color palette is inspired by the organic transition of ripening figs and the golden hue of freshly baked bread. 

- **Primary (Fig Deep):** Used for navigation, primary buttons, and characterful headings. It provides the "soul" of the design.
- **Secondary (Amber Glow):** Strictly an accent color. Used for small UI highlights, icons, or text decorations. It must never be used for body text to ensure readability.
- **Background (Paper White):** A warm, off-white base that mimics high-quality stationery. It reduces the harsh contrast of pure white and supports the "warm" brand personality.
- **Neutral (Ink Black):** Reserved for high-legibility body text and foundational UI borders.

## Typography

The typography strategy creates a conversation between a classic, literary serif and a utilitarian, modern sans-serif.

- **Headlines:** `EB Garamond` is used to convey the "character" and "intellectual" side of the brand. It should be used for all page titles and section headers.
- **Body & Interface:** `Source Sans 3` provides a neutral, highly readable counterpoint. It handles the "plainspoken" aspect of the brand voice.
- **Price Information:** Use `tabular-nums` for price lists in the menu to ensure perfect vertical alignment across different price points.
- **Scaling:** Mobile headings scale down significantly to ensure the address and hours remain visible "above the fold" on the Visit and Home pages.

## Layout & Spacing

This design system uses a **Fluid Grid** model with a mobile-first philosophy.

- **Mobile:** A single-column layout is mandatory. Margins are kept tight (20px) to maximize content space while maintaining an "airy" feel.
- **Desktop:** Transition to a 12-column grid. The Catering and Menu pages utilize a maximum of two columns to maintain the editorial feel and prevent line lengths from becoming too wide for comfortable reading.
- **Rhythm:** An 8px baseline grid governs all vertical spacing. Elements like the "opening hours" table on the Visit page should use generous padding to feel accessible and clear.
- **The "Fold" Rule:** On the Home and Visit pages, the most critical data (Address/Hours) must be structured to appear within the first 600px of vertical height on a standard mobile device.

## Elevation & Depth

To maintain the "warm and plainspoken" feel, this design system avoids heavy shadows or complex gradients. 

- **Tonal Layers:** Depth is created through subtle color blocking. Use a slightly darker tint of the background color or a very thin (0.5px) Ink Black border to define "Catering Packages" or "Menu Categories."
- **Flat Surface Philosophy:** Most components sit directly on the Paper White background. 
- **Interactive States:** When a primary button is hovered, it doesn't lift with a shadow; instead, it shifts slightly in tone or uses a subtle inner-glow to feel "pressed" or "active," reinforcing a tactile, physical metaphor.

## Shapes

The shape language is "Softly Architectural." 

- **Primary Radius:** A subtle 4px (0.25rem) radius is used for buttons and input fields. This keeps the design feeling modern and friendly without becoming "bubbly" or overly playful.
- **Imagery:** Photographs should maintain sharp corners or very subtle rounding to mimic printed photographs in a journal.
- **Tables:** Opening hours and menu lists use straight lines and sharp corners to emphasize the "plainspoken" and "direct" nature of the information.

## Components

### Buttons
- **Primary:** Solid `Fig Deep` background with `Paper White` text. No shadow. The label uses `label-caps` for a structured, authoritative look.
- **Secondary:** Text-only with an underline in `Amber Glow`. Used for the Menu link on the Home page to ensure it doesn't compete with the "Find Us" CTA.

### Cards (Catering Packages)
- Use a `Paper White` background with a thin `Ink Black` border. 
- Headers for packages use `headline-md`. 
- Prices are featured prominently using `price-display`.

### Menu Lists
- Items are listed in a single column (stacked) on mobile. 
- Use a "Leader Line" or simple whitespace separation between the item name and the price.
- Dietary markers (V, VG, GF) are small, circular tags in `Amber Glow` with `Ink Black` text.

### Input Fields (Contact/Enquiry)
- Simple bottom-border only or a very thin four-sided border. 
- Typography defaults to `body-md`. 

### Footer
- The footer is a grounded block of `Fig Deep` with `Paper White` text. This provides a strong visual "end" to the page and anchors the essential contact information.