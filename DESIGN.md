---
name: Cinematic Engineer
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#bfc8c9'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#899294'
  outline-variant: '#40484a'
  surface-tint: '#95d0d8'
  primary: '#d5faff'
  on-primary: '#00363c'
  primary-container: '#a5e1e9'
  on-primary-container: '#27656d'
  inverse-primary: '#29676e'
  secondary: '#b1cbce'
  on-secondary: '#1c3437'
  secondary-container: '#324b4d'
  on-secondary-container: '#a0babd'
  tertiary: '#f7f0ff'
  on-tertiary: '#350097'
  tertiary-container: '#dbd0ff'
  on-tertiary-container: '#6331eb'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b0edf5'
  primary-fixed-dim: '#95d0d8'
  on-primary-fixed: '#001f23'
  on-primary-fixed-variant: '#044f56'
  secondary-fixed: '#cde7ea'
  secondary-fixed-dim: '#b1cbce'
  on-secondary-fixed: '#051f22'
  on-secondary-fixed-variant: '#324b4d'
  tertiary-fixed: '#e7deff'
  tertiary-fixed-dim: '#ccbeff'
  on-tertiary-fixed: '#1e0060'
  on-tertiary-fixed-variant: '#4c00d3'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display:
    fontFamily: Geist
    fontSize: 4.5rem
    fontWeight: '200'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  h1:
    fontFamily: Geist
    fontSize: 3rem
    fontWeight: '300'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Geist
    fontSize: 2rem
    fontWeight: '400'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Geist
    fontSize: 1.125rem
    fontWeight: '300'
    lineHeight: '1.7'
    letterSpacing: 0em
  body-md:
    fontFamily: Geist
    fontSize: 1rem
    fontWeight: '300'
    lineHeight: '1.6'
    letterSpacing: 0em
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 0.875rem
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1200px
  gutter: 2rem
  section-padding: 8rem
  stack-sm: 0.5rem
  stack-md: 1.5rem
  stack-lg: 4rem
---

## Brand & Style

The design system is engineered for a high-end, futuristic software engineering portfolio. It balances technical precision with a cinematic, immersive atmosphere. The brand personality is "The Architect of the Future"—authoritative, sophisticated, and innovative. 

The aesthetic is rooted in **Glassmorphism** and **Minimalism**, utilizing deep layers of translucency and light-refraction effects to create a sense of depth within a digital void. The goal is to evoke a feeling of "high-fidelity tech" through the use of subtle motion, glowing accents, and expansive negative space. It mimics the interface of a premium developer tool or a high-end startup’s product landing page.

## Colors

The palette is anchored in a "Deep Dark" environment. The primary background is a near-black (#000000) with a secondary layer at #111111 to define structure. 

- **Primary & Secondary:** Drawn from the inspiration, `#A5E1E9` and `#D8F3F6` serve as the "Light Source" colors. These are used for primary actions, highlight text, and the "glow" emitters.
- **Accents:** A tertiary purple/indigo (#7042F8) is introduced to create the "Cyan to Purple" cinematic gradient required for the futuristic aesthetic.
- **System:** Gradients should transition from the icy cyan (#A5E1E9) to a deep slate or muted purple to represent technical sophistication.

## Typography

This design system utilizes **Geist** for its core identity, leveraging its ultra-light weights to achieve a premium, technical look. Headlines should use high contrast—either very large and thin or smaller and bold—to create visual hierarchy.

**JetBrains Mono** is introduced as a secondary label font for metadata, tags, and small technical indicators, reinforcing the software engineer persona. Line heights are generous to maintain the "spacious" layout requirement, and letter spacing is tightened on large displays to maintain a cohesive, editorial feel.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy for the main content container to ensure readability, while background decorative elements (glows and blurs) are fluid and bleed to the edges of the viewport.

- **Grid:** A 12-column grid with wide gutters (32px) to allow the "Glass" components enough breathing room to show their edge highlights.
- **Rhythm:** Use a 4px base unit. Section vertical spacing is intentionally aggressive (128px+) to emphasize the minimalist, "spacious" aesthetic. 
- **Alignment:** Consistent left-alignment for body text, with centered display headers for cinematic impact.

## Elevation & Depth

Depth is not achieved through traditional shadows, but through **additive light and blur**:

1.  **Base Layer:** Solid #000000.
2.  **Ambient Layer:** Large, low-opacity radial gradients (blobs) in cyan and purple (#A5E1E9 at 5-10% opacity) floating behind content.
3.  **Glass Layer:** Surfaces use a background blur (32px - 64px) with a semi-transparent fill (`rgba(255, 255, 255, 0.03)`).
4.  **Border Layer:** Components are defined by 1px "hairline" borders. On hover, these borders should transition into a gradient (Cyan to Purple) to simulate a "light-up" effect.

## Shapes

The shape language is **Soft** but disciplined. 0.25rem (4px) or 0.5rem (8px) corners are the standard. This maintains a "technical" and "sharp" feel compared to overly rounded "bubbly" designs. Large cards and containers should use the `rounded-lg` (8px) setting, while small buttons and tags use the base `rounded` (4px).

## Components

### Glowing Buttons
Buttons are the primary focal point.
- **Primary:** Background of #A5E1E9, black text. It features a CSS `box-shadow` or `drop-shadow` of the same color with a 20px blur at low opacity to create a "bloom" effect.
- **Ghost:** Transparent background with the hairline border. On hover, the border glows and the text shifts to white.

### Glass Cards
Cards must use `backdrop-filter: blur()`. 
- **Interaction:** On hover, the card should subtly scale (1.02x) and the border-color should animate from a solid grey to a cyan-purple gradient.

### Input Fields
Inputs are minimal: a bottom-border only, or a very subtle glass fill. The cursor/caret should be the primary color (#A5E1E9).

### Animated Indicators
- **Pulse:** Small circular indicators (for "Available for Work" status) should have a soft, infinite pulse animation using the primary color.
- **Scroll Progress:** A thin, 2px gradient line at the top of the viewport.

### Chips & Tags
Technical skills are displayed in mono-type chips with a `rgba(255,255,255,0.05)` fill and no border, keeping the interface clean and professional.