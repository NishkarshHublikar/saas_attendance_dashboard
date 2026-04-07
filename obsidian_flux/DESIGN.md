# Design System Specification: The Obsidian Layer

## 1. Overview & Creative North Star
**Creative North Star: "The Digital Architect"**

This design system is not a template; it is a high-end editorial framework designed to feel like a bespoke physical space. We move beyond the "standard SaaS" look by prioritizing **Atmospheric Depth** over structural rigidity. 

To achieve a signature visual identity, we break the "grid-box" mentality. Instead of placing content into static containers, we treat the UI as a series of floating, translucent layers. Through intentional asymmetry, expansive whitespace, and high-contrast typography, we create an experience that feels both authoritative and ethereal. The goal is "High-Trust Minimalism"—where every pixel feels intentional, and luxury is communicated through what we *omit*.

---

## 2. Colors & Surface Philosophy
The palette is rooted in deep, midnight tones (`#060e20`) to create a sense of infinite depth.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or layout divisions. Boundaries must be defined solely through background color shifts.
*   **Example:** A `surface-container-low` section sitting directly on a `surface` background. The transition is felt, not seen.

### Surface Hierarchy & Nesting
Depth is created by "stacking" tonal tiers. Avoid flat layouts by nesting containers using the following logic:
*   **Base Layer:** `surface` (#060e20)
*   **Structural Sections:** `surface-container-low` (#06122d)
*   **Active Content Areas:** `surface-container` (#05183c)
*   **Prominent Interaction Points:** `surface-container-high` (#031d4b)

### The "Glass & Gradient" Rule
To elevate the experience beyond generic dark modes, use **Glassmorphism** for all floating elements (modals, dropdowns, sticky headers). 
*   **Implementation:** Use a semi-transparent `surface-variant` with a `backdrop-blur` of 12px to 20px.
*   **Signature Textures:** Apply a linear gradient (Top-Left to Bottom-Right) transitioning from `primary` to `primary-container` at 15% opacity over hero sections to provide a "sheen" that flat colors lack.

---

## 3. Typography
We utilize the **Inter** font family exclusively, relying on its mathematical precision to convey professionalism.

*   **Display (lg/md):** Reserved for high-impact hero statements. Use `on-surface` with a letter-spacing of `-0.02em`.
*   **Headline (lg/md/sm):** Use these to anchor sections. Headlines should have ample breathing room—never crowd a headline with a sub-header.
*   **Title (lg/md/sm):** Used for card titles and navigation.
*   **Body (lg/md/sm):** Our primary communication tool. Always use `on-surface-variant` (#91aaeb) for secondary body text to reduce visual vibration against the dark background.
*   **Labels:** Use `label-md` in All-Caps with `+0.05em` letter-spacing for high-end metadata or category tags.

---

## 4. Elevation & Depth: Tonal Layering
Traditional shadows and borders are crude tools. We use light and tone to imply physics.

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` section. This creates a "recessed" or "carved" look that feels more premium than a raised card.
*   **Ambient Shadows:** For floating elements (Toasts, Popovers), use a "Deep Diffusion" shadow. 
    *   *Shadow:* `0 20px 50px -12px rgba(0, 0, 0, 0.5)`. 
    *   *Tint:* Ensure the shadow has a hint of the `background` color to avoid a "muddy" appearance.
*   **The "Ghost Border" Fallback:** If accessibility requires a border, use `outline-variant` at **15% opacity**. This "Ghost Border" provides a hint of structure without breaking the seamless aesthetic.
*   **Edge Highlights:** On high-tier containers, apply a 1px top-border using `outline` at 10% opacity to simulate a "specular highlight" on the edge of a piece of glass.

---

## 5. Components

### Buttons
*   **Primary:** A subtle gradient from `primary` to `primary_dim`. 2xl rounded. No border. Text color: `on-primary`.
*   **Secondary:** Glass-style. `surface-container-highest` background at 40% opacity with a `backdrop-blur`.
*   **Tertiary:** Ghost style. No background. `on-surface` text. Interaction: `surface-container-low` background on hover.

### Input Fields
*   **Style:** No visible border. Use `surface-container-lowest` as the background fill.
*   **Focus State:** Transition the background to `surface-container-high` and add a 1px `primary` Ghost Border (20% opacity).
*   **Sizing:** Generous padding (12px 16px) to emphasize the premium feel.

### Cards & Lists
*   **Rule:** Divider lines are strictly forbidden. 
*   **Separation:** Use `80px` of vertical whitespace between major list groups or shift the background tone from `surface` to `surface-container-low`.
*   **Rounding:** Always use the `xl` (1.5rem) or `2xl` (if customized) scale for cards to maintain a soft, approachable silhouette.

### Toast Notifications
*   **Design:** Floating glass pills. Use `surface-bright` at 80% opacity with a heavy `backdrop-blur`.
*   **Positioning:** Bottom-right, staggered entrance animation (slide + fade).

---

## 6. Do’s and Don’ts

### Do
*   **DO** use whitespace as a functional element. If a layout feels "off," add more padding.
*   **DO** use `tertiary` (#9093ff) sparingly as a "laser-focus" accent for notifications or active states.
*   **DO** use Loading Skeletons that pulse with a gradient from `surface-container` to `surface-container-high`.

### Don't
*   **DON'T** use 100% white (#FFFFFF) for text. Use `on-surface` (#dee5ff) to prevent eye strain in dark mode.
*   **DON'T** use standard 4px or 8px corners. This system requires the "oversized" look of `xl` and `full` rounding to feel modern.
*   **DON'T** use heavy drop shadows. If a shadow feels "visible," it is too strong. It should only be "felt" as depth.
*   **DON'T** crowd the UI. If you can fit four columns, try using three with more breathing room.