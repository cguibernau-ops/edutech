---
name: Cognitive Nexus
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4a4451'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#7b7483'
  outline-variant: '#ccc3d3'
  surface-tint: '#7048b1'
  primary: '#340070'
  on-primary: '#ffffff'
  primary-container: '#4b208b'
  on-primary-container: '#ba91ff'
  inverse-primary: '#d5bbff'
  secondary: '#00658d'
  on-secondary: '#ffffff'
  secondary-container: '#2dbcfe'
  on-secondary-container: '#004866'
  tertiary: '#312300'
  on-tertiary: '#ffffff'
  tertiary-container: '#4c3800'
  on-tertiary-container: '#cf9e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ecdcff'
  primary-fixed-dim: '#d5bbff'
  on-primary-fixed: '#270058'
  on-primary-fixed-variant: '#572e97'
  secondary-fixed: '#c6e7ff'
  secondary-fixed-dim: '#82cfff'
  on-secondary-fixed: '#001e2d'
  on-secondary-fixed-variant: '#004c6b'
  tertiary-fixed: '#ffdf9a'
  tertiary-fixed-dim: '#f8be06'
  on-tertiary-fixed: '#251a00'
  on-tertiary-fixed-variant: '#5a4300'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Lexend
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Lexend
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Lexend
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  caption:
    fontFamily: Lexend
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 0.5rem
  sm: 1rem
  md: 1.5rem
  lg: 2.5rem
  xl: 4rem
  gutter: 24px
  margin: 32px
---

## Brand & Style

The design system is engineered for the intersection of advanced technology and immersive pedagogy. It evokes a sense of "Future-Forward Learning"—where professional reliability meets vibrant exploration. The brand personality is inquisitive, precise, and empowering, targeting lifelong learners and educators who demand high-tech efficiency without sacrificing human engagement.

The visual style is a hybrid of **Modern Corporate** and **Glassmorphism**. It utilizes clean, structured layouts to ensure trust and clarity, while employing semi-transparent surfaces and soft background blurs to suggest a digital "canvas" of infinite possibility. High-contrast accent colors from the brand palette provide energy and focal points, ensuring the interface feels alive and reactive.

## Colors

The palette is anchored by a deep, authoritative Purple (`#4B208B`) which represents the "Nexus" of knowledge. This is balanced by a high-tech Cyan (`#00AEEF`) used for primary actions and technical indicators. 

- **Primary:** Deep Purple for navigation, headers, and core brand moments.
- **Secondary:** Vibrant Cyan for links, primary buttons, and active states.
- **Accent:** Sun Yellow (`#FFC415`) is used sparingly for achievements, highlights, and notifications to provide a burst of pedagogical warmth.
- **Status:** Crimson (`#9E1B46`) serves as the functional color for errors or critical alerts.
- **Base:** The environment relies on pure whites and extremely light cool-gray washes to maintain a "clean-room" high-tech aesthetic.

## Typography

Typography is chosen for maximum readability and a technical edge. **Space Grotesk** is used for headings to provide a geometric, futuristic feel that aligns with the "Beeverso" inspiration. For body copy and labels, **Lexend** is utilized specifically for its pedagogical benefits; it was designed to reduce visual stress and improve reading fluency, making it ideal for educational content.

### Localization (Spanish Support)
Since Spanish text is typically 15–25% longer than English, the design system utilizes generous line heights and flexible container widths. Avoid fixed-width buttons where possible to accommodate longer descriptors like "Continuar" vs "Go" or "Configuración" vs "Settings."

## Layout & Spacing

The design system employs a **12-column fluid grid** for web interfaces and a **4-column grid** for mobile. The spacing rhythm is based on a 4px baseline shift to maintain mathematical harmony.

Layouts should favor ample whitespace to reduce cognitive load. Group related educational concepts using "islands" of content, separated by `lg` (2.5rem) spacing. Padding within containers should be consistent to reinforce the structured, professional feel of the platform.

## Elevation & Depth

Depth is communicated through **Tonal Layering** and **Glassmorphism**. Rather than traditional heavy shadows, this system uses:

1.  **Level 0 (Base):** Solid white or very light gray background.
2.  **Level 1 (Cards/Panels):** White surfaces with a subtle 1px border (`#4B208B` at 10% opacity) and a soft, diffused ambient shadow (15% opacity, 20px blur).
3.  **Level 2 (Overlays/Modals):** Semi-transparent white (80% opacity) with a `backdrop-filter: blur(12px)`. This creates the high-tech, glass-like effect.

Interaction feedback should use "glow" effects (inner shadows or drop shadows matching the accent color) rather than traditional lifting, emphasizing the digital, luminescent nature of the UI.

## Shapes

The shape language is consistently **Rounded** (0.5rem base radius). This strikes a balance between the precision of a sharp corner and the friendliness of a pill-shape. 

- **Standard Buttons:** `0.5rem` (rounded)
- **Cards & Chat Bubbles:** `1rem` (rounded-lg)
- **Input Fields:** `0.5rem` (rounded)
- **Voice Interface Nodes:** `3rem` (pill-shaped/circular)

Large container shapes for decorative background elements may use asymmetrical organic curves to mirror the "Beeverso" fluid aesthetic, but functional UI components must remain geometrically disciplined.

## Components

### Buttons & Inputs
Buttons feature high-contrast fills. Primary buttons use the Cyan (`#00AEEF`) with white text. Secondary buttons use an outline of the Purple (`#4B208B`). Inputs must have clear floating labels to support accessibility and ensure the Spanish language descriptors remain visible during interaction.

### Voice-Activated Chatbot Interface
The chatbot is a centerpiece of the high-tech experience.
- **The "Pulse":** A circular, pill-shaped avatar that uses a CSS animation (wave or scale) to indicate it is listening. 
- **Voice Visualizer:** A thin, multi-colored line (using the primary and secondary colors) that reacts to audio input frequency.
- **Chat Bubbles:** Use Level 2 elevation (Glassmorphism) to distinguish the bot’s AI-generated responses from the user’s input.

### Educational Elements
- **Progress Trackers:** Linear bars using the Cyan-to-Purple gradient.
- **Achievement Chips:** Small, high-saturation chips using the Yellow (`#FFC415`) accent to celebrate student success.
- **Cards:** Content cards should include a "Quick Look" icon in the top right, utilizing the brand's secondary color for high visibility.