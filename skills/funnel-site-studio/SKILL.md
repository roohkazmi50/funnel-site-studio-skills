---
name: funnel-site-studio
description: Use for any website, landing page or funnel job (GoHighLevel, WordPress or HTML) from brief to review; runs the 7-step studio workflow and calls the four studio skills at the right steps.
---

# Funnel & Site Studio (combined workflow)

This is the hybrid skill of the pack. It runs one workflow from brief to review and pulls in the four specialist skills at the right steps:

- **funnel-strategy-cro**: the brief, funnel map, offer, copy, CRO audit, tracking, follow-up and A/B tests.
- **studio-design-quality**: the brand read, the anti-AI design rules, the craft floor and the design checks.
- **creative-direction-effects**: concepts built from the client's world, motion, and creative effects.
- **landing-page-lead-capture**: the build itself, plus forms, popups, quizzes, GHL, WordPress and HTML notes.

If a specialist skill is not installed, open its SKILL.md in `skills/<name>/` of this pack and follow it.

Goal: more leads, bookings and sales from every page, with a design that feels made for that one client. Looks never come at the cost of the marketing plan, and the marketing plan never comes at the cost of the client's identity.

## The workflow (always in this order)

1. **Brief** (funnel-strategy-cro section 1). Gather the client, offer, audience, goal (opt-in, booking or sale), traffic source, platform and deadline. Ask only for what is missing.
2. **Market research** (funnel-strategy-cro section 3). Review 5 competitors and 3 best-in-class pages in the niche: their offers, headlines, layout, proof and CTAs. Say what to copy in principle and what to avoid. Never copy their text, images or layout.
3. **Brand read** (studio-design-quality section 1). Pull colors, fonts, logo, tone and photos from the client's site or brand files. If there is no brand, propose 2 palettes, a font pairing and a voice, and let the owner choose. Write the material inventory: real, pictures, absent.
4. **Funnel map and offer** (funnel-strategy-cro sections 2, 4 and 5). Set the stages, one goal per page, the offer anatomy, and copy that passes the three tests.
5. **Creative direction** (creative-direction-effects section 1 and studio-design-quality section 2). Present 2 to 3 concepts from different territories. Each gets a name, mood, color use, layout idea and one signature element, and must pass the swap test. Let the owner pick before building.
6. **Build** (landing-page-lead-capture, with the motion rules and lightest-tool rules in creative-direction-effects). Build the full page: hero, offer, proof, benefits, objections and FAQ, strong CTA, mobile layout. Add working capture, tracking and the follow-up handoff. Make custom visuals and icons in the chosen style. Never reuse a layout from another client.
7. **Optimise** (funnel-strategy-cro section 7, studio-design-quality section 5, landing-page-lead-capture section 6). Check message clarity, one goal per page, load speed, mobile, form length, contrast and accessibility, trust signals and tracking (pixel, GA4, GHL events). Run the AI-tell scanner: `node <pack-root>/toolkit/avoid-ai-design/scripts/detect.mjs <files>`. List fixes by impact.
8. **Review** (funnel-strategy-cro section 10). Show the result with a short list of what changed and why, the open placeholders, and the tracking and follow-up map. Suggest 2 A/B tests.

## Rules that always hold

- Keep each client's brand, files and data separate. Never mix them.
- Do not copy a competitor's page, text or images. Use only licensed or original visuals, and say where every image came from.
- No made-up results, reviews, testimonials, logos or numbers. Mark placeholders clearly.
- Show the owner before publishing or changing anything live. Never enter passwords or API keys.
- Keep language simple and clear.

## Toolkit in this pack

- `toolkit/avoid-ai-design/`: AI-tell catalog and an offline scanner (Node 18+, reads files only). MIT.
- `toolkit/ui-ux-pro-max-data/`: landing page patterns, palettes, font pairings and UX rules as CSV. Use them as starting points, never as final picks. MIT.
- `toolkit/anthropic-frontend-design/`: Anthropic's frontend-design skill text. Apache 2.0.
