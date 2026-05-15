---
name: Phantasmagoria
colors:
  surface: '#131317'
  surface-dim: '#131317'
  surface-bright: '#39393d'
  surface-container-lowest: '#0e0e12'
  surface-container-low: '#1b1b1f'
  surface-container: '#1f1f23'
  surface-container-high: '#2a292e'
  surface-container-highest: '#353439'
  on-surface: '#e5e1e7'
  on-surface-variant: '#e3beb8'
  inverse-surface: '#e5e1e7'
  inverse-on-surface: '#303034'
  outline: '#aa8984'
  outline-variant: '#5a403c'
  surface-tint: '#ffb4a8'
  primary: '#ffb4a8'
  on-primary: '#690000'
  primary-container: '#8b0000'
  on-primary-container: '#ff907f'
  inverse-primary: '#b52619'
  secondary: '#d7bde9'
  on-secondary: '#3b284b'
  secondary-container: '#554166'
  on-secondary-container: '#c8afda'
  tertiary: '#e6c364'
  on-tertiary: '#3d2e00'
  tertiary-container: '#c9a84c'
  on-tertiary-container: '#503d00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#920703'
  secondary-fixed: '#f1daff'
  secondary-fixed-dim: '#d7bde9'
  on-secondary-fixed: '#251335'
  on-secondary-fixed-variant: '#523f63'
  tertiary-fixed: '#ffe08f'
  tertiary-fixed-dim: '#e6c364'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#584400'
  background: '#131317'
  on-background: '#e5e1e7'
  surface-variant: '#353439'
typography:
  display-lg:
    fontFamily: ebGaramond
    fontSize: 56px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: 0.05em
  headline-lg:
    fontFamily: ebGaramond
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: ebGaramond
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.2'
  body-lg:
    fontFamily: literata
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: literata
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: ebGaramond
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.1em
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1200px
---

## Brand & Style
This design system translates the surrealism of "Alice in Wonderland" into a gothic, "elegant nightmare" aesthetic. It targets an audience that appreciates literary depth, dark romanticism, and high-end macabre storytelling. 

The design style is a hybrid of **Minimalism** (focused on negative space and heavy blacks) and **Glassmorphism**, though the latter is used to simulate "distorted mirrors" rather than modern tech. The interface should evoke an unsettling yet sophisticated atmosphere—somber, curious, and physically layered. Visuals are grounded in 19th-century occultism, utilizing subtle grain textures to mimic aged parchment and deep-sea shadows.

## Colors
The palette is dominated by **Obsidian** and **Midnight Blue** tones to create an infinite depth of field. 

- **The Reds (#8B0000, #4A0000):** Used sparingly for critical actions or "clues," representing the Queen's influence and the underlying danger.
- **The Purples and Lilacs (#2D1B3D, #C8B8D4):** Provide the dreamlike, spectral quality that distinguishes this from a standard horror theme.
- **The Golds (#C9A84C):** Reserved for "Curiouser and Curiouser" moments—interactive highlights and precious artifacts.

Every surface should have a subtle 5-10% noise/grain overlay to break the digital perfection of the #050508 background.

## Typography
The typography is a dialogue between the authoritative and the eccentric. 

- **Display & Headlines:** Use **ebGaramond** (as a proxy for the requested *Cinzel*) to maintain a classical, high-contrast serif look. Headlines should frequently use `uppercase` and increased `letter-spacing` to feel like inscriptions on a tomb or a formal invitation to a tea party.
- **Body Text:** **Literata** (proxy for *IM Fell English*) provides the "bookish" readability required for long-form narrative. Use the `italic` variant as the default for descriptive text to enhance the feeling of a personal journal or a dream log.
- **Special Accents:** For decorative moments where legibility is secondary to atmosphere, use tight line heights and spectral-white colors.

## Layout & Spacing
The layout follows a **Fixed Grid** model on desktop to mimic the pages of a book, transitioning to a flexible fluid model on mobile. 

We embrace "Dead Space"—heavy, intentional margins that isolate elements, making them feel like specimens on a dark velvet tray. 
- **The 12-Column Grid:** On desktop, use wide 64px margins. Content should often be centered or asymmetrical to create a sense of unease.
- **Vertical Rhythm:** Use a 4px baseline, but allow for generous "breathing room" (32px, 48px, or 64px gaps) between sections to prevent the dark colors from feeling claustrophobic.

## Elevation & Depth
Depth in the design system is achieved through "Chromatic Smog" and "Obsidian Layers" rather than standard shadows.

1.  **Tonal Layers:** `background_surface` (#0D0D15) containers sit atop `background_main` (#050508).
2.  **Backdrop Blurs:** Use heavy blurs (20px+) on overlays to simulate looking through a distorted looking-glass.
3.  **Vignettes:** Every major screen or card should have a subtle inner-radial gradient that darkens towards the edges, focusing the user's eye on the "spectral" center.
4.  **Shadows:** When used, shadows are not black, but `deep_red` (#4A0000) or `obsidian_purple` (#2D1B3D), creating a faint glow or "stain" beneath floating elements.

## Shapes
The shape language is strictly **Sharp (0px)**. 

Curves are perceived as too friendly and organic for this gothic narrative. Rectilinear containers, sharp corners, and needle-thin borders evoke the feeling of playing cards, mirrors, and old-world architecture. 

For specific "surprising" elements, use asymmetrical clips (e.g., a card with one corner cut at a 45-degree angle) to represent the fractured reality of the Wonderland environment.

## Components

- **Buttons:** Primary buttons use a `blood_red` fill with `spectral_white` text. Secondary buttons are ghost-style with a `gold_dim` 1px border. Hover states should trigger a "pulse" of `gold_burnished`.
- **Cards:** Cards have no background by default, only a thin 1px border in `accent_deep`. On hover, they transition to `background_surface` with a faint `obsidian_purple` glow.
- **Inputs:** Text fields are simple underlines in `text_muted`. When focused, the underline turns `blood_red` and the label floats upward in `gold_burnished`.
- **Chips/Labels:** Use `label-sm` typography. Chips are encased in sharp 1px borders with a very subtle `deep_red` background.
- **Lists:** List items are separated by "fading lines"—borders that are 100% opaque in the center and fade to 0% at the edges.
- **Alice-specific Components:** 
    - **The Looking Glass:** A decorative container with a high-contrast border and a grain-textured backdrop blur.
    - **The Clock:** A specialized circular progress indicator using `gold_burnished` strokes.