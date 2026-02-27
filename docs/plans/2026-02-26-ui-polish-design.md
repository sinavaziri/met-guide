# UI Polish: Component-Level Redesign

## Goal

Take Met Guide from "good foundation" to "feels like a real museum app" through targeted polish — no structural changes, no new features.

## Design Direction

Museum-elegant: refined, minimal, serif headings, muted tones, generous whitespace. The Met's own brand as north star.

## Changes

### 1. Icon & Visual Language Overhaul

Replace all emoji icons with a consistent SVG icon set (Lucide or Phosphor, thin-stroke style).

- 1.5px stroke weight, `currentColor` for theme-awareness
- Sizing: 20px inline, 24px cards, 32px feature callouts
- Affected areas: quick action cards, tour cards, empty states, scan page, bottom nav indicators

### 2. Typography & Spacing Refinement

No new fonts — tighten the existing Fraunces + Outfit pairing.

- **Headings**: Slight negative tracking (`-0.02em`) on large Fraunces headings
- **Body text**: Line-height 1.6-1.7 for narration text
- **`.museum-label`**: Use consistently across all pages for section headers (some pages currently use regular bold text)
- **Spacing rhythm**: Standardize on 8px base (8, 16, 24, 32, 48). Eliminate inconsistent jumps between `space-y-4`, `space-y-6`, `gap-3`, `gap-4`

### 3. Component Polish

**Cards:**
- Replace gradient backgrounds on quick action cards with subtle `border` + refined hover states
- Let icon and text carry the visual weight

**Buttons:**
- Define 3 clear variants: primary (met-red fill), secondary (outlined), ghost (text-only)
- Apply consistently across all pages

**Image loading:**
- Add `bg-stone-100` placeholder with smooth crossfade on load
- Refine the existing `blur-[2px]` transition for smoother feel

**Bottom nav:**
- Widen active indicator from `w-1 h-0.5` dot to `w-4 h-0.5 rounded-full` pill

**Audio player:**
- Move progress bar to a thin line above the player (separate from player body)
- Add more breathing room between player and bottom nav

### 4. Screen-Level Refinements

**Home:**
- Give featured artwork image more room — reduce surrounding padding, let it bleed closer to edges
- Apply `.museum-label` treatment to section headers like "Quick Actions"

**Artwork Detail:**
- Tighten the info section below the image — group related fields, add whitespace between logical sections (dates vs. dimensions vs. provenance)
- Maintain existing sticky header and zoom behavior

**Scan:**
- Replace large circular emoji container with refined camera SVG icon
- Restyle tips section from bulleted list to calm instruction card

**Search / Favorites / Tours:**
- Icon swap and spacing consistency from earlier sections
- No structural changes

## Out of Scope

- New features or pages
- UX flow changes
- New dependencies beyond an icon library
- Backend changes
