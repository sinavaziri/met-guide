# UI Polish Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Replace emoji icons with Lucide SVGs, tighten typography/spacing, and polish key components to make Met Guide feel museum-elegant.

**Architecture:** Pure frontend changes. Install `lucide-react`, then sweep through each page and shared component replacing emojis and refining styles. No backend changes, no new pages, no structural changes.

**Tech Stack:** Next.js 14, React 18, Tailwind CSS 3.4, lucide-react (new dependency)

---

### Task 1: Install lucide-react

**Files:**
- Modify: `package.json`

**Step 1: Install the dependency**

Run: `cd /Users/Sina/met-guide && npm install lucide-react`
Expected: Added to `dependencies` in package.json

**Step 2: Verify installation**

Run: `cd /Users/Sina/met-guide && node -e "require('lucide-react')"`
Expected: No error

**Step 3: Commit**

```bash
cd /Users/Sina/met-guide
git add package.json package-lock.json
git commit -m "chore: add lucide-react icon library"
```

---

### Task 2: Typography & spacing foundation

**Files:**
- Modify: `app/globals.css`
- Modify: `tailwind.config.ts`

**Step 1: Update globals.css typography**

In `app/globals.css`, update the `@layer base` section to add heading letter-spacing and improved line-height:

```css
h1, h2, h3, h4, h5, h6 {
  font-family: var(--font-fraunces), Georgia, serif;
  letter-spacing: -0.02em;
}
```

Update `.museum-label` in the `@layer components` section — add `font-weight: 500`:

```css
.museum-label {
  font-size: 11px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  font-variant: small-caps;
  color: rgb(41 37 36 / 0.6);
}
```

**Step 2: Add spacing and typography tokens to tailwind.config.ts**

Add `letterSpacing` and `lineHeight` extensions:

```typescript
const config: Config = {
  // ... existing content/darkMode
  theme: {
    extend: {
      colors: {
        // existing colors unchanged
      },
      letterSpacing: {
        'museum': '0.1em',
        'tight-heading': '-0.02em',
      },
      lineHeight: {
        'narration': '1.7',
      },
    },
  },
  plugins: [],
};
```

**Step 3: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 4: Commit**

```bash
cd /Users/Sina/met-guide
git add app/globals.css tailwind.config.ts
git commit -m "style: refine typography with tighter heading tracking and narration line-height"
```

---

### Task 3: Polish Home page — icons, cards, and spacing

**Files:**
- Modify: `app/page.tsx`

**Step 1: Add Lucide imports**

Replace emoji icons with Lucide imports at the top of the file:

```tsx
import { Camera, Search, Map, Heart, Shuffle, Palette } from 'lucide-react';
```

**Step 2: Replace emoji in error state**

Replace `<div className="text-4xl">🎨</div>` with:

```tsx
<Palette className="w-10 h-10 text-stone-400 dark:text-neutral-500" strokeWidth={1.5} />
```

**Step 3: Replace shuffle button emoji**

Replace the shuffle emoji span:

```tsx
{/* Old */}
<span className={`transition-transform duration-500 ${shuffling ? 'rotate-[360deg]' : ''}`}>
  🔀
</span>

{/* New */}
<Shuffle className={`w-4 h-4 transition-transform duration-500 ${shuffling ? 'rotate-[360deg]' : ''}`} strokeWidth={1.5} />
```

**Step 4: Replace My Collection link emoji**

Replace `<span className="text-xl">❤️</span>` with:

```tsx
<Heart className="w-5 h-5 text-met-red dark:text-met-gold" strokeWidth={1.5} />
```

**Step 5: Restyle quick action cards — remove gradients, add consistent borders**

Replace all three quick action Link components. Remove the gradient `bg-gradient-to-br from-met-red/5 to-met-red/10` etc. and replace with uniform styling:

Scan card:
```tsx
<Link
  href="/scan"
  className="p-4 bg-white dark:bg-neutral-900 rounded-2xl text-center transition-all
             hover:shadow-md active:scale-95
             border border-stone-200 dark:border-neutral-800
             hover:border-met-red/40 dark:hover:border-met-gold/40"
>
  <Camera className="w-6 h-6 mx-auto mb-2 text-met-red dark:text-met-gold" strokeWidth={1.5} />
  <span className="text-sm font-medium text-stone-700 dark:text-neutral-200">Scan</span>
  <p className="text-xs text-stone-500 dark:text-neutral-400 mt-1">Identify art</p>
</Link>
```

Search card:
```tsx
<Link
  href="/search"
  className="p-4 bg-white dark:bg-neutral-900 rounded-2xl text-center transition-all
             hover:shadow-md active:scale-95
             border border-stone-200 dark:border-neutral-800
             hover:border-met-red/40 dark:hover:border-met-gold/40"
>
  <Search className="w-6 h-6 mx-auto mb-2 text-met-red dark:text-met-gold" strokeWidth={1.5} />
  <span className="text-sm font-medium text-stone-700 dark:text-neutral-200">Search</span>
  <p className="text-xs text-stone-500 dark:text-neutral-400 mt-1">Find artwork</p>
</Link>
```

Tours card:
```tsx
<Link
  href="/tours"
  className="p-4 bg-white dark:bg-neutral-900 rounded-2xl text-center transition-all
             hover:shadow-md active:scale-95
             border border-stone-200 dark:border-neutral-800
             hover:border-met-red/40 dark:hover:border-met-gold/40"
>
  <Map className="w-6 h-6 mx-auto mb-2 text-met-red dark:text-met-gold" strokeWidth={1.5} />
  <span className="text-sm font-medium text-stone-700 dark:text-neutral-200">Tours</span>
  <p className="text-xs text-stone-500 dark:text-neutral-400 mt-1">Curated art</p>
</Link>
```

**Step 6: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 7: Commit**

```bash
cd /Users/Sina/met-guide
git add app/page.tsx
git commit -m "style: replace emojis with Lucide icons and simplify quick action cards on home page"
```

---

### Task 4: Polish Scan page — icons and tips card

**Files:**
- Modify: `app/scan/page.tsx`

**Step 1: Add Lucide imports**

```tsx
import { Camera, Search, AlertTriangle, HelpCircle, Check } from 'lucide-react';
```

**Step 2: Replace initial state camera emoji**

Replace the `<span className="text-5xl">📷</span>` inside the large circle with:

```tsx
<Camera className="w-12 h-12 text-met-red dark:text-met-gold" strokeWidth={1.5} />
```

**Step 3: Replace loading overlay search emoji**

Replace `<span className="text-2xl">🔍</span>` in the spinner center with:

```tsx
<Search className="w-6 h-6 text-white" strokeWidth={1.5} />
```

**Step 4: Replace error state emoji**

Replace `<div className="text-2xl">⚠️</div>` with:

```tsx
<AlertTriangle className="w-6 h-6 text-red-500 flex-shrink-0" strokeWidth={1.5} />
```

**Step 5: Replace not-artwork state emoji**

Replace `<div className="text-2xl">🤔</div>` with:

```tsx
<HelpCircle className="w-6 h-6 text-amber-500 flex-shrink-0" strokeWidth={1.5} />
```

**Step 6: Replace checkmark emojis in tips**

Replace `<span className="text-met-red dark:text-met-gold">✓</span>` (3 instances) with:

```tsx
<Check className="w-4 h-4 text-met-red dark:text-met-gold flex-shrink-0 mt-0.5" strokeWidth={2} />
```

**Step 7: Restyle tips section**

Remove the `border-l-2 border-met-gold/40` from the tips container and restyle as a card:

```tsx
<div className="bg-stone-50 dark:bg-neutral-900 rounded-2xl p-5 space-y-3
                border border-stone-200 dark:border-neutral-800">
```

**Step 8: Replace no-results emoji**

Replace `<div className="text-4xl mb-3">🔍</div>` in the no-results section with:

```tsx
<Search className="w-10 h-10 text-stone-400 dark:text-neutral-500 mb-3" strokeWidth={1.5} />
```

**Step 9: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 10: Commit**

```bash
cd /Users/Sina/met-guide
git add app/scan/page.tsx
git commit -m "style: replace emojis with Lucide icons and restyle tips card on scan page"
```

---

### Task 5: Polish Search page — department icons

**Files:**
- Modify: `app/search/page.tsx`

**Step 1: Add Lucide imports**

```tsx
import { Frame, Landmark, Pyramid, Sword, Flag, Columns, Crown, Paintbrush, CameraIcon, Music, Search as SearchIcon } from 'lucide-react';
```

**Step 2: Replace DEPARTMENTS emoji array with Lucide icon components**

Replace the `DEPARTMENTS` constant. Instead of `emoji: string`, use `icon: React.ReactNode`:

```tsx
const DEPARTMENTS = [
  { name: 'European Paintings', icon: <Frame className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'Asian Art', icon: <Landmark className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'Egyptian Art', icon: <Pyramid className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'Arms and Armor', icon: <Sword className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'American Wing', icon: <Flag className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'Greek and Roman Art', icon: <Columns className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'Medieval Art', icon: <Crown className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'Modern Art', icon: <Paintbrush className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'Photography', icon: <CameraIcon className="w-6 h-6" strokeWidth={1.5} /> },
  { name: 'Musical Instruments', icon: <Music className="w-6 h-6" strokeWidth={1.5} /> },
];
```

**Step 3: Update department grid rendering**

Replace `<span className="text-2xl">{dept.emoji}</span>` with:

```tsx
<span className="text-stone-600 dark:text-neutral-300">{dept.icon}</span>
```

**Step 4: Replace no-results emoji**

Replace `<div className="text-4xl mb-3">🔍</div>` with:

```tsx
<SearchIcon className="w-10 h-10 text-stone-400 dark:text-neutral-500 mb-3 mx-auto" strokeWidth={1.5} />
```

**Step 5: Apply `.museum-label` to "Browse by Department" header**

The `<h2 className="museum-label mb-3">` already uses museum-label — keep it. Also apply museum-label to the "Try searching for:" text:

Replace:
```tsx
<p className="text-sm text-stone-400 dark:text-neutral-500 mb-3">Try searching for:</p>
```

With:
```tsx
<p className="museum-label mb-3">Suggestions</p>
```

**Step 6: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 7: Commit**

```bash
cd /Users/Sina/met-guide
git add app/search/page.tsx
git commit -m "style: replace department emojis with Lucide icons on search page"
```

---

### Task 6: Polish Tours page — icons

**Files:**
- Modify: `app/tours/page.tsx`

Tour icons come from the `tours.json` data file and are emoji strings. Since tour cards render `tour.icon` dynamically, we can't replace them with Lucide components without also changing the data file. Instead, we should keep the emoji for tour-specific icons (they're data-driven) but fix the empty state.

**Step 1: Add Lucide imports**

```tsx
import { MapPin } from 'lucide-react';
```

**Step 2: Replace empty state emoji**

Replace `<div className="text-4xl mb-3">🗺️</div>` with:

```tsx
<MapPin className="w-10 h-10 text-stone-400 dark:text-neutral-500 mb-3 mx-auto" strokeWidth={1.5} />
```

**Step 3: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 4: Commit**

```bash
cd /Users/Sina/met-guide
git add app/tours/page.tsx
git commit -m "style: replace empty state emoji with Lucide icon on tours page"
```

---

### Task 7: Polish Favorites page — icons

**Files:**
- Modify: `app/favorites/page.tsx`

**Step 1: Add Lucide imports**

```tsx
import { Heart, Clock } from 'lucide-react';
```

**Step 2: Replace tab button emojis**

Replace `❤️ Favorites` and `🕐 Recent` in tab buttons with Lucide icons inline:

Favorites tab:
```tsx
<Heart className="w-4 h-4 inline mr-1" strokeWidth={1.5} /> Favorites ({favorites.length})
```

Recent tab:
```tsx
<Clock className="w-4 h-4 inline mr-1" strokeWidth={1.5} /> Recent ({recent.length})
```

**Step 3: Replace empty state emojis**

Replace the `<span className="text-4xl">{tab === 'favorites' ? '❤️' : '🕐'}</span>` with:

```tsx
{tab === 'favorites'
  ? <Heart className="w-10 h-10 text-met-red dark:text-met-gold" strokeWidth={1.5} />
  : <Clock className="w-10 h-10 text-met-gold" strokeWidth={1.5} />
}
```

**Step 4: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 5: Commit**

```bash
cd /Users/Sina/met-guide
git add app/favorites/page.tsx
git commit -m "style: replace emojis with Lucide icons on favorites page"
```

---

### Task 8: Polish Object Detail page — icons

**Files:**
- Modify: `app/objects/[id]/page.tsx`

**Step 1: Add Lucide imports**

```tsx
import { Landmark, AlertTriangle, ImageOff, Mic, Palette, Star, Lightbulb, Play, Pause } from 'lucide-react';
```

**Step 2: Replace NotFound emoji**

Replace `<div className="text-6xl mb-4">🏛️</div>` with:

```tsx
<Landmark className="w-16 h-16 text-stone-400 dark:text-neutral-500 mb-4" strokeWidth={1.5} />
```

**Step 3: Replace ErrorState emoji**

Replace `<div className="text-6xl mb-4">⚠️</div>` with:

```tsx
<AlertTriangle className="w-16 h-16 text-stone-400 dark:text-neutral-500 mb-4" strokeWidth={1.5} />
```

**Step 4: Replace no-image emoji**

Replace the `<div className="text-4xl mb-2">🖼️</div>` with:

```tsx
<ImageOff className="w-10 h-10 text-stone-400 mb-2" strokeWidth={1.5} />
```

**Step 5: Replace highlight badge emoji**

Replace `<span>⭐</span>` with:

```tsx
<Star className="w-4 h-4" strokeWidth={1.5} />
```

**Step 6: Replace GuideSection microphone emoji**

Replace `<span className="text-xl">🎙️</span>` with:

```tsx
<Mic className="w-5 h-5 text-met-red dark:text-met-gold" strokeWidth={1.5} />
```

**Step 7: Replace narration guide emoji**

Replace `<span className="text-sm">🎨</span>` in the narration header with:

```tsx
<Palette className="w-4 h-4 text-amber-600" strokeWidth={1.5} />
```

**Step 8: Replace tip emoji**

Replace `💡 Tip:` with:

```tsx
<Lightbulb className="w-3.5 h-3.5 inline mr-1 text-stone-400" strokeWidth={1.5} />Tip:
```

**Step 9: Update narration line-height**

On the narration paragraph, add the narration line-height:

```tsx
<p className="text-stone-700 leading-narration whitespace-pre-line">
```

**Step 10: Group detail rows by category**

In ObjectDetail, add visual grouping to the Details section. Add a small gap between "physical" details (medium, dimensions, classification) and "contextual" details (department, culture, period, country, credit line). Insert a divider:

After `<DetailRow label="Classification" value={object.classification} />`, add:

```tsx
{(object.department || object.culture || object.period || object.country || object.creditLine) &&
  object.classification && <div className="gallery-divider my-2" />}
```

**Step 11: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 12: Commit**

```bash
cd /Users/Sina/met-guide
git add app/objects/[id]/page.tsx
git commit -m "style: replace emojis with Lucide icons and refine details layout on object detail page"
```

---

### Task 9: Polish Bottom Nav — wider active indicator

**Files:**
- Modify: `components/BottomNav.tsx`

**Step 1: Widen the active indicator**

Replace:
```tsx
<div className="absolute top-0 left-1/2 -translate-x-1/2 w-1 h-0.5 bg-met-red dark:bg-met-gold-light rounded-full" />
```

With:
```tsx
<div className="absolute top-0 left-1/2 -translate-x-1/2 w-4 h-0.5 bg-met-red dark:bg-met-gold-light rounded-full" />
```

Only change: `w-1` → `w-4`.

**Step 2: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 3: Commit**

```bash
cd /Users/Sina/met-guide
git add components/BottomNav.tsx
git commit -m "style: widen bottom nav active indicator to pill shape"
```

---

### Task 10: Polish Audio Player — progress bar and dark mode

**Files:**
- Modify: `components/AudioPlayer.tsx`

**Step 1: Add dark mode support and move progress bar**

Restructure the player to put the progress bar as a thin line above the player body, and add dark mode classes:

Replace the outer container:
```tsx
<div className="fixed bottom-0 left-0 right-0 z-50 bg-white dark:bg-met-charcoal
                border-t border-stone-200 dark:border-neutral-800
                shadow-lg shadow-stone-200/50 dark:shadow-black/50 safe-area-bottom">
```

Move the progress bar to be a thin absolute line at the very top of the player:
```tsx
<div className="max-w-md mx-auto">
  {/* Progress bar - thin line at top */}
  <div className="h-0.5 bg-stone-200 dark:bg-neutral-800">
    <div
      className="h-full bg-met-red dark:bg-met-gold transition-all duration-200"
      style={{ width: `${progressPercent}%` }}
    />
  </div>

  <div className="px-4 py-3 flex items-center gap-3">
```

Update play button dark mode:
```tsx
className="w-12 h-12 bg-stone-900 dark:bg-neutral-100 text-white dark:text-met-charcoal rounded-full ..."
```

Update track info dark mode:
```tsx
<p className="font-medium text-stone-900 dark:text-neutral-100 truncate text-sm hover:text-stone-700 dark:hover:text-neutral-300">
```

```tsx
<p className="text-xs text-stone-500 dark:text-neutral-400">
```

Update close button dark mode:
```tsx
className="... text-stone-400 dark:text-neutral-500 hover:text-stone-600 dark:hover:text-neutral-300
           hover:bg-stone-100 dark:hover:bg-neutral-800 ..."
```

Change progress bar color from `bg-amber-500` to `bg-met-red dark:bg-met-gold` and height from `h-1` to `h-0.5` for a thinner, more refined line.

**Step 2: Verify build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds

**Step 3: Commit**

```bash
cd /Users/Sina/met-guide
git add components/AudioPlayer.tsx
git commit -m "style: refine audio player with thinner progress bar and dark mode support"
```

---

### Task 11: Run tests and final verification

**Step 1: Run the test suite**

Run: `cd /Users/Sina/met-guide && npm test`
Expected: All 9 test suites pass

**Step 2: Fix any test failures**

Tests may reference emoji text content (e.g., checking for "❤️" in rendered output). Update test expectations to match the new Lucide icon rendering (SVGs render as empty accessible elements with aria-labels, not text content).

**Step 3: Run the full build**

Run: `cd /Users/Sina/met-guide && npm run build`
Expected: Build succeeds with no errors

**Step 4: Final commit if tests needed fixing**

```bash
cd /Users/Sina/met-guide
git add __tests__/
git commit -m "test: update test expectations for Lucide icon replacements"
```

---

### Task 12: Push changes

**Step 1: Push to remote**

Run: `cd /Users/Sina/met-guide && git push origin main`

Or create a feature branch first if preferred:
```bash
cd /Users/Sina/met-guide
git checkout -b ui-polish
git push -u origin ui-polish
```
