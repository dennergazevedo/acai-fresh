---
name: Vibrant Acai
colors:
  surface: '#fbf9f4'
  surface-dim: '#dbdad5'
  surface-bright: '#fbf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ee'
  surface-container: '#f0eee9'
  surface-container-high: '#eae8e3'
  surface-container-highest: '#e4e2dd'
  on-surface: '#1b1c19'
  on-surface-variant: '#4d4351'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f1ec'
  outline: '#7f7383'
  outline-variant: '#d0c2d3'
  surface-tint: '#843ab4'
  primary: '#4e0078'
  on-primary: '#ffffff'
  primary-container: '#6a1b9a'
  on-primary-container: '#da9cff'
  inverse-primary: '#e4b5ff'
  secondary: '#9431a6'
  on-secondary: '#ffffff'
  secondary-container: '#ef85fe'
  on-secondary-container: '#720186'
  tertiary: '#00390e'
  on-tertiary: '#ffffff'
  tertiary-container: '#005318'
  on-tertiary-container: '#72c875'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#f4d9ff'
  primary-fixed-dim: '#e4b5ff'
  on-primary-fixed: '#2f004b'
  on-primary-fixed-variant: '#6a1b9a'
  secondary-fixed: '#ffd6ff'
  secondary-fixed-dim: '#f8acff'
  on-secondary-fixed: '#350040'
  on-secondary-fixed-variant: '#780e8c'
  tertiary-fixed: '#9ff79f'
  tertiary-fixed-dim: '#83da85'
  on-tertiary-fixed: '#002105'
  on-tertiary-fixed-variant: '#005318'
  background: '#fbf9f4'
  on-background: '#1b1c19'
  surface-variant: '#e4e2dd'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-bold:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  section-gap: 120px
  content-gap: 24px
  container-max: 1280px
  gutter: 24px
  margin: 32px
---

## Brand & Style

This design system is built to evoke a sense of high-energy health and refreshing indulgence. The brand personality is "Freshly Energetic," targeting health-conscious urbanites and fitness enthusiasts who value both aesthetics and nutrition. 

The visual style blends **Modern Minimalism** with **Organic Tactility**. It uses ample white space and high-quality food photography to create a "clean eating" atmosphere, while employing vibrant, fruit-inspired colors to maintain a high-energy pulse. UI elements are soft and approachable, avoiding harsh edges to mirror the smooth, blended texture of a premium açaí bowl.

## Colors

The palette is derived directly from the ingredients. 
- **Primary (Deep Purple):** Used for headlines and primary brand anchors to provide depth and represent the dense richness of the açaí berry.
- **Secondary (Bright Açaí Purple):** Used for primary calls-to-action and active states to provide a vibrant, energetic pop.
- **Tertiary (Leaf Green):** Reserved for "Freshness Accents"—badges, health callouts, and success states—reminding the user of natural, plant-based origins.
- **Background (Off-White):** A soft, creamy neutral that prevents the high-contrast purples from feeling too clinical or harsh, mimicking the color of shredded coconut or hemp seeds.

## Typography

This design system utilizes **Plus Jakarta Sans** for headlines to provide a friendly, rounded, and highly modern geometric feel. The heavy weights (Bold/ExtraBold) are essential for creating an appetizing visual hierarchy. 

**Be Vietnam Pro** is used for body copy and labels. Its slightly warmer and more contemporary character ensures that even long descriptions of ingredients feel approachable and easy to digest. Tight letter-spacing is applied to headlines to maintain a punchy, editorial look.

## Layout & Spacing

The design system employs a **12-column fixed grid** for desktop, centering the content at a maximum width of 1280px to ensure readability. 

Spacing follows a strict 8px rhythmic scale. Large vertical gaps (120px+) between landing page sections are encouraged to give the high-quality imagery "room to breathe," reinforcing the premium nature of the brand. Layout components should prioritize asymmetrical groupings of text and image to create a dynamic, energetic flow that guides the eye downward.

## Elevation & Depth

To maintain a "clean and fresh" aesthetic, this design system avoids heavy, muddy shadows. Instead, it utilizes:
- **Tonal Layers:** Using slight variations of the off-white background to define card areas.
- **Ambient Purple Shadows:** Very soft, diffused shadows (30px+ blur) with a low-opacity purple tint (#6A1B9A at 8%) are used on primary buttons and featured product cards to make them feel like they are floating over the surface.
- **Micro-depth:** Hover states should involve a slight upward lift (2-4px) and an increase in shadow diffusion rather than a color change alone.

## Shapes

The shape language is consistently **Rounded**. Sharp corners are strictly avoided to maintain the friendly and organic brand personality. 

Large containers and product cards should use `rounded-xl` (1.5rem) to mimic the curves of bowls and fruit. Buttons and input fields use `rounded-lg` (1rem) for a comfortable, "squishy" tactile feel that invites interaction.

## Components

- **Buttons:** Primary buttons use a solid Bright Açaí Purple with white text. Secondary buttons use a Leaf Green ghost style (border only) to emphasize "add-on" or "secondary" actions like checking ingredients.
- **Chips (Toppings):** Used for ingredient tags. These should have a light Leaf Green background with dark green text to signify freshness.
- **Cards:** Product cards should feature a subtle 1px border in a slightly darker cream than the background, with images of açaí bowls breaking the top boundary for a 3D effect.
- **Input Fields:** Search or "Customize your bowl" fields use a thick 2px border that turns Bright Açaí Purple when focused.
- **Nutrition Badges:** Small, circular badges in Leaf Green used to highlight "Vegan," "GF," or "Protein Rich" attributes.
- **Progressive Disclosure (The "Build-A-Bowl" stepper):** Uses a horizontal line with rounded nodes, transitioning from Off-White to Deep Purple as the user completes steps.