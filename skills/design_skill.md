# Design Asset Pipeline Skill — Online Everywhere

Use this skill when generating design assets (static images, motion graphics, videos)
for LinkedIn posts. The pipeline: **post → brief → concept approval → design brief → tool script → rendered asset → self-score → graphic approval → publish live → verify live**.

## The design rules (approved Nov 29, 2026 — these govern every graphic)

- Google palette only: blue #4285F4, red #EA4335, yellow #FBBC05, green #34A853; navy #202124 for text only. Max 3 brand colours per asset.
- Light, clean backgrounds. Never dark backgrounds for text-heavy assets.
- Plus Jakarta Sans headlines (800), Inter body.
- One concept per asset, generous whitespace, headline → stat → body → CTA.
- Quantified hook + Barbados context on every asset.
- Google bar is NOT a default: arrange it by the service the piece promotes (Digital Launchpad = blue, Conversion Catalyst = red, Paid Media Ignition = yellow, Proactive Partnership = green; promoted service's colour leads, others follow in ladder order; full bar in standard order only for flagship/series pieces; Strategic Intelligence posts use a dark bar — a thin solid dark navy #202124 strip).
- Never pitch Ollie. No Ollie glow, no Ollie logo, no Ollie copy in any graphic.
- Poster style with real people, not infographics. People are AI-generated photorealistic images, never presented as real photographs. A hero image is required; people are optional.
- The goal: the graphic must not feel like AI. It should feel like a human in Barbados made it — a real photo, a clear act happening, our brand look, from the first build. This applies to Instagram graphics too, not just LinkedIn.
- The hero must show the definitive act the post is about — not people about to do it. Fresh ideas only, no repeats of previous concepts.
- Image-first: the first build already uses a photographic hero showing the definitive act. The 40% → 95% improvement (text/infographic first, then photographic hero) is the starting point, not a rework step — never build a people-about-to-do-it v1.

## The 95% rubric

Score the hero on one question: does it show the definitive act, or people about to do it?

- ~40%: people about to do it.
- 75%: the act is happening but generic.
- 95%: the act, specific to the post, unmistakable.
- Below 95%: rebuild. Do not send it to Devon.

## Start where we finished — the 40% lesson, baked into the start

Our first graphics scored ~40% (people about to do the act — ticket 102 v1). Together we improved them by switching to images: a photographic hero showing the definitive act happening (102 v2, hand tapping a card on a terminal, 75%; 136 v3, shop closed, customer calling for a quote with no one to answer, 95%). That improvement is the starting point now, not a rework step — nothing of it gets lost. The brief must name the hero image and the act it shows before any build starts, and the first build is image-first.

## Graphic generation brief — the tight, descriptive template (use for every asset)

Before any graphic is generated, write this brief on the ticket. Every field is mandatory. A blank field means the graphic is not built.

1. **Service:** [one of the ladder — Digital Launchpad, Conversion Catalyst, Paid Media Ignition, Proactive Partnership, Strategic Intelligence]
2. **Definitive act (one sentence):** [what the hero is DOING, present tense, specific to this post]
3. **Hero image — describe it like a photo brief:**
   - Subject: [who/what — e.g. a customer's hand tapping a bank card on a payment terminal]
   - Action: [the act, frozen mid-motion]
   - Setting: [where — a Bajan shopfront at night, a small business counter, a Bridgetown street]
   - Framing: [close-up on the act, or wide shot with the act centred]
   - People: [AI-generated photorealistic Bajan people; no identifiable face unless the act needs it; never present as a real photograph]
   - Mood/light: [warm daylight / late-night shop lights]
4. **Composition:** photographic hero fills the frame; headline over or below the hero (never covering the act); then stat, then one line of body, then CTA. Generous whitespace. One concept only.
5. **Palette:** Google palette only — [leading colour hex for the promoted service], plus at most two others; navy #202124 for text only. Light, clean background (white or a very light tint of the leading colour). Never a dark background.
6. **Type:** Plus Jakarta Sans 800 headline; Inter body.
7. **Google bar:** [service-led order — promoted service's colour leads, others follow in ladder order; full bar only for flagship/series pieces; Strategic Intelligence uses a thin solid dark navy strip].
8. **Quantified hook + Barbados context:** [the number and the Bajan angle].
9. **Must NOT contain:** dark backgrounds, Ollie (no copy, logo, glow), infographic style, charts or diagrams as the hero, people about to do the act, a stock-photo look, anything that looks AI-generated (over-smooth, plasticky, impossible hands or details), more than 3 brand colours.

**Worked examples — the bar. Match these, don't repeat them:**
- 75%: hand tapping a card on a terminal — the act of buying, happening now (ticket 102 v2).
- 95%: shop closed late at night, customer calling for a quote, no one to answer (ticket 136 v3).
- 95%: SHEIN bags raining over a Bajan street (ticket 79 v5).

**Generation check (before the graphic is shown to anyone):** read the brief back against the rendered graphic — does the hero show the act? Is it image-first, not text-first? Are the palette and bar right? If any answer is no, rebuild the brief, not the graphic.

## Tool Selection Guide

| Asset Type | Tool | When to Use |
|------------|------|-------------|
| Motion graphic (text + animation) | HyperFrames | Stats, quotes, comparison visuals, branded explainers |
| Cinematic AI video | Seedance 2.0 | Emotional storytelling, scene-based narratives, quad-modal (text+image+audio+video) |
| Short-form vertical video | Higgsfield AI | Reel-style content, lip-sync, character-driven, camera control |

## Workflow

1. **Draft the post** — Use the post templates (Template 1-10) for the message
2. **Brief + concept** — Write the brief using the Graphic generation brief template below (service, definitive act, hero image, fresh one-line concept, quantified hook + Barbados context). Do NOT build until Devon approves the concept (Gate 1).
3. **Generate a design brief** — Call `design_brief_from_post(post_content)` to auto-detect the campaign and get tool recommendations
4. **Generate the script** — Based on the recommendation:
   - `generate_hyperframes(post_content=...)` — outputs an `.html` file
   - `generate_seedance_prompt(post_content=...)` — outputs a JSON prompt
   - `generate_higgsfield_script(post_content=...)` — outputs a JSON script
5. **Render (HyperFrames only)** — `render_hyperframes(script_path)` runs `npx hyperframes render`
6. **Self-score** — Score the graphic against the 95% rubric. Below 95% = rebuild.
7. **Graphic approval (Devon)** — Only after Devon approves the graphic at 95%+.
8. **Post with asset** — Use `post_image(text, image_path)` to publish with the rendered frame/thumbnail, live on Devon's approval, once only. Verify the live post (og:image is the approved graphic, copy exact) before calling it done.

## Campaign-to-Asset Mapping

| Campaign | Visual Treatment | Primary Tool |
|----------|-----------------|--------------|
| 78.7% Crisis | Single red bar at 78.7% | HyperFrames |
| Gov Tax Credit | Barbados map with currency nodes, countdown | Seedance 2.0 |
| Website Speed | Speedometer, competitor comparison | HyperFrames |
| AI Agents | Pulsing network | HyperFrames |
| Brand Identity | Before/after split, cohesive reveal | Seedance 2.0 |
| Case Studies | Testimonial overlay, result metric | Higgsfield |

## Brand Constants (for handwritten scripts)

```python
COLORS = {
    "primary": "#4285F4",
    "red": "#EA4335",
    "yellow": "#FBBC05",
    "green": "#34A853",
    "navy": "#202124",
    "navy_muted": "#5F6368",
}
FONTS = {"headlines": "Plus Jakarta Sans", "body": "Inter"}
TAGLINE = "Data-Driven Marketing, Accelerated by AI."
```

## HyperFrames Composition Tips

- Use `@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&family=Plus+Jakarta+Sans:wght@700;800&display=swap');` to load brand fonts
- Frame: 1920x1080px for landscape, 1080x1920px for vertical
- Animation: fadeUp (0.8s ease, staggered delays) for text reveals
- Background: light, clean — white or a very light tint of the service colour. Never a dark navy background.
- Accent bar: service-led — the promoted service's colour leads, others follow in ladder order. Full four-colour bar in standard order only for flagship/series pieces; Strategic Intelligence uses a thin solid dark navy strip.

## Available Tools

### MCP / design
- `generate_hyperframes(campaign_id, post_content, output_name)` — Create HTML composition
- `generate_seedance_prompt(campaign_id, post_content)` — Create video prompt JSON
- `generate_higgsfield_script(campaign_id, post_content)` — Create cinematic script JSON
- `render_hyperframes(script_path, output_path)` — Render HTML → MP4
- `list_design_assets(campaign_id, tool, status)` — Browse generated assets
- `design_brief_from_post(post_content)` — Full design brief with tool recommendations
