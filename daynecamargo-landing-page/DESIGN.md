---
name: Narrative Architect
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#554248'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#877179'
  outline-variant: '#dac0c8'
  surface-tint: '#a3336d'
  primary: '#a3336d'
  on-primary: '#ffffff'
  primary-container: '#f272ae'
  on-primary-container: '#6c0041'
  inverse-primary: '#ffb0cf'
  secondary: '#006a6a'
  on-secondary: '#ffffff'
  secondary-container: '#78f6f5'
  on-secondary-container: '#007070'
  tertiary: '#715b2d'
  on-tertiary: '#ffffff'
  tertiary-container: '#b59a66'
  on-tertiary-container: '#443207'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd8e5'
  primary-fixed-dim: '#ffb0cf'
  on-primary-fixed: '#3d0023'
  on-primary-fixed-variant: '#851854'
  secondary-fixed: '#78f6f5'
  secondary-fixed-dim: '#58d9d9'
  on-secondary-fixed: '#002020'
  on-secondary-fixed-variant: '#004f50'
  tertiary-fixed: '#fddfa5'
  tertiary-fixed-dim: '#e0c38b'
  on-tertiary-fixed: '#261a00'
  on-tertiary-fixed-variant: '#584418'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display:
    fontFamily: Bricolage Grotesque
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Bricolage Grotesque
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Bricolage Grotesque
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Bricolage Grotesque
    fontSize: 24px
    fontWeight: '600'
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
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  section-gap-desktop: 120px
  section-gap-mobile: 64px
  grid-margin: 24px
  grid-gutter: 24px
  container-max-width: 1280px
---

## Brand & Style

The brand personality sits at the intersection of a high-end animation production house and a meticulous writer’s desk. It balances the **vibrant, expressive energy** of visual storytelling with the **rigorous structure** required for narrative auditing. 

The design style is a hybrid of **Modern Minimalism** and **High-Contrast Editorial**. It uses whitespace not just for aesthetics, but as a functional tool to provide "breathing room" between complex story beats. The aesthetic should feel organized, intentional, and creatively charged, evoking a sense of "clarity within the chaos of creation." 

Targeting creators, publishers, and studios, the UI must feel reliable enough to handle professional audits while remaining visually stimulating enough to resonate with artists.

## Colors

The palette uses **Rosa Intenso (#F272AE)** as the primary driver for action and focus. This color represents the creative spark and energy of the scriptwriting process.

- **Primary (Rosa Intenso):** Used for primary CTAs, active states, and key brand moments.
- **Secondary (Turquesa):** Used for structural elements, secondary icons, and narrative "anchors."
- **Accent (Beige):** Used for paper-like surfaces, dividers, or subtle highlights that prevent the design from feeling too clinical.
- **Light Accent (Rosa Pastel):** Reserved for hover states, background tints for specific content modules, and soft highlights.
- **Background (Off-White):** A "Blanco Grisáceo" base that reduces eye strain compared to pure white, mimicking high-quality script paper.

## Typography

This design system pairs the idiosyncratic, high-character energy of **Bricolage Grotesque** for headlines with the utilitarian precision of **Inter** for body text.

- **Headlines:** Should be bold and impactful. Bricolage Grotesque provides a "comic-adjacent" feel without sacrificing professionalism. Use tight line heights for large display text to mimic comic book lettering.
- **Body Text:** Inter ensures that long-form script audits and narrative breakdowns remain highly legible across all devices.
- **Hierarchy:** Use the `label-md` for technical annotations, metadata, or categories within the Narrative Audit sections.

## Layout & Spacing

The layout follows a **Fixed Grid** model to mirror the structured nature of a script or storyboard. 

- **Desktop:** A 12-column grid with a max width of 1280px. Content is centered. 
- **Tablet:** 8-column grid with 32px margins. 
- **Mobile:** 4-column grid with 16px margins.

Spacing is generous. Use `section-gap-desktop` to clearly separate different narrative services. The "Auditoría Narrativa" sections should utilize a modular grid where cards and breakdown lists align strictly to the vertical rhythm, emphasizing "Order and Clarity."

## Elevation & Depth

To maintain the "creative workspace" aesthetic, this design system avoids heavy, blurry shadows in favor of **Tonal Layering** and **Structural Outlines**.

- **Surfaces:** Use the Beige (#F2D49B) and Rosa Pastel (#F2A0C6) to create subtle depth without relying on shadows.
- **Outlines:** Use thin, low-contrast borders (1px) in a slightly darker version of the background color to define card boundaries.
- **Active Elevation:** When a card is hovered, it should not "float" with a shadow; instead, it should receive a solid 4px offset "hard shadow" in Turquesa (#36BFBF) or Rosa Intenso (#F272AE) to mimic pop-art or comic book aesthetics.

## Shapes

The shape language is **Rounded (Level 2)**. 

- **Standard Elements:** Buttons, input fields, and tags use a 0.5rem (8px) radius. 
- **Container Elements:** Large cards for narrative audits use a 1rem (16px) radius.
- **Interactive Accents:** Small circular elements (like bullet points or status indicators) should be perfectly round to contrast against the structured grid.

## Components

### Buttons & CTAs
- **Primary:** Rosa Intenso background with white text. Bold weight. On hover, apply a 4px hard-shadow offset in Turquesa.
- **Secondary:** Transparent background with a 2px Turquesa border.

### Narrative Audit Cards
- Cards use the Off-White background with a thin Beige border.
- Include a vertical "accent bar" on the left side of the card using the Secondary Turquesa to denote different audit categories.
- Typography inside cards should be strictly hierarchical: Headline-md for the title, Body-md for the description.

### Input Fields
- Clean, 1px bordered boxes using a muted version of the Turquesa color. 
- Focused states should change the border color to Rosa Intenso.

### Narrative Breakdown Lists
- Used for structural audits. Each item is separated by a 1px horizontal rule in Rosa Pastel.
- Use the `label-md` for step numbers (e.g., 01, 02, 03) in Rosa Intenso to create a clear sequence.

### Chips & Tags
- Used for genre or platform tagging (e.g., "Webtoon", "Shonen").
- Pill-shaped with Rosa Pastel background and dark grey text.