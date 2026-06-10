---
name: Luciole Design System
colors:
  surface: '#f5faff'
  surface-dim: '#bfdef4'
  surface-bright: '#f5faff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#e9f5ff'
  surface-container: '#ddf1ff'
  surface-container-high: '#d1ecff'
  surface-container-highest: '#c8e7fd'
  on-surface: '#001e2d'
  on-surface-variant: '#40484b'
  inverse-surface: '#143444'
  inverse-on-surface: '#e3f3ff'
  outline: '#70787c'
  outline-variant: '#c0c8cb'
  surface-tint: '#306576'
  primary: '#003441'
  on-primary: '#ffffff'
  primary-container: '#0f4c5c'
  on-primary-container: '#87bbce'
  inverse-primary: '#9acee1'
  secondary: '#3d6751'
  on-secondary: '#ffffff'
  secondary-container: '#bfedd1'
  on-secondary-container: '#436d57'
  tertiary: '#003347'
  on-tertiary: '#ffffff'
  tertiary-container: '#004b66'
  on-tertiary-container: '#70bce4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b6ebfe'
  primary-fixed-dim: '#9acee1'
  on-primary-fixed: '#001f28'
  on-primary-fixed-variant: '#114d5d'
  secondary-fixed: '#bfedd1'
  secondary-fixed-dim: '#a4d1b6'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#254f3a'
  tertiary-fixed: '#c2e8ff'
  tertiary-fixed-dim: '#84d0f8'
  on-tertiary-fixed: '#001e2c'
  on-tertiary-fixed-variant: '#004d68'
  background: '#f5faff'
  on-background: '#001e2d'
  surface-variant: '#c8e7fd'
typography:
  display-lg:
    fontFamily: Quicksand
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Quicksand
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Quicksand
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  tagline-italic:
    fontFamily: Playfair Display
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 28px
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

The brand identity is built around the concept of a "glow in the dark"—inspired by its namesake firefly. It targets a youthful, academic, and creative demographic that seeks a "third space" that is both productive and restorative. The aesthetic is a fusion of **Modern Minimalism** and **Soft Organicism**, prioritizing serenity, clarity, and "Pinterest-worthy" visual harmony.

The emotional response should be one of "quiet energy." By utilizing a cool-toned palette and generous whitespace, the UI feels breathable and high-end yet approachable. The style avoids harsh geometric rigidity in favor of soft corners and fluid transitions, evoking a sense of comfort and quality.

## Colors

The palette is anchored in deep, aquatic teals and refreshing mints to create a calming, professional atmosphere. 

- **Primary (#0F4C5C):** Used for high-impact structural elements like navigation bars, primary headers, and main action buttons. It provides the necessary weight to the design.
- **Secondary (#A8D5BA):** A soft mint used for subtle accents, success states, and decorative background shapes.
- **Accent (#247BA0):** An energetic ocean blue reserved for interactive cues, text links, and secondary call-to-actions.
- **Surfaces:** The background uses a crisp off-white to maintain a fresh feel, while cards utilize a pale aqua to create a soft, layered depth without relying on heavy shadows.

## Typography

The typographic hierarchy balances playfulness with readability. 

- **Headlines:** Quicksand provides a friendly, rounded terminal that feels welcoming and youthful. Use Bold weights for hierarchy.
- **Body:** DM Sans is used for its exceptional legibility and low-contrast geometric structure, ensuring that menu items and long-form descriptions remain clear.
- **Accents:** Playfair Display (Italic) is used sparingly for taglines, quotes, or "chef’s notes" to add a touch of editorial sophistication and luxury.

## Layout & Spacing

This design system employs a **Fluid Grid** model with generous internal padding to maintain its "breathable" quality. 

- **Desktop:** 12-column grid with 48px margins. Content should be centered with a max-width of 1200px to prevent excessive line lengths.
- **Mobile:** 4-column grid with 16px margins.
- **Rhythm:** Use an 8px base unit. Component spacing should favor `stack-md` (24px) to ensure elements never feel crowded. Negative space is a functional element here; do not be afraid of large vertical gaps between sections.

## Elevation & Depth

The design uses **Tonal Layering** combined with **Ambient Shadows** to create a sense of soft tactility.

- **Level 0 (Base):** Off-white background (#F8FBF9).
- **Level 1 (Cards):** Pale aqua surface (#E0F2EF) with no shadow. This creates a flat, clean container.
- **Level 2 (Interactive/Hover):** When a card or button is hovered, it lifts using a soft, diffused shadow: `0px 10px 30px rgba(15, 76, 92, 0.08)`. The shadow should be tinted with the Primary color rather than pure black to maintain the "fresh" aesthetic.
- **Glassmorphism:** Use a light backdrop blur (12px) for sticky navigation bars to allow the background colors to peak through, maintaining the airy feel.

## Shapes

The shape language is consistently rounded to mirror the friendly terminals of the Quicksand typeface.

- **Small Components:** Buttons and input fields use a 12px (`rounded-md`) radius.
- **Large Components:** Cards and modals use a 16px (`rounded-lg`) radius.
- **Decorative Elements:** Use perfectly circular "firefly" dots of varying sizes (4px to 12px) scattered subtly in the background or near headings to reinforce the brand narrative.

## Components

- **Buttons:** Primary buttons feature a solid #0F4C5C fill with white text. Secondary buttons use a #247BA0 outline with a 2px stroke. All buttons have a 12px corner radius.
- **Cards:** Defined by the #E0F2EF surface color. They should not have borders; depth is created through the subtle color shift from the off-white background.
- **Icons:** Use 2px outlined icons in Primary teal. Avoid filled icons to keep the interface feeling light and "sketched."
- **Input Fields:** Use a white fill with a 1px #A8D5BA border. On focus, the border thickens to 2px Primary teal.
- **Chips/Badges:** Use the Secondary mint (#A8D5BA) with Primary teal text for category tags (e.g., "Seasonal," "Vegan").
- **Specialty Decor:** Implement a "sparkle" component—a 2px stroke star or circle—that appears near the cursor or as a fixed decorative element in the corners of featured cards.