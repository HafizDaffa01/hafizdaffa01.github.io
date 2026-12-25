# Homelab Hotspot Explorer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the homelab section into a hotspot explorer: large square photo with hoverable hotspots, cards below, with explore/focus state machine.

**Architecture:** Single static `index.html` (no build). Restructure the homelab section markup to a centered 1:1 photo on top + 3-column card grid below; use custom `hl-*` CSS classes (prebuilt Tailwind CSS lacks several utilities); drive hotspot states (`explore` / `focus`) with CSS classes toggled by a small JS helper using the existing `data-hot` keys.

**Tech Stack:** Plain HTML/CSS/JS in one file; existing `data-hot` convention; no libraries.

**Spec:** `docs/superpowers/specs/2026-12-25-homelab-hotspot-explorer-design.md`

## Global Constraints

- Single static `index.html`, no build step, no new dependencies.
- Keep all existing content, `data-reveal`, `data-i18n` attributes, and hotspot coordinates (`--x/--y/--w/--h` percentages) unchanged.
- Photo stays square 1:1 so hotspot coordinates remain accurate; do not apply scale transforms to the photo img.
- Prebuilt CSS lacks utilities `lg:grid-cols-3`, `sm:grid-cols-2`, `grid-cols-3`, `group-hover:scale-[1.02]`, `group-hover:grayscale-0` — use custom `hl-*` classes instead.
- Existing hotspot keys: `server`, `edge` (4 points), `switch`, `ups`, `router`; cards share the same keys via `data-hot`.

## Review Focus

- Moving pointer between hotspots should transition focus cleanly (no flash of all-grey state mid-move).
- Touch devices: tapping a hotspot/card toggles focus; tapping the photo shows all hotspots (grey); tapping again resets.
- Photo must not shift/scale on hover (would misalign hotspot overlay).
- Pointer leaving the whole homelab area must clear focus (no stuck highlight).
- `prefers-reduced-motion` users still get state changes without animation.

---

### Task 1: Layout — large centered photo + cards grid below

**Files:**
- Modify: `index.html` (homelab section markup lines ~538-669; custom CSS block near `/* ---------- homelab cards ---------- */`)

**Interfaces:**
- Consumes: existing `.hl-photo-fig`, `.hl-hot`, `.hl-card`, `.hl-spec`, `.hl-num`, `.hl-tag`, `.hl-five` classes.
- Produces: `.hl-cards` (card grid: 1 col → 2 cols at `min-width:40rem` → 3 cols at `min-width:64rem`), `.hl-three` (3 equal columns), centered `.hl-photo-fig` (width 100%, max-width 760px, margin-inline auto, aspect-ratio 1/1).

- [ ] **Step 1: Add layout CSS**

In the custom CSS block, add:

```css
.hl-photo-fig{ width:100%; max-width:760px; margin-inline:auto; }
.hl-cards{ display:grid; gap:.75rem; }
@media (min-width:40rem){ .hl-cards{ grid-template-columns:repeat(2,minmax(0,1fr)); } }
@media (min-width:64rem){ .hl-cards{ grid-template-columns:repeat(3,minmax(0,1fr)); } }
.hl-three{ grid-template-columns:repeat(3,minmax(0,1fr)); }
```

- [ ] **Step 2: Replace homelab two-column wrapper with photo-then-cards**

Replace `<div class="grid gap-4 lg:grid-cols-[1.05fr_0.95fr] lg:items-stretch lg:gap-6">` and its two child wrappers (`<div class="flex flex-col gap-4" data-reveal>` and `<div class="flex flex-col justify-between gap-3" data-reveal>`) with:

- One `<div class="flex flex-col" data-reveal>` containing the `<figure class="hl-photo-fig group relative overflow-hidden border border-white/[0.10]">` (drop `mt-auto`).
- Immediately after: `<div class="hl-cards mt-6" data-reveal>` containing the five `.hl-card` blocks directly (remove the nested `<div class="grid gap-3 sm:grid-cols-2">` wrapper around cards 03/04 so all 5 cards are siblings).
- In card 03 (switch), change `<div class="grid grid-cols-3 gap-px bg-white/[0.10]">` to `<div class="grid hl-three gap-px bg-white/[0.10]">`.

- [ ] **Step 3: Simplify img classes**

Change the homelab `<img>` class to remove `grayscale`, `group-hover:scale-[1.02]`, `group-hover:grayscale-0` (keep `h-full w-full object-cover`); keep `transition-[filter,transform] duration-700`. Photo now defaults to full color.

- [ ] **Step 4: Verify structure**

Run:
```bash
python3 - <<'EOF'
html=open('index.html').read()
s=html.find('section id="homelab"'); e=html.find('section id="projects"')
hl=html[s:e]
assert hl.count('<div')==hl.count('</div>'), 'div imbalance'
assert 'hl-cards' in hl and 'hl-three' in hl
assert 'lg:grid-cols-[1.05fr_0.95fr]' not in hl
print('balanced:', hl.count('<div'), 'cards:', hl.count('hl-card"'), 'ok')
EOF
```
Expected: `balanced: <n> <n> cards: 5 ok`

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Homelab: large centered photo with cards grid below"
```

---

### Task 2: Hotspot explore/focus state machine (CSS + JS)

**Files:**
- Modify: `index.html` (custom CSS hotspot rules; JS block `/* ---------- homelab hotspots ---------- */` lines ~1300)

**Interfaces:**
- Consumes: `.hl-photo-fig`, `.hl-hot[data-hot]`, `.hl-card[data-hot]`, `.hl-hot-box`, `.hl-hot-label`, existing `data-pos="bottom|right"` label variants.
- Produces: CSS classes `.hl-explore` (all hotspots visible grey), `.hl-focus` (photo grayscale, non-active hotspots hidden), `.is-on` (active hotspot orange + active card highlight). JS helper toggles those classes on the figure/cards/spots.

- [ ] **Step 1: Rewrite hotspot CSS for state machine**

Rules:
- `.hl-photo-fig img{ transition:filter .5s ease; }`
- `.hl-photo-fig.hl-focus img{ filter:grayscale(1); }`
- Base `.hl-hot`: `opacity:0; pointer-events:none;` (transition opacity .25s).
- `.hl-photo-fig.hl-explore .hl-hot{ opacity:1; pointer-events:auto; }`
- Grey default box: `.hl-hot-box{ border:1.5px solid rgba(233,228,218,.35); background:rgba(233,228,218,.04); box-shadow:none; animation:none; }` (keep positioning rules).
- Grey default label: background `rgba(20,20,22,.9)`, color `rgba(233,228,218,.65)`, border `1px solid rgba(233,228,218,.22)`; arrow colors via CSS var `--arrow` set on `.hl-hot` (default `rgba(20,20,22,.9)`); apply `var(--arrow)` in base `::after` and both `data-pos` variants.
- Active: `.hl-hot.is-on .hl-hot-box{ border-color:var(--tui-orange); background:rgba(255,106,43,.08); box-shadow:0 0 0 1px rgba(0,0,0,.45), 0 0 26px -4px rgba(255,106,43,.55); animation:hl-hot-pulse 2s ease-in-out infinite; }`
- `.hl-hot.is-on .hl-hot-label{ background:var(--tui-orange); color:#0a0a0b; border-color:transparent; }` and `.hl-hot.is-on{ --arrow:var(--tui-orange); }`
- `.hl-photo-fig.hl-focus .hl-hot:not(.is-on){ opacity:0; pointer-events:none; }`
- `.hl-card.is-on{ border-color:rgba(255,106,43,.55); box-shadow:0 0 0 1px rgba(255,106,43,.25) inset; }`

- [ ] **Step 2: Replace JS block**

```js
/* ---------- homelab hotspots ---------- */
var hlFig = document.querySelector('.hl-photo-fig');
var hotCards = document.querySelectorAll('.hl-card[data-hot]');
var hotSpots = document.querySelectorAll('.hl-hot[data-hot]');
if (hlFig && hotCards.length && hotSpots.length) {
  var hlKey = null, hlHoverFig = false, hlPinned = false;
  function hlApply() {
    var focusing = hlKey !== null;
    hlFig.classList.toggle('hl-focus', focusing);
    hlFig.classList.toggle('hl-explore', focusing || hlHoverFig || hlPinned);
    hotSpots.forEach(function (s) {
      s.classList.toggle('is-on', focusing && s.getAttribute('data-hot') === hlKey);
    });
    hotCards.forEach(function (c) {
      c.classList.toggle('is-on', focusing && c.getAttribute('data-hot') === hlKey);
    });
  }
  function hlSet(key) { hlKey = key; hlApply(); }
  hlFig.addEventListener('mouseenter', function () { hlHoverFig = true; hlApply(); });
  hlFig.addEventListener('mouseleave', function () { hlHoverFig = false; hlKey = null; hlApply(); });
  hotSpots.forEach(function (spot) {
    var key = spot.getAttribute('data-hot');
    spot.addEventListener('mouseenter', function () { hlSet(key); });
    spot.addEventListener('mouseleave', function () { hlSet(null); });
    spot.addEventListener('touchstart', function () { hlSet(hlKey === key ? null : key); }, { passive: true });
  });
  hotCards.forEach(function (card) {
    var key = card.getAttribute('data-hot');
    card.addEventListener('mouseenter', function () { hlSet(key); });
    card.addEventListener('mouseleave', function () { hlSet(null); });
    card.addEventListener('touchstart', function () { hlSet(hlKey === key ? null : key); }, { passive: true });
  });
  // touch: tap the photo (not a hotspot) toggles showing all hotspots
  hlFig.addEventListener('click', function (e) {
    if (e.target && e.target.closest && e.target.closest('.hl-hot')) return;
    if (hlKey === null) { hlPinned = !hlPinned; hlApply(); }
  });
}
```
Note: keep the safety net at the end of the IIFE unchanged.

- [ ] **Step 3: Verify JS syntax and structure**

Run:
```bash
python3 -c "
import re
h=open('index.html').read()
s=re.findall(r'<script>(.*?)</script>', h, re.S)
open('/tmp/opencode/hl_check.js','w').write(s[-1])
print('hlApply:', h.count('function hlApply'))
"
node --check /tmp/opencode/hl_check.js && echo JS_OK
```
Expected: `hlApply: 1` and `JS_OK`

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Homelab: hotspot explore/focus states with card two-way hover"
```

---

### Task 3: Push and sanity check

- [ ] **Step 1: Confirm clean state and push**

```bash
git status --short
git push origin main
```
Expected: clean working tree, push success.
