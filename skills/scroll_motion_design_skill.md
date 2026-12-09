# Scroll Motion Design

Motion and animation patterns for OnLineEverywhere site work, taken from the wallet.google design study (Dec 7, 2026). Devon wants onlineverywhere.com to feel like wallet.google: calm, minimal, one idea per screen.

## The feel to aim for

- Motion is scroll-driven, never autoplay. The page tells its story as the visitor scrolls.
- Restraint is the mood: flat pastel colour, huge empty space, soft rounding, no decoration beyond the product itself.
- Text fades in rather than popping. Nothing jumps, nothing spins for its own sake.

## Patterns to reuse

- Pinned hero that opens on scroll: the headline scrolls away while the hero visual stays centred and its stacked layers peel apart vertically, like cards fanning out of a wallet. On OLE the typewriter hero plus the canvas motion graphic already does this job — keep them, they stay.
- Text fades from mid-grey to near-black as a section enters view. Headlines and body fade, they never pop in.
- Visuals slide up on entry. The panel arrives first as an empty pastel shape, then the phone or graphic animates in a beat later.
- One accent colour per section, echoing that section's panel. One key phrase in the headline is picked out in that accent colour.
- Smooth scrolling for anchor jumps from the nav.
- No autoplay, no parallax photography, no hover-heavy effects.

## OLE motion already directed

- The four v3 graphics are used AS motion graphics, animated in place on the page: funnel fill, plane glide, shield glow and data flow, journey path draw.
- Motion is done on the page with CSS, JS or Lottie. Never video: video generation is not available for this account in this country or region (lasting restriction, 403 — do not retry or route around it).

## Motion rules borrowed from the combined skill (ole-web-design)

Full detail lives in `ole-web-design/SKILL.md`; these are the numbers this file now uses:

- Decide first: animate only with a named function (feedback, causality, orientation, changed value, signs of life). Never animate keyboard-initiated actions, or anything seen 100+ times a day.
- Easing: entering ease-out, moving/morphing ease-in-out, hover/colour ease, constant motion linear. Never ease-in. Curves: `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`, `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`.
- Durations: press feedback 100–160 ms, tooltips 125–200 ms, dropdowns 150–250 ms, modals 200–500 ms; UI animation under 300 ms; exits faster than entrances.
- Never `transition: all` — name the exact properties. Animate only `transform` and `opacity` for repeated motion. Never start from `scale(0)` — start at `scale(0.95)` with opacity.
- Press feedback: every control answers on pointer/touch-down (button compresses to scale 0.96, never below 0.95, and springs back) before the result arrives. Popovers scale in from their trigger; modals stay centred. Stagger entrances 30–80 ms between items, capped, never blocking interaction.
- Named techniques: sticky scroll stories (pin a preview beside steps, one active step, collapse to in-flow on small screens); viewport reveals (content readable first, trigger once, skip under reduced motion); SVG path drawing (complete static stroke as default, `pathLength` normalised, explanation in HTML) — this is the journey-path draw.
- Performance: CSS animation for predetermined motion (off main thread), JS only where interaction demands it; never drive motion from scroll events — use Scroll/View Timelines or IntersectionObserver; pause when offscreen or the document is hidden; measure once, then animate via transform/opacity.
- Reduced motion: keep opacity/colour transitions that aid comprehension, remove movement/position animation; feedback and state never disappear. Gate hover behind `@media (hover: hover) and (pointer: fine)`.
- Dec 8 additions (make-interfaces-feel-better / taste-skill / impeccable): icon state changes cross-fade (opacity 0→1, scale 0.25→1, blur 4px→0), exits softer than entrances, no enter animation on page load (hero untouched; sections reveal on scroll), motion never the only feedback channel, one authored moment per page rather than identical entrances on every section. Review motion slowed to 10% walking hover/focus/active/loading/empty.
- Featured Insights thumbnails: animation lives INSIDE the graphic (slow zoom/drift), never an overlay on top.

## Layout that carries the motion

- One idea per screen. Sections alternate text and visual, sides swapping each time.
- Whitespace is the pacing: roughly a full screen of air between sections, about 200 px of empty space above and below the hero headline.
- Pill-shaped everything: buttons, nav, links, panels. Large soft radius on panels (about 32 px), smaller on cards (about 16 px).
- Flat pastel panels behind realistic mockups do the visual work. No stock photography, no dark sections, no gradients on the page background.
- Small-caps bold letter-spaced eyebrows above each section headline.
- Hero and closing call-to-action bookend the page with the same headline and buttons.

## Brand constraints that still apply

- Google palette (blue #4285F4, red #EA4335, yellow #FBBC05, green #34A853, navy #202124 for text only) on light surfaces, max 3 brand colours per asset.
- Plus Jakarta Sans headlines (800) + Inter body. Generous whitespace. One concept per asset.
- Never dark backgrounds for text-heavy assets.

## When to use this

- Homepage sections, service sections, Insights cards, and any new OLE page or graphic that needs motion.
- When Devon shares another site as inspiration, pull its motion patterns into this skill the same way: what moves, what triggers it, and what to leave out.
