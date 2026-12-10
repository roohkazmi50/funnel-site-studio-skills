---
name: "creative-direction-effects"
description: "Use when a site or funnel needs a bold, original concept or creative effects: concept ideas, motion, scroll and page transitions, hand-drawn or generative visuals, animated icons, without hurting conversion or speed."
---

# Creative direction and effects

This skill helps the studio's pages feel original and crafted while they still convert. Use it with studio-design-quality (the floor and the anti-AI rules) and funnel-strategy-cro (the marketing plan). Creativity serves the offer. If an effect hides the offer, slows the page or gets in the way of the form, cut it.

Sources (ideas rewritten in our words, all MIT licensed): juliobsz/skills (awwwards), madebymustafa/design-taste (taste-motion), AThevon/genjutsu (css-native, canvas-generative), mocasus/unprompted (reference world), oil-oil/oil-ui. Library list and licenses: CREDITS.md at the pack root.

## 1. Concepts that cannot be moved to another client (step 4)

A concept is a set of rules borrowed from a world, not a style. "Dark minimal with gradients" is a style. "The page is a job ticket: each service is a work order you tear off" is a concept, because it decides layout, motion, type, interactions and copy.

Write 3 concepts, each from a different territory:
1. **Name and identity:** what the business name means, sounds like, or looks like as letters.
2. **The material of the trade:** the physical things of the client's work (a roofer's shingles and pitch lines, a dentist's shade guide, a bakery's flour and proofing times, an accountant's ledger and stamps).
3. **Place and culture:** the city, local signage, climate, landmarks, materials. Be specific and avoid clichés like flags.
4. **How they work:** their process as a metaphor (before and after, a checklist, a recipe, a blueprint to build).
5. **A strict formal rule:** one rule taken to the extreme (one typeface at one size, a single horizontal strip, everything on a 3x3 grid).

For each concept, give: a one-sentence idea, a layout rule, a motion verb ("settles like paper", "snaps like a shutter"), the type voice, the palette source, the signature moment, and the frame people would screenshot. Then give its anchor, the real fact about this client the concept depends on.

Swap test: put a different client in the sentence. If it still works, it is a style, so redo it. Score each concept 1 to 5 on originality, fit, feasibility and conversion safety, and recommend one. A concept must carry through to the form, the thank-you page and the footer, not only the hero.

Scale the theatre to the job:
- Paid-traffic lead pages and local services get craft in type, photos and layout, plus one small signature moment. No loaders, no WebGL, no smooth-scroll hijack.
- Brand, launch, portfolio and high-ticket pages can earn a page transition, a scroll story or a shader background.

## 2. Motion system

Duration tokens:
- Hover and press: 100 to 150ms.
- State changes and small entrances: 200 to 300ms.
- Section reveals and dialogs: 400 to 600ms.
- The one hero sequence: 600 to 900ms in total.

Easing tokens:
- Standard: `cubic-bezier(0.4, 0, 0.2, 1)`.
- Entrance: `cubic-bezier(0.22, 1, 0.36, 1)`.
- Exit: `cubic-bezier(0.4, 0, 1, 1)`.
- Playful overshoot: `cubic-bezier(0.34, 1.56, 0.64, 1)`, at most once per element.
- Never use ease-in-out everywhere.

Rules:
- Animate only transform and opacity, plus clip-path or mask for reveals. Never animate width, height, margins, top or left.
- Reveals move 8 to 16px at most. A section enters in 2 or 3 stages (heading, then body, then CTA), 60 to 120ms apart, and plays once.
- Use one signature moment per page. No fade-up on every section, and no looping floats.
- Hover changes one property only (a tone, a 1 to 3px lift, or an underline drawing in). Press does the reverse.
- Content is visible by default. Animations enhance it, so the page still works with scripts off.
- Always include this reduced-motion fallback:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; scroll-behavior: auto !important; }
}
```

## 3. Choose the lightest tool

1. **Native CSS first:**
   - Scroll-driven animation: `animation-timeline: view()` or `scroll()`. Wrap it in `@supports (animation-timeline: view())` so it is skipped where unsupported, and keep content visible by default.
   - View Transitions: `@view-transition { navigation: auto; }` for multi-page sites.
   - `@starting-style` for popups and menus.
   - Staggers with `animation-delay`.
2. **A small library when CSS cannot do it:** anime.js or Motion (MIT) for timelines and springs, Splitting (MIT) for headline letter effects, Vivus (MIT) for SVG line drawing, Rough Notation (MIT) for hand-drawn underlines and circles.
3. **GSAP** (free license, all plugins included) for complex scroll stories, ScrollTrigger pins, SplitText and SVG morphs.
4. **Heavy tools only when the concept needs them:**
   - Lenis smooth scroll, never on form-heavy pages.
   - Swup or Barba page transitions.
   - Three.js or OGL shaders, only for tech, product or launch pages, and paused when off screen.

Budget: no more than about 60KB of extra gzipped script on a lead page. Load scripts with `defer`, and lazy-load anything below the fold. On mobile, cut parallax and heavy effects first.

## 4. Effects that read as human-made

- **Hand-drawn marks:** a Rough Notation underline or circle on the one key phrase (not on every headline), a Vivus signature or route drawing, Rough.js sketch frames around real photos.
- **Custom visuals from the trade:** SVG made from the client's own material, like blueprint lines, stitching, recipe cards or a map of their service area. Make these instead of stock illustrations.
- **Generative textures:** a css-doodle or canvas pattern seeded from the brand colors, such as subtle grain, topographic lines or a woven grid. Keep it low-contrast behind text, and keep it static under reduced motion.
- **Typography as the visual:** a large variable-font headline whose weight or width shifts on scroll or hover. Split-word reveals for the hero only.
- **Photo treatments:** a consistent duotone, crop or frame rule across all photos. Use real client photos whenever possible.
- **Animated icons:** Lottie files (lottie-web, MIT), written or edited with the diffusionstudio/lottie skill, in one stroke style that matches the icon family.
- **Interactive proof:** a before and after slider, a savings or quote calculator, a quiz, or a service-area map. These are creative and also capture leads.

Avoid these, since they read as templated or AI-made: stock parallax on every image, particle networks, blob gradients, glassmorphism cards, cursor followers on lead pages, typewriter headlines, auto-rotating testimonial carousels, and generic Animate.css bounces.

## 5. Platform notes

- **GoHighLevel:** add CSS in the page or funnel custom CSS. Add scripts in the custom JS/HTML element or the funnel head and footer tracking code. Target stable element IDs and classes you set in the builder. Test in preview on mobile, and check that forms, calendars and tracking events still fire.
- **WordPress:** enqueue scripts in a child theme or a code snippets plugin, not inline in every block. Avoid animation plugins that load on every page.
- **HTML:** use ES modules from a pinned CDN version or self-hosted files, and pin versions.

## 6. Check before showing the studio owner

- Does the concept pass the swap test, and does it carry through the whole funnel?
- Is the offer and primary CTA visible on the first screen on mobile, with nothing animating in front of it?
- Does the page work with reduced motion on and with JavaScript off?
- Mobile performance: LCP under 2.5s, no layout shift, smooth scrolling on a mid-range phone.
- Do forms, calendars and tracking events still work after the effects are added?
- Is every library and asset listed with its license, and is every image source named?

Hand over the chosen concept card (idea, anchor, motion verb, signature, screenshot frame), the effects used with their libraries and licenses, and one A/B test, for example signature moment on versus off, measured on conversion and not just time on page.