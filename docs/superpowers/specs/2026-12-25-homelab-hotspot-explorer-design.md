# Homelab Hotspot Explorer — Design (2026-12-25)

## Intent
Showcase the homelab as the owner's proudest project. Make the photo the
hero of the section (large, readable) with interactive hotspots; move the
explanation cards below the photo so nothing is squeezed/overflowing.

## Why
Current two-column layout (photo left + 5 stacked cards right) overflows:
the right column grows taller than the square photo and cards 4–5 get cut
off. Two Tailwind utilities used there (`grid-cols-3`, `sm:grid-cols-2`)
are missing from the pre-generated CSS, stacking cards/specs vertically
and making the overflow worse.

## Goals
- Large 1:1 photo (max-width ~760px, centered) as the main visual.
- Hotspots appear on photo hover: all of them in a grey/disabled state.
- Hovering one hotspot: photo turns grayscale, other hotspots fade out,
  the active hotspot lights up in accent color with its label.
- Idle state: photo full color, no hotspot overlays.
- Hovering a card below also activates its hotspot (two-way link).
- Cards (01–05) remain, laid out below the photo in a 3-column grid
  (5 items → 3 + 2 rows), full width up to max-w-6xl.
- Mobile/touch: tap a hotspot or card to toggle focus.

## Non-goals
- No shared-element / FLIP / View Transitions animation library.
- No changes to other sections, hotspots' coordinates, or card content.

## Constraints
- Single static `index.html`, no build step (pre-generated Tailwind CSS
  lacks some utility classes → add small custom CSS fallbacks where needed).
- Hotspot coordinates are percentages over a 1:1 photo; photo must stay
  square to keep them accurate.
- Hotspot groups: `data-hot` keys `server` (1 point), `edge` (4 points),
  `switch`, `ups`, `router` (1 point each). Cards use the same keys.

## Approaches considered
1. **Fix missing CSS utilities only** (keep two-column layout) — quick, but
   photo stays small and the section still feels tight. Not chosen.
2. **Two-column but rebalanced ratios** — modest improvement, still
   constrained by square photo height. Not chosen.
3. **Hotspot explorer: large photo + hotspots + cards below** — chosen.
   Photo becomes large and readable; cards get room; state machine via
   pure CSS transitions + existing `data-hot` JS toggle (no shared-element
   machinery needed because photo, hotspots and cards all live in the DOM).

## Design (state machine)
- `idle`: photo color, hotspots hidden.
- `explore` (pointer inside photo/figure): photo stays color; all hotspots
  visible in grey/disabled style.
- `focus[key]` (hover a hotspot, or hover/focus a card): photo grayscale;
  hotspots not matching `key` fade to transparent; matching hotspot(s) show
  colored box + label. Leaving resets to `explore` / `idle`.
- Mobile: tap toggles `focus[key]`; tapping elsewhere resets.

## Implementation notes (builder's call)
- Restructure homelab markup: figure becomes a centered block
  (`max-w-[760px] mx-auto`, square via `.hl-photo-fig{aspect-ratio:1/1}`),
  cards container moves below into `grid sm:grid-cols-2 lg:grid-cols-3`.
- CSS: add `.hl-explore` / `.hl-focus` state classes on the section/figure
  driving opacity/filter transitions; add missing utility fallbacks needed
  by the cards (`grid-cols-3`, `sm:grid-cols-2`) via small custom rules.
- JS: replace existing card-hover toggle with a small state helper that
  sets active key from hotspot hover, card hover, and touch taps; preserve
  `mousemove` independent behavior and reset on leave.
- Keep `data-reveal`, `data-i18n` attributes and all existing content.
