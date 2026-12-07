# `<CodeBac/>` — Design System Specification (`DESIGN.md`)

## 1. Visual Identity & Aesthetic Direction
- **Brand:** `<CodeBac/>` — Interactive Egyptian Baccalaureate CS Platform.
- **Core Aesthetic:** Tactile Bento UI framed by high-contrast **Dark Bezels** (`#020101`), soft airy light canvases (`#EFF4F8`), playful pastel accents (Ice Halo, Butter Pill, Lavender), and custom **3D Clay-Style SVG Avatars**.
- **Tone:** Friendly, modern, gamified, and structured for high-school CS students (zero clutter, clear visual hierarchy, and instant feedback).

---

## 2. Color Palette & Design Tokens

### Core Neutrals & Surfaces
| Token Name | CSS Variable | Hex | Usage |
| :--- | :--- | :--- | :--- |
| **Child of Light** | `--child-of-light` | `#EFF4F8` | Primary page background, inner workspace canvas, light pill fills |
| **Pure White** | — | `#FFFFFF` | Bento cards, modals, input backgrounds, flashcard front face |
| **Tudor Ice** | `--tudor-ice` | `#C4CFCE` | Subtle card borders, dividers, inactive progress tracks |
| **Charon** | `--charon` | `#A1A19C` | Muted labels, timestamps, placeholders, unit sub-labels |
| **Smokehouse** | `--smokehouse` | `#706155` | Body copy, secondary descriptions, muted icon accents |
| **Cascades** | `--cascades` | `#273E41` | Deep teal brand accent, active preset cards, flashcard back face, secondary button borders |
| **Vantablack** | `--vantablack` | `#020101` | Primary headings, dark bezel navbar & app frame, primary CTAs, tilted achievement pills |

### Signature Pastel Accents
| Token Name | CSS Variable | Hex | Usage |
| :--- | :--- | :--- | :--- |
| **Ice Halo** | `--ice-halo` | `#DFF3F7` | Hero top gradient, primary progress fills, Run Code CTA, console output text |
| **Butter Pill** | `--butter-pill` | `#FFF0A8` | Secondary progress fills, `+50 XP` badges, #1 rank badge, flashcard code highlights |
| **Lavender Card** | `--lavender-card` | `#F3D4FE` | Featured video micro-lesson card, text selection highlight, category badges |

### Gradients
- **Hero Surface:** `linear-gradient(to bottom, #DFF3F7, #EFF4F8, #EFF4F8)`
- **Final CTA Dark Bezel:** `linear-gradient(to bottom right, #020101, #131f21, #273E41)`

---

## 3. Typography

### Font Families
- **Primary UI & Headings:** `'Plus Jakarta Sans', system-ui, sans-serif`
  - Weights: `400` (Regular), `500` (Medium), `600` (SemiBold), `700` (Bold), `800` (ExtraBold)
- **Code, Brand & Badges:** `'JetBrains Mono', monospace`
  - Weights: `500` (Medium), `700` (Bold)

### Type Scale & Hierarchy
- **Hero H1:** `text-4xl sm:text-5xl lg:text-6xl` (`36px`–`60px`), `font-extrabold`, `tracking-tight`, `leading-[1.08]`, `#020101`
- **Section H2:** `text-3xl sm:text-4xl` (`30px`–`36px`), `font-extrabold`, `tracking-tight`, `#020101`
- **Card / Panel Title:** `text-lg sm:text-xl` (`18px`–`20px`), `font-extrabold`, `#020101`
- **Body Copy:** `text-sm sm:text-base` (`14px`–`16px`), `leading-relaxed`, `#706155`
- **Micro Labels & Unit Badges:** `text-[10px]`–`text-xs` (`10px`–`12px`), `font-mono font-bold` or `font-semibold`

---

## 4. Elevation, Shadows & Border Radii

### Custom Shadows
- **`shadow-bento`:** `0 10px 30px -10px rgba(2, 1, 1, 0.06)` — Default elevation for white Bento cards.
- **`shadow-lifted`:** `0 22px 45px -12px rgba(2, 1, 1, 0.18)` — Hover/active state for tilted peer cards & flipped flashcards.
- **`shadow-bezel`:** `0 28px 70px -18px rgba(39, 62, 65, 0.25)` — Deep ambient shadow for `#020101` floating nav, app window, IDE, and CTA banners.

### Border Radius System
- **Pills, Buttons, Search Inputs, Top Nav:** `9999px` (`rounded-full`)
- **Outer Dark Bezel Containers:** `30px`–`38px` (`rounded-[30px] sm:rounded-[38px]`)
- **Inner Workspace & Primary Bento Cards:** `24px`–`28px` (`rounded-[24px]`, `rounded-[26px]`, `rounded-[28px]`)
- **Nested Elements (Code blocks, list rows, progress bars):** `12px`–`16px` (`rounded-xl`, `rounded-2xl`)

---

## 5. Layout Architecture & Sections

1. **Sticky Dark Bezel Navigation:** Floating `max-w-7xl` `#020101` pill navbar with `<CodeBac/>` mono logo, minimalist icon+text links, `EN / عربي` language toggle (`#273E41`), and high-contrast `Start Free` button (`#EFF4F8`).
2. **Hero + Interactive Platform Preview:**
   - Centered copy block with dual CTAs (Primary `#020101` solid pill + Secondary `#FFFFFF` with `2px #273E41` border) and overlapping 3D avatar social proof pill.
   - **Iconic App Window:** `#020101` bezel framing an `#EFF4F8` 12-column workspace:
     - **Left (8 cols):** *My Peers & Lessons* — live search bar + 2×3 Bento grid (5 peer unit cards + 1 central Lavender play card) + active lesson summary banner.
     - **Right (4 cols):** *Leaderboard* — `This Week / All Time` segmented toggle, crowned `#1` champion with tilted `#020101` pill, and ranked rows `#2–#6` with pastel circular rank badges.
3. **Curriculum Tracks Bento:** Category filter pills (`All`, `Python Core`, `Algorithms`, `Web & SQL`, `Bac Exam Prep`) controlling a 3-column grid of unit cards with pastel progress bars.
4. **Zero-Setup Browser Sandbox (IDE):** 12-column split (5 cols for 3 interactive Baccalaureate exercise presets + 7 cols for dark `#020101` / `#273E41` code editor, live console output, and animated `+50 XP` badge).
5. **3D Flashcards & Mastery Snapshot:** 2-column split featuring an interactive 3D-flipping flashcard deck alongside a Student & Parent Weekly Mastery card (SVG progress ring, 7-day study bar chart, and mock exam countdown).
6. **Peer Stories & FAQ Accordion:** 3-column testimonial grid with 3D avatars and tilted achievement badges, followed by a clean expandable FAQ accordion.
7. **Dark Bezel Final CTA & Multi-Column Footer:** Gradient dark bezel card with quick email join form and instant confirmation pill, above a structured 4-column `#EFF4F8` footer.

---

## 6. Signature Component Patterns

### Tilted Active Peer Card (`.peer-card.is-tilted`)
- **Default:** White card, `rounded-[24px]`, `shadow-bento`.
- **Active / Selected State:** `transform: rotate(-3deg) translateY(-6px) scale(1.03)`, `shadow-lifted`, `z-index: 20`.
- **Footer Pill:** `#EFF4F8` track with a pastel progress fill (`#DFF3F7` or `#FFF0A8`), duration timestamp, and mini audio/pulse waveform SVG.

### Featured Lavender Play Card
- Background `#F3D4FE` with subtle `#e3b8f5` border, decorative floating mono code glyphs (`</>`, `{ }`, `=>`), centered circular white play button, and `"Keep watching 08:30"` pill.

### Tilted Achievement Pills
- Compact `#020101` pill with white bold text (`10px`–`12px`) and `-rotate-2` tilt (e.g., `100% completed`, `14-Day Streak 🔥`, `99% Mock Score`).

### 3D Clay-Style SVG Avatars
- Built with multi-stop `radialGradient` skin/clothing shading, soft forehead specular highlights, rosy cheeks, matte `#020101` eyes with white catchlights, distinct hairstyles (bun, curly, bob, beanie, parted), and optional gold crown for `#1` leaderboard champions.

---

## 7. Motion & Micro-Interactions

- **Primary Easing Curve:** `cubic-bezier(0.22, 1, 0.36, 1)` used across card tilts, hovers, 3D flips, and modal entrances.
- **3D Flashcard Flip:** `perspective: 1100px`, `transform-style: preserve-3d`, `rotateY(180deg)` over `0.65s`.
- **Ambient Floating Vectors (`floatSlow`):** `4.5s`–`5.2s` infinite ease-in-out vertical bob (`-6px`) with subtle `3deg` rotation.
- **Pop-In Feedback (`popIn`):** `0.4s` spring-like scale (`0.8 -> 1.06 -> 1`) for modals, `+50 XP` badges, and form confirmations.
- **Button Press Feedback:** `active:scale-95` on primary CTAs and interactive pills.

---

## 8. Localization & Accessibility
- **Bilingual Ready:** Supports instant `EN / عربي` switching with automatic `dir="ltr"` / `dir="rtl"` toggling on text containers.
- **Contrast:** High-contrast `#020101` on `#EFF4F8`/`#FFFFFF` and `#EFF4F8`/`#DFF3F7` on `#020101`/`#273E41` dark bezels.
- **Responsive Breakpoints:** Mobile-first Tailwind grid (`sm`, `md`, `lg`, `xl`), collapsible desktop nav links, and touch-friendly rounded tap targets.