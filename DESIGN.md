# Design System Specification: The Blueprint Collective

## 1. Overview & Creative North Star
**Creative North Star: "The Digital Architect"**

This design system moves beyond the "SaaS dashboard" aesthetic into the realm of high-end architectural precision. It is built to feel like a high-performance CAD environment—precise, authoritative, and sophisticated. We reject the "flat" web; instead, we embrace **Technical Layering**. 

The system breaks the standard grid through **Intentional Asymmetry**. Large-scale technical data is balanced by expansive negative space, using a "Blueprint Layout" philosophy where elements are anchored by their relationship to the viewport’s edges rather than centered containers. We use overlapping surfaces and high-contrast typography scales to create an editorial feel that suggests both high-tech AI capabilities and the timelessness of structural engineering.

---

## 2. Color & Tonal Architecture
The palette is rooted in a deep, nocturnal foundation of slates and charcols, punctuated by a high-frequency "Architectural Emerald."

*   **Foundation:** The `surface` (`#0b1326`) and `surface_container` tiers provide a multi-dimensional dark mode that avoids the "pure black" trap, maintaining depth and legibility.
*   **The Action Axis:** `primary` (`#e9feff`) and `primary_container` (`#00f5ff`) are used for high-signal interactions, evoking the glow of a backlit drafting table.

### The "No-Line" Rule
**Designers are prohibited from using 1px solid borders for sectioning.** 
Structure is defined through background shifts. A `surface_container_low` section sitting on a `surface` background creates a clear, sophisticated boundary without the visual noise of a stroke.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. 
*   **Base:** `surface_dim` or `surface`.
*   **Primary Content Area:** `surface_container_low`.
*   **Active Modules/Cards:** `surface_container`.
*   **Popovers/Floating Tools:** `surface_container_highest`.

### The "Glass & Gradient" Rule
Floating panels (sidebars, toolbars) must utilize **Glassmorphism**. Apply `surface_container_high` at 80% opacity with a `20px` backdrop-blur. To give CTAs "soul," use a subtle linear gradient from `primary` to `primary_container` at a 135-degree angle.

---

## 3. Typography: Technical Authority
We employ a dual-font strategy to balance architectural character with data density.

*   **Display & Headlines (Space Grotesk):** This typeface brings a geometric, "engineered" look. Use `display-lg` (3.5rem) with tighter letter-spacing (-0.02em) for hero moments.
*   **Interface & Data (Inter):** Inter handles the heavy lifting. Its tall x-height ensures that complex architectural specs and AI-generated labels remain legible at `label-sm` (0.6875rem).

**Editorial Hint:** Use `display-sm` for section headers but set them in `on_surface_variant` to create a sophisticated, low-contrast hierarchy that doesn't compete with the primary data.

---

## 4. Elevation & Depth
In this system, elevation is a function of light and tone, not just shadows.

### The Layering Principle
Achieve "lift" by stacking tiers. Place a `surface_container_lowest` card on a `surface_container_low` section. This creates a "recessed" or "etched" look, mimicking architectural blueprints.

### Ambient Shadows
For floating elements (Modals, Context Menus), use **Ambient Shadows**:
*   **Color:** `#060e20` (a tinted version of the background).
*   **Values:** `0px 24px 48px`, Opacity: `8%`. This ensures the shadow feels like a natural obstruction of light rather than a "fuzzy grey glow."

### The "Ghost Border" Fallback
If a border is required for high-density data tables, use a **Ghost Border**: `outline_variant` at 15% opacity. Never use 100% opaque strokes.

---

## 5. Components & Primitives

### Buttons: The Kinetic Edge
*   **Primary:** Gradient of `primary` to `primary_container`. `0.25rem` (DEFAULT) radius. No border. Text is `on_primary`.
*   **Secondary:** `surface_container_highest` background with a Ghost Border.
*   **Tertiary:** Transparent background, `label-md` uppercase with 0.05em letter spacing.

### Cards: The Monolith
Forbid divider lines. Use vertical white space (`spacing-8`) to separate content blocks. 
*   **Style:** `surface_container_low` background, `xl` (0.75rem) corner radius.

### Input Fields: The Precision Grid
*   **Default:** `surface_container_lowest` background. 
*   **Focus:** A 1px Ghost Border becomes 100% opaque `surface_tint`.
*   **Typography:** All inputs use `body-md` (Inter).

### Specialized Components
*   **The Spec-Sheet List:** Used for architectural metadata. Items are separated by a background shift on hover (`surface_container_high`) rather than a line.
*   **Blueprint Chips:** Minimalist tags using `secondary_container` with `label-sm` text. Use for material types or AI confidence scores.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical margins. If the left margin is `spacing-12`, the right can be `spacing-24` to create an editorial feel.
*   **Do** use `tertiary_container` for "Warning" or "Optimization Needed" states—it provides a sophisticated gold accent that complements the emerald.
*   **Do** prioritize "Breathing Room." High-tech tools often feel cluttered; distinguish this system by doubling the standard vertical padding between major modules.

### Don’t:
*   **Don't** use pure white (`#FFFFFF`) for text. Always use `on_surface` or `on_surface_variant` to maintain the nocturnal high-end aesthetic.
*   **Don't** use rounded "pill" buttons unless they are Selection Chips. Action buttons must remain `0.25rem` (DEFAULT) to feel structural.
*   **Don't** use standard "drop shadows." If it doesn't look like ambient light in a dark room, it’s too heavy.