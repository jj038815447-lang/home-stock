# LINE Design System (`DESIGN.md`)

## 1. Visual Tone & Principles
- Clean, approachable, high-legibility mobile-first UI inspired by the LINE Design System (https://designsystem.line.me/).
- Prioritize scannable hierarchy, generous touch targets, and clear light/dark mode contrast.
- Use brand green purposefully for primary actions, active states, and brand highlights rather than flooding every surface.

## 2. Color Tokens
- Brand Primary (LINE Green): #06C755
- Light mode surface & text:
  - Canvas / background: #FFFFFF
  - Primary text: #111111
  - Muted / secondary text: #666666 (keep UI text contrast at least 3.0:1 to 4.5:1)
  - Subtle divider / border: #E5E7EB
- Dark mode surface & text:
  - Canvas / background: #111111
  - Primary text: #FFFFFF
  - Elevated surface: #1E1E1E
- Semantic & status: clear tokens for success, warning, error, and info, with WCAG contrast across light and dark themes.

## 3. Typography
- Font stack: SF Pro Text / SF Pro Display, Hiragino Sans, Noto Sans Thai, Inter, system-ui, sans-serif. Weights 400, 500/600, 700.
- Scale: avoid body/UI text below 12px to 13px (14px to 16px for body copy). Pair headings with tight, balanced line-height.

## 4. Layout, Spacing & Grid
- Base increment: 4px.
- Horizontal screen margins: 16px left and right on mobile screens and inner cards.
- Grid: 4 columns on 375px mobile (16px outer margin, 12px gutter), 8 columns on tablets, 16 columns on desktop.

## 5. Components & UI Patterns
- Buttons: primary CTAs in #06C755 with high-contrast labels (#FFFFFF or #111111 depending on style), subtle secondary/outline buttons, full-width on mobile where appropriate.
- Cards & lists: grouped rows or cards with 12px to 16px corner radius, 16px internal padding, subtle separators or light elevation rather than heavy shadows.
- Navigation & modals: predictable top headers, bottom navigation bars, clean modal/sheet transitions with obvious close/back actions.

## 6. Do's & Don'ts
- Do: keep layouts uncluttered, respect 16px edge padding, test both light and dark surfaces.
- Don't: overuse neon or saturated gradients, shrink body text below 12px, or rely on low-contrast gray text for important labels.
