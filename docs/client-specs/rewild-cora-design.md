
---
name: Organic Intelligence
colors:
  surface: '#faf9f9'
  surface-dim: '#dadad9'
  surface-bright: '#faf9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f3'
  surface-container: '#efeeed'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e3e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#414849'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f0f0'
  outline: '#727879'
  outline-variant: '#c1c8c8'
  surface-tint: '#486366'
  primary: '#072427'
  on-primary: '#ffffff'
  primary-container: '#1f3a3d'
  on-primary-container: '#88a4a7'
  inverse-primary: '#afcccf'
  secondary: '#5d5f5d'
  on-secondary: '#ffffff'
  secondary-container: '#e2e3e1'
  on-secondary-container: '#636563'
  tertiary: '#002335'
  on-tertiary: '#ffffff'
  tertiary-container: '#023a53'
  on-tertiary-container: '#79a4c1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#cbe8eb'
  primary-fixed-dim: '#afcccf'
  on-primary-fixed: '#021f22'
  on-primary-fixed-variant: '#304b4e'
  secondary-fixed: '#e2e3e1'
  secondary-fixed-dim: '#c6c7c5'
  on-secondary-fixed: '#1a1c1b'
  on-secondary-fixed-variant: '#454746'
  tertiary-fixed: '#c7e7ff'
  tertiary-fixed-dim: '#a1cceb'
  on-tertiary-fixed: '#001e2e'
  on-tertiary-fixed-variant: '#1c4b65'
  background: '#faf9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e3e2e2'
  canvas-cream: '#FBFBF9'
  deep-forest: '#1F3A3D'
  sky-wash: '#8BB6D4'
  stone-text: '#2B2B2B'
  ink-black: '#1A1A19'
  moss-muted: '#6E7F75'
  sand-haze: '#F2F0E9'
typography:
  display-lg:
    fontFamily: Source Serif 4
    fontSize: 56px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Source Serif 4
    fontSize: 36px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Source Serif 4
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  italic-accent:
    fontFamily: Source Serif 4
    fontSize: inherit
    fontWeight: '400'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  section-gap: 120px
  content-gap: 48px
  container-max: 1120px
  gutter: 24px
  margin-mobile: 20px
---

## Brand & Style

This design system is built on a philosophy of "Humanist AI." It rejects the sterile, neon-on-black aesthetic of typical technology platforms in favor of a **painterly, sophisticated, and editorial** approach. The brand personality is grounded, intellectual, and calming, evoking the feeling of a well-curated print journal rather than a software dashboard.

The style is a blend of **Minimalism** and **Tactile Modernism**. It utilizes expansive white space, "warm" neutrals, and high-quality serif typography to establish authority. The distinctive edge comes from the use of watercolor-inspired backgrounds and organic textures that soften the digital experience, suggesting that while the technology is powerful, its purpose is to serve human connection and clarity.

## Colors

The color palette is anchored by "Canvas Cream" (#FBFBF9), a warm, paper-like neutral that replaces pure white to reduce eye strain and provide a more organic foundation. The primary brand color, "Deep Forest" (#1F3A3D), is used for high-emphasis elements and navigation, offering a sophisticated alternative to standard tech blues.

"Sky Wash" (#8BB6D4) and "Moss Muted" (#6E7F75) are used sparingly as accents or within illustrations to maintain the watercolor aesthetic. Text should primarily use "Stone Text" (#2B2B2B) for body copy to ensure a softer contrast than pure black, while "Ink Black" (#1A1A19) is reserved for bold headlines and primary calls to action. Backgrounds should leverage subtle gradients between Cream and Sand Haze to mimic the depth of a painted surface.

## Typography

The typography system relies on a high-contrast pairing of a literary serif and a functional sans-serif. **Source Serif 4** provides the "voice" of the brand—authoritative yet warm. It is used for all headlines and display text. A key stylistic signature of this system is the frequent use of *italicized serif* keywords within headlines to emphasize human-centric concepts.

**Inter** serves as the workhorse for body copy and UI labels. It should be set with generous line height (1.6) to maintain an airy, readable feel. In smaller UI components, such as tags or button labels, Inter should be used in a semi-bold weight with increased letter spacing to ensure legibility against textured backgrounds.

## Layout & Spacing

This design system employs a **Fixed Grid** layout for desktop, centered within the viewport to create a "contained" editorial feel. The container is capped at 1120px to prevent line lengths from becoming unreadable.

Spacing is governed by an 8px base unit, but emphasizes large vertical gaps (120px+) between sections to allow the watercolor backgrounds and imagery to "breathe." This creates a sense of luxury and unhurried exploration. On mobile, margins should be reduced to 20px, and section gaps should be scaled down to 64px to maintain momentum while preventing the layout from feeling cramped. Elements should often be grouped in asymmetrical clusters to mimic organic, non-linear movement.

## Elevation & Depth

Hierarchy is achieved through **Glassmorphism and Tonal Layering** rather than traditional shadows. 

1.  **The Canvas:** The bottom layer is the "Canvas Cream" or a watercolor texture.
2.  **Translucent Sheets:** Secondary containers (like cards or info blocks) use semi-transparent white backgrounds with a high-density backdrop blur (20px-40px). This allows the colors of the "under-painting" to peak through without sacrificing text legibility.
3.  **Soft Outlines:** Instead of shadows, use very fine, low-opacity borders (1px, 10% Deep Forest) to define the edges of glass containers.
4.  **Active Elements:** Primary buttons are solid "Ink Black" or "Deep Forest," sitting flat on the surface to provide a clear, tactile point of interaction.

## Shapes

The shape language is defined by **Soft Roundedness**. While the brand avoids the "bubbliness" of consumer-focused apps, it avoids sharp corners to remain approachable. 

- Standard components (buttons, small cards) use a 0.5rem (8px) radius.
- Large content containers and "Values" cards use a more pronounced 1rem (16px) radius to emphasize their role as distinct "sheets" of paper or glass. 
- Circular elements are reserved for icons and avatars only.

## Components

### Buttons
- **Primary:** Solid "Ink Black" background, white Inter text (medium weight), 8px radius. Use a small right-arrow icon for "Request a Demo."
- **Secondary/Ghost:** 1px border of "Deep Forest," "Stone Text," no fill.
- **Tertiary:** Text-only with a subtle underline that appears on hover.

### Cards
- Cards should utilize the "glass" style: a semi-transparent white fill (opacity 80%) with a 24px backdrop blur. 
- Content inside cards should be left-aligned with generous internal padding (32px).
- "Our Values" cards should use "Source Serif 4" for titles and "Inter" for descriptions.

### Tags / Chips
- Used for category labels (e.g., "The Gap," "The Reality"). 
- Small, pill-shaped, with a "Sand Haze" background and "Stone Text." No borders.

### Inputs & Fields
- Inputs should be understated: a bottom-border only or a very light "Sand Haze" fill. 
- Use "Inter" for placeholder text.

### Lists (Job Postings)
- Horizontal rows with thin, low-contrast separators.
- High-contrast "Apply now" buttons to the right to create a clear action-oriented scan-path.