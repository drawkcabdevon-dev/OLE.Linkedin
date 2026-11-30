# LinkedIn Skill — Online Everywhere

Use this skill when managing LinkedIn for **Online Everywhere** (onlineverywhere.com),
a Barbados-based digital marketing consultancy.

## Brand Identity

- **Value Prop:** Data-Driven Marketing, Accelerated by AI
- **Location:** Barbados
- **Target:** Bajan SMEs / MSMEs with ghost sites, data blindness, slow UX
- **Never pitch Ollie.** Ollie is not promoted in LinkedIn content at this time — no Ollie copy, no Ollie logo, no Ollie glow in any post, caption or graphic.

## Services to Promote

| Service | Hook |
|---------|------|
| Digital Launchpad | "Your brand. Everywhere. From logo to Google." |
| Conversion Catalyst | "Find the friction. Fix the funnel." |
| Paid Media Ignition | "4.8x ROAS. Data-backed ad spend." |
| Proactive Partnership | "We handle marketing. You run your business." |
| Strategic Intelligence | (hook from the post brief — data-sovereignty angle) |
| Agentic Solutions | "AI agents work while you sleep" |

## Campaign Themes

1. **78.7% Crisis** — Most Bajan businesses exist only on social media
2. **Government Tax Credit** — Barbados funds digital upgrades
3. **Website Speed** — 0.4s load, no templates, no subscriptions
4. **AI Agents** — 24/7 automated marketing
5. **Brand Identity** — Unified look across every touchpoint

## Voice Rules

- Confident, not arrogant
- Plain English — zero jargon
- Reference Barbados directly
- Lead with a quantified claim (78.7%, 0.4s, 4.8x, $0/mo)
- End with a CTA

## Available Tools

### MCP / linkedin
- `whoami` — profile info
- `create_post(text, visibility)` — publish text post
- `post_image(text, image_path, visibility)` — publish with image
- `search_content(keyword, count)` — search recent posts
- `get_profile()` — connection count, headline

### MCP / local-data
- `save_draft` / `list_drafts` — manage drafts
- `log_published` / `list_published` — track published posts
- `add_lead` / `list_leads` — lead management
- `schedule_content` / `get_calendar` — content calendar

## Post-Handling Flow (approved Nov 29, 2026 — replaces the old build-first flow)

1. **Brief** — post copy, the service it promotes (one of the ladder), the definitive act in one sentence, the hero IMAGE (photographic, showing the act happening) and the act it shows, the fresh one-line concept (must not repeat any of the last 10 published graphics' concepts), the quantified hook + Barbados context. Image-first from the start: the 40% → 95% improvement we made together (text/infographic first, then photographic hero) is the starting point, not a rework step.
2. **GATE 1: concept approval (Devon)** — no graphic is built until Devon approves the concept in one line. If he rejects it, bring a different concept, not a different version of the same one.
3. **Build** — one concept per asset, to the design rules in `design_skill.md`.
4. **Self-score** — score the graphic against the 95% rubric (below) and write the score + the reason on the ticket. Below 95% = rebuild, not patch. Never send Devon a graphic below the bar.
5. **GATE 2: graphic approval (Devon)** — Devon approves the graphic at 95%+ BEFORE his approve-and-publish tap. The graphic must be attached to the ticket before that tap.
6. **Stage it right** — the approved graphic must REPLACE the draft's staged asset / work product. Attaching it as a file is NOT enough — the publish uses the staged asset.
7. **Publish live on approval** — live at slot time on Devon's approval, once only. Never scheduled — platform scheduling failed twice.
8. **GATE 3: verify live** — check the live post: og:image is the approved graphic, copy is exact. Only then call it done and mark the ticket done. Watch the outcome, not the prerequisite.
9. **Log it** — record the concept, the score and the live URL on the ticket, so the next post's fresh-idea check has something to check against.

## The 95% rubric

Score the hero on one question: does it show the definitive act, or people about to do it?

- ~40%: people about to do it.
- 75%: the act is happening but generic.
- 95%: the act, specific to the post, unmistakable.
- Below 95%: rebuild. Do not send it to Devon.

## Tickets

- Work on the EXISTING ticket. Never create a new ticket to fix an old one.
- Posts without a graphic get discarded. Posts with a graphic get improved under this script, reviewed by Devon, then posted when approved.
