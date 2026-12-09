# OLE Web Design

Combined web-design skill for OnLineEverywhere site work, built Dec 7, 2026 from the best of three GitHub repos and updated Dec 8, 2026 with the best of seven anti-AI-slop skills Devon shared, filtered through OLE's brand and the wallet.google direction (calm, minimal, one idea per screen). It sits alongside `scroll-motion-design` — that file owns the wallet.google motion patterns; this file owns art direction, page anatomy, tokens, layout, motion rules, accessibility, performance and validation for any OLE page.

Sources (read-only, no code installed or run):
- Dec 7: Moddingflow/better-design, AbdullahNaveed/frontend-ux-motion-skills, master5d/claude-design-skills (incl. Emil Kowalski)
- Dec 8: ThinkUI (thinkui.xyz), Uizze (uizze.com), Leonxlnx/taste-skill, Emil Design Engineering, vercel-labs/agent-skills web-design-guidelines, pbakaus/impeccable (impeccable.style), jakubkrehel/make-interfaces-feel-better

## One reference source, one review skill (Dec 8 rule)

Do not install all seven — their rules fight. For OLE there is exactly one of each:

- **Reference source: Uizze, public/free first.** When a design question needs evidence ("how do real products show pricing / proof / onboarding?"), look at real shipped screens, flows, fonts and icons before inventing, and note what was taken and why it fits OLE. The free skill/public catalogue needs no account; the full MCP catalogue is paid (about $9/mo, $85/yr or $199 once at Dec 8 check) and needs a bearer token — do not sign up or connect it without Devon's explicit go-ahead, and any token goes through secure setup, never chat or a repo. ThinkUI is the same job (hosted MCP, account key, 3-day trial / 12 free calls, paid after) — do not connect both; Uizze was chosen for its larger real-screen catalogue and free entry. Reference screenshots are for study: never ship another product's screen, and check licence before using any component, font or icon a reference service returns.
- **Review skill: Impeccable.** Use its vocabulary as the one review voice: name the surface mode first (OLE marketing/proof pages are Persuade; portfolio showcase sections are Experience — the work leads, interface recedes; Insights articles are Read), then critique (heuristic score, ranked fixes) and audit (accessibility, performance, responsive; P0 blocking to P3 polish), then polish / quieter / distill / clarify / harden as the named move. Keep product context and design system as the durable record (Impeccable's PRODUCT.md / DESIGN.md idea — for OLE that record is this skill + the direction brief + brand tokens; do not create competing context files). Its slop detector concept (62 deterministic checks, no API key) is folded into the validation checklist below; the Impeccable binary/hooks are not installed — do not curl-install or enable hooks without Devon asking.
- Everything else is ingredients, not authorities: Taste Skill supplies planning and the browser finish gate, Vercel guidelines supply technical audit items inside the Impeccable audit, Make Interfaces Feel Better supplies polish details, Emil supplies motion decisions. Where they disagree, OLE brand > this skill > the ingredient.

## When to use this

- Any new OLE page or redesign: homepage sections, service pages, the /portfolio proof page (six case studies), Featured Insights cards/thumbnails, and any graphic that animates in place.
- Use it before styling anything. Read the project's brand/design tokens first (see below), state the intent, then build.
- Do not use it to redesign the hero. The hero (typewriter + canvas motion graphic) stays exactly as it is.

## Intent first (interface-design)

Before touching code, answer in plain words — not in your head, stated:

- **Who is this human?** The actual person, not "users": a Barbados business owner deciding whether to hire OLE, a returning Bajan, a visitor. Where are they, what did they do 5 minutes ago, what will they do next?
- **What must they accomplish?** The verb: understand the offer, compare case studies, book a call, read an insight. That verb decides what leads, what follows, what hides.
- **What should it feel like?** Specific, never "clean and modern": calm like wallet.google, friendly, trustworthy, product-led, no hard selling.

Every choice must have a WHY you can say out loud. If the answer is "it's common" or "it works", you have defaulted, not chosen. Run the swap test: swap the typeface or layout for the standard template — if nothing feels different, you defaulted.

## Art direction (better-design, interface-design)

- Derive a one-sentence concept from the product's domain, audience and content — an object, place or craft from that world — not from adjectives like "modern, clean, minimal". Add three target qualities and three concrete anti-qualities.
- Collect 3–5 real references (user-provided first; never AI-generated images) and note for each exactly what is taken: rhythm, density, number presentation, material, light.
- Sketch 2–3 directions that differ by their leading device (typographic, image-led, structural), then choose one with a reason tied to the task and audience. Palette, type and motion must read as one voice.
- Domain exploration (interface-design): name 5+ concepts/metaphors from the product's world, 5+ colours that exist naturally in that world, ONE signature element that could only exist for this product, and the 3 obvious defaults you are rejecting — and what replaces each.
- OLE already has a direction: wallet.google calm minimal. Do not deal a random direction and do not restyle the product unless asked. The concept work above is for new pages/sections inside that direction, e.g. the portfolio page: the signature is the proof itself — real results, real clients, shown as working previews, not claims.

## Page anatomy (better-design, design-product-websites)

- Build from the visitor's job, not from hero / three cards / CTA band. Smallest sequence that answers the visitor's questions; each section one job.
- Headline, one sentence, and the primary action visible at 1280×800. About 80 words per screen. Six to nine sections, each with mass. The page ends on the job's action, not a reflex email band.
- Pair each major claim with a real screenshot, working preview, workflow, or substantiated result. A claim without proof does not ship on the portfolio page.
- Showcase choice: sibling products/services get a consistent card each (title, use case, preview, proof points, named destination); one platform's capabilities get a feature grid; a workflow gets a scroll-linked or manually stepped story, one step per heading, with explicit progress and a stable preview slot.
- Plan screen by screen before markup (taste-skill, adapted): classify the page (OLE is a service that also sells software — service rules lead, software proof supports), write one line per section (its one idea, its visual, its proof), one section per screen at desktop with no next heading peeking in, equal left/right content edges throughout. Write the copy first: plain words, a noun in every heading, buttons as verb + object, one hard fact on the first screen, nothing invented — no placeholder names, prices, addresses or results. Real product UI and real photographs lead; licensed stand-ins only when OLE has none, never passed off as OLE's own work, credited in one footer line, no caption under images. No fact twice on a page.
- Content in semantic source order. Verify the narrow layout and the keyboard path before adding motion. Links are for navigation, buttons for local actions. The primary CTA must arrive at its stated destination.

## Design tokens & layout (better-design, interface-design, build-theme-systems)

- Read the project's design/brand tokens first and take every value from them by role or token name — never eyeball, round, or introduce a near-duplicate. If a value is missing, that is a system decision: add the role to the brand file and the code tokens in the same change, and keep them in sync.
- OLE tokens: Google palette blue #4285F4, red #EA4335, yellow #FBBC05, green #34A853, navy #202124 for text only, on light surfaces, max 3 brand colours per asset. Plus Jakarta Sans headlines (800) + Inter body. Page background very light grey (#F8F9FA), white cards, charcoal text. One accent colour per section/view, echoing that section's panel. The four-colour Google bar is arranged by the service promoted; Data Sovereignty gets the dark bar.
- Token roles: canvas, surface, elevated surface, text, muted text, border, accent, on-accent, focus. Text hierarchy in four levels (primary, secondary, tertiary, muted). Border progression matched to importance — low-opacity rgba borders that disappear until needed, never harsh solid lines. Control tokens separate from surface tokens (inputs slightly darker/inset, with their own focus state).
- Spacing: one base unit, multiples only. Fixed spacing scale, a few radii (panels ~32 px, cards ~16 px, pills everywhere), fixed component sizes (button sm/md/lg). Same role, same value on every screen.
- Depth: pick ONE approach and commit. OLE's is flat pastel panels + surface colour shifts, almost no shadow (only the sticky pill nav and floating cards). Do not mix in layered shadows, glows or glass.
- Layout geometry (better-design): construct, never place by eye. Equal gaps — siblings of one kind in one flex/grid container with one spacing token; a different gap means a new group and a clear step up the scale. Shared keylines — items in a row share top/centre/bottom, labels in a column start on one vertical keyline. Content in small controls centred by its visible ink, not the font line box. Breathing room — nothing overflows or sits on its container's edge; padding at least the gaps it contains, with reserve for the longest text, hover scale and focus rings. Fix a misalignment at its cause, never by nudging one element.
- Typography: hierarchy through dominance and contrast, one leading element per screen/section. H1 ~64–72 px, H2 ~36–44 px, body 16–18 px, short paragraphs. Small bold letter-spaced all-caps eyebrows above each H2. `text-balance` on headings, `text-pretty` on body, `tabular-nums` for data. One key phrase per H2 picked out in that section's accent colour — this is a recorded OLE brand choice, not slop.
- Icons: one set, icons clarify not decorate — if removing an icon loses no meaning, remove it. Icon-only buttons get an accessible name. No emoji as icons.
- Polish details (make-interfaces-feel-better): concentric radii — outer radius = inner radius + padding, nested corners never share one radius; optical over geometric alignment (icon buttons, play triangles, asymmetric icons adjusted by eye); shadows only for elevation, borders for structure/state — OLE depth stays flat pastel, so this mostly means do not fake depth with a border or a halo; images get a subtle 1px pure-black 10% outline on light surfaces, never a tinted neutral; hit areas at least 44×44px on touch (40×40 dense desktop), extended with a pseudo-element if the visible control is smaller, never overlapping a neighbour; icon stroke matches text weight (1.5px beside regular, 2px beside semibold), one icon set, outline default and fill only for active, one `currentColor` SVG recoloured per state; `-webkit-font-smoothing: antialiased` at root.
- Browser surfaces carry the design too (impeccable craft floor): text selection, caret, focus rings, underline offset and tabular numerals themed from the palette, not browser defaults. Body measure 65–75ch, more space above a heading than below it, secondary text on a coloured panel tinted from that hue/foreground, never plain gray on colour.
- Colour carries meaning: grey builds structure, colour communicates status, action, emphasis, identity. Unmotivated colour is noise. Never convey state by colour alone — pair it with text, icon, shape or pattern.

## Motion & interactivity

Motion rules live in detail in `scroll-motion-design` (scroll-driven, never autoplay; text fades grey-to-black; panels slide up, visual animates a beat later; v3 graphics animate in place: funnel fill, plane glide, shield glow/data flow, journey path draw). The rules below are the additions from the three repos — apply them on top.

### Decide first (emil-design-eng)

- Should it animate at all? Frequency decides: 100+ times/day — never; tens of times/day — remove or drastically reduce; occasional (modals, drawers, toasts) — standard; rare/first-time — delight allowed. Never animate keyboard-initiated actions.
- Every animation must answer "why does this animate?" — feedback, causality, orientation, a changed value, or signs of life. No function, no movement. One dominant movement per event, others subordinate.
- Featured Insights thumbnails: animation lives INSIDE the graphic (slow zoom/drift of the image itself), never an overlay on top of it.

### Easing & timing (emil-design-eng, baseline-ui)

- Entering: ease-out. Moving/morphing on screen: ease-in-out. Hover/colour: ease. Constant motion (marquee, progress): linear. Never ease-in for UI — it feels sluggish.
- Custom curves, not built-ins: `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`, `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`.
- Durations: press feedback 100–160 ms, tooltips/small popovers 125–200 ms, dropdowns 150–250 ms, modals/drawers 200–500 ms. UI animation stays under 300 ms (200 ms max for interaction feedback). Exits faster than entrances.
- Never `transition: all` — name the exact properties. Never animate from `scale(0)` — start at `scale(0.95)` with opacity. Animate only `transform` and `opacity` on anything that moves repeatedly; never layout properties (width, height, top, left, margin, padding).

### Press & state feedback (better-design, emil-design-eng)

- Every interactive element answers on pointer/touch-down, before the result arrives: button compresses (scale ~0.97) and springs back, toggle travels, tab indicator slides. A lone 1–2 px nudge or 0.97 scale with an instant return is not press feedback. Feedback never delays the action.
- Every state gets its transition, not a hard cut: overlays grow from their trigger, inserted/removed rows push neighbours, sections expand in height, skeletons crossfade into content, changed numbers roll to the new value. Popovers scale in from their trigger (origin-aware); modals stay centred.
- Every interactive element needs default, hover, active, focus and disabled states; data needs loading, empty and error states. Missing states feel broken. Errors appear next to where the action happens. Never block paste in inputs.
- Use CSS transitions, not keyframes, for anything triggered rapidly — transitions retarget mid-flight, keyframes restart from zero. Springs only for drag/gesture/interruptible motion, bounce kept subtle (0.1–0.3).
- Press scale is 0.96, never below 0.95 (make-interfaces-feel-better; supersedes the earlier ~0.97). Icon state changes cross-fade (opacity 0→1, scale 0.25→1, blur 4px→0) instead of toggling visibility. Exits are softer than entrances: small fixed translate, ease-out both ways. No enter animation on first page load except a deliberate hero entrance — and OLE's hero is untouched, so sections reveal on scroll, not on load. Motion is never the only feedback channel; pair it with colour, icon or label.
- Stagger entrances 30–80 ms between items (~100 ms between semantic chunks for a rare staged entrance) between items, capped to a handful of items, and never block interaction while staggering. Tooltips: delay the first, then instant on adjacent hovers. A 2 px blur during a crossfade can mask an imperfect transition; keep blur ≤ 8 px, short and one-time only.

### Named techniques to borrow (frontend-ux-motion-skills)

- **Sticky scroll stories** (`animate-scroll-stories`): pin a preview in a neighbouring column while steps scroll; steps stay in document order, one active step at a time, preview updates only when the active step changes; collapse to in-flow content at small widths, with stable anchor links. Fits a portfolio case-study walkthrough.
- **Viewport reveals** (`animate-viewport-reveals`): content starts readable; animate only a supporting visual or a subtle offset; cap stagger, trigger once, keep entrances short; skip entirely when reduced motion is on or the observer is unavailable.
- **SVG path drawing** (`animate-svg-path-drawing`): normalise path length (`pathLength` or measured geometry); keep a complete static stroke as the default; title and explanation live in HTML; reduced-motion fallback shows the finished drawing. This is the technique for the journey-path draw.
- **Card tilt** (`animate-card-tilt`): measure a stationary wrapper, tilt only the visual child, clamp rotation to ~5°, keep hit targets stable, reset on leave. Fine hover pointer only — never on touch, never on a control.
- **Pointer spotlight** (`animate-pointer-spotlights`): isolated gradient on local coordinates, text on a stable surface, glow out of hit testing, distinct focus outline. Subtle and optional only — never a primary affordance, never the thing that makes a card readable.
- **Seamless marquees** (`animate-seamless-marquees`): two equal-width groups, move the track by exactly one group, duplicate hidden from assistive tech and free of focus targets, persistent pause control, one wrapping group under reduced motion. Only if a client/logo belt is ever briefed.
- **Pointer loop** (`animate-frontend-interfaces`, motion recipes): read the stationary wrapper bounds, normalise and clamp pointer coordinates, smooth with a single animation frame, apply small transforms to an inner visual layer only, reset on exit/cancellation, stop frames when settled, offscreen, hidden, or reduced motion. Keep headlines, key values and actions present before hydration; reserve media dimensions; cap canvas device-pixel ratio.

### Performance (fixing-motion-performance, emil-design-eng)

- CSS animations run off the main thread and stay smooth under load; JS/`requestAnimationFrame` animation drops frames when the browser is busy. Use CSS for predetermined animation, JS only where interaction demands it; WAAPI gives JS control with CSS performance.
- Never drive animation from scroll events or `scrollTop`/`scrollY` polling. Use Scroll/View Timelines or IntersectionObserver for scroll-linked motion; pause or stop animations when offscreen or the document is hidden.
- Never interleave layout reads and writes in the same frame; measure once, then animate via transform/opacity; batch reads before writes (FLIP for layout-like effects). Do not animate CSS variables for transform/opacity/position, and do not animate inherited variables.
- `will-change` only temporarily and surgically, never on many or large layers. Never animate large blur/`backdrop-filter` surfaces. Do not migrate animation libraries — apply the rules inside the existing stack (OLE: CSS/JS/Lottie on-page, never video).

## Accessibility (fixing-accessibility, baseline-ui, interface-design)

- Every interactive control has an accessible name; icon-only buttons get `aria-label`; every input/select/textarea is labelled; links have meaningful text (no "click here"); decorative icons are `aria-hidden`.
- Native elements first (`button`, `a`, `input`) — never a `div` as a button without full keyboard support. All interactive elements reachable by Tab, focus always visible, never `tabindex` above 0. Escape closes dialogs/overlays; modals trap focus and restore it to the trigger on close.
- Do not skip heading levels. Lists use `ul`/`ol` with `li`. Errors link to fields with `aria-describedby` and set `aria-invalid`; required fields are announced; critical errors use `aria-live`; expandable controls use `aria-expanded`/`aria-controls`.
- Contrast on the actual adjacent foreground/background pair, after opacity, overlays and imagery: at least 4.5:1 for normal text, 3:1 for large text and for the visual information that identifies an active control, its focus or state. Aim higher for thin or small type. Never remove a focus outline without a visible replacement.
- Reduced motion: keep opacity/colour transitions that aid comprehension; remove movement and position animation. Reduced motion never removes feedback or state — it replaces spatial movement with crossfades or instant changes. Gate hover animation behind `@media (hover: hover) and (pointer: fine)` so touch devices do not get false hover states. Marquees and any looping motion get a persistent pause control.
- Forms and focus (Vercel guidelines, inside the audit): visible `:focus-visible` ring, never `outline: none` without replacement, sticky header/nav must not cover the focused element, `scroll-margin-top` on anchored headings, skip link to main content. Inputs get `autocomplete`, meaningful `name`, correct `type`/`inputmode`, clickable labels, spellcheck off on email/code fields, submit stays enabled until the request starts then shows progress, first error receives focus. `touch-action: manipulation`, `overscroll-behavior: contain` in overlays, safe-area insets on full-bleed layouts, never disable zoom. Dates/numbers via `Intl.*`, brand names `translate="no"`. Copy typography: curly quotes, `…` not `...`, non-breaking spaces in units/brand names, loading labels end with `…`.
- Images get correct alt text (meaningful or empty), explicit width/height to prevent layout shift, lazy below the fold, priority/fetchpriority only for the critical above-fold image. Never autoplay media with sound; any autoplay motion over 5 seconds beside other content needs pause/stop/hide. Content must be readable and usable with scripts disabled or delayed, and key content must be in the static HTML.

## Validation checklist

Check the real rendered surface, never infer from JSX. Record what was actually checked; mark untested work unverified, not PASS.

- [ ] Viewport matrix: mobile, tablet, desktop, ultrawide — plus browser zoom 75/100/150%. No clipping, overlap, accidental horizontal scroll, or lost primary action at any size. Touch targets reachable without hover.
- [ ] Tokens: every style literal in changed code is a brand token or a legitimate layout value; same role renders the same value across screens.
- [ ] Layout geometry measured, not eyeballed: equal gaps, shared keylines, centred ink, breathing room. Check 1:1 or zoomed crops of every button row, list start edge and small control — a full-screen thumbnail cannot show a 2 px error.
- [ ] Motion: press feedback on every control (hover, press, release outside, keyboard focus); no dead moment (input without visible response within ~100 ms); no idle movement without a named function; spam-click and cancel mid-transition to catch queues and stuck states; check motion in motion, slowed down, not in stills.
- [ ] Reduced motion on: movement replaced by crossfade/instant, feedback and state still present, marquees paused/wrapped, no flashing or looping without a pause path.
- [ ] Keyboard: full Tab path, visible focus, Escape behaviour, focus restoration, no traps. Long real data, 200% text, safe areas.
- [ ] Copy: the information test on every heading, label, hint and tooltip — what specific fact would the user lose if it disappeared? If it only restates the heading, label or visible state, remove it. Never invent facts to replace filler.
- [ ] Critique pass on current screenshots after it works: the swap test (would it fit a competitor unchanged?), the squint test (does a blurred grayscale capture still show hierarchy and one dominant element?), the signature test (can you point to five specific elements where the signature appears?), the token test (read the CSS variables out loud — do they sound like OLE?).
- [ ] Slop scan: run the better-design slop list (section "What to leave out") against the screenshots; fix or record why each flagged pattern is an intentional brand choice.
- [ ] Browser finish gate (taste-skill, adapted): render the real page over HTTP at 1440, 1024, 768 and 390 before handover; every visual actually renders at every width (no empty ground), no placeholder text, invented facts, contrast drops, misaligned edges or section-height drift. Fix and re-check, three rounds at most, then report what remains. Slow motion to 10% and walk hover/focus/active/loading/empty states (make-interfaces-feel-better).
- [ ] Impeccable pass: mode named (Persuade / Experience / Read), critique findings ranked, audit findings P0–P3, detector-style slop scan done, brief requirements all present and findable within seconds. Vercel technical items checked inside this audit, reported terse as `file:line` where code is reviewed.
- [ ] Review in the Before/After/Why table format (emil-design-eng) when reviewing UI code: one row per issue, with the reason.

## What to leave out

Deliberately excluded, with reasons:

- **Dark sections, dark card grids, dark backgrounds for text-heavy assets.** OLE is light-only by brand. The dark product-card grid in `design-product-websites` and the dark-mode system in `interface-design` / `build-theme-systems` do not apply.
- **Gradients as decoration, purple-to-blue gradients, gradient text, glass/neon, glows, radial halos, spotlights and orbs.** All three repos flag these as AI slop or lazy cool. Colour lives in flat pastel panels and one accent per section.
- **AI-slop patterns (better-design catalog):** identical icon-heading-text card grids, icon tiles stacked above headings, oversized icons, nested card layers, coloured side stripes/thick accent borders on rounded cards, hero-metric layouts, display-size hero headlines, everything centred, decorative grid backgrounds, the template page (hero, three features, CTA band, footer), the reflex split hero, numbered section labels, thin sections, walls of words, fake browser chrome, eyebrow labels and pill badges above headings used by habit, tracked-capital labels, one accented word used by habit, mono as costume, middle-dot meta strings, arrows glued to links, pulsing status dots, scroll reveals on every section, rough hand-drawn SVG scenes and mascots, stock imagery and mixed icon sets, sparkles, page narration, toggle descriptions that paraphrase their labels, helper text on every row, repeated meaning in one task region, generic marketing claims, forced "Not X. Y." contrasts, a dash in every sentence, fake content, placeholder names, aphoristic section endings, decoration text, emoji as icons, dead controls and fake success. Exception: OLE's small-caps eyebrows and one accent word per H2 are recorded intentional brand choices, not slop — they stay because the brand file says so, not by habit.
- **better-design's direction deal and effects pool.** OLE already has a direction; never deal a random one. The effects pool (dither fields, dot language, orbiting light, brushed metal, blueprint rails, coverflow, barcode scrubber, dot globes) is opt-in only and mostly conflicts with calm minimal — a surface with no pool effect is complete. At most the header-morph or a scroll scene, and only if the concept demands it.
- **Springs, bounce, 3D transforms, clip-path tricks, hold-to-delete, drag momentum.** App-component patterns from emil-design-eng; not for a marketing site unless a real OLE interaction needs them. Bounce stays out of professional surfaces.
- **Dashboard/admin patterns, file-upload drop zones, drag-to-reorder.** `interface-design` and better-design cover working tools; OLE's site is marketing/proof, not a tool.
- **Stack prescriptions.** `baseline-ui` mandates Tailwind defaults, motion/react, tw-animate-css, Base UI/Radix primitives and `cn`. OLE is headless Next.js behind Fastly/Firebase — take the principles (compositor-only animation, named transitions, one accent per view), do not migrate libraries.
- **"Never animate unless explicitly requested" (baseline-ui).** Superseded: OLE's direction explicitly requests motion, scroll-driven and in-place. The constraint that survives is "never animate without a named function".
- **Ambient backgrounds, canvas particles, dashboard sequences, marquees by default.** Idle noise. Only on a specific brief, with a pause control and a reduced-motion fallback.
- **fixing-metadata (OG tags, canonical, social cards).** SEO metadata, not design — belongs in a launch audit, not this skill.
- **Taste Skill's dealer system.** Dealt palettes, font pairings, hero layouts, starter.html/system.css, shader grounds, WebGL scenes, dealt moments and its Stop-hook gate do not apply: OLE already has palette, type, hero and direction. Take its planning, real-imagery and browser-gate discipline only. No shaders/WebGL on OLE marketing pages.
- **Impeccable's absolute eyebrow ban and bolder/overdrive/delight moves.** Impeccable bans kickers/eyebrows outright; OLE's small-caps eyebrows + one accent word are intentional brand and stay (the brief wins). Bolder/overdrive/delight/colorize are not OLE moves — quieter, distill, clarify, polish, harden are. Do not install its binary, hooks or live mode unasked.
- **ThinkUI as a second reference library, and any paid MCP by default.** One reference source only (Uizze, free/public first). Paid catalogue, account or token steps are Devon's decision.
- **Video.** Never video: video generation is not available for this account in this country/region (lasting restriction, 403 — do not retry or route around it). Motion is CSS/JS/Lottie on the page.

## OLE rules that override everything above

- Hero stays untouched (typewriter + canvas motion graphic).
- Google palette, max 3 brand colours per asset, Plus Jakarta Sans 800 headlines + Inter body, generous whitespace, one concept per asset, never dark backgrounds for text-heavy assets, graphics must not feel like AI.
- Motion is scroll-driven, never autoplay; no parallax photography, no hover-heavy effects.
- Preview-branch review: site changes go to the repo's existing `preview` branch, never a new branch and never `main`; Devon previews and merges himself.
