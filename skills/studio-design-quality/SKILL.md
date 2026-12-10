---
name: "studio-design-quality"
description: "Use when designing, building, restyling or reviewing any website, funnel or landing page so it looks made for that client by a human designer, not templated or AI-generated."
---

# Studio design quality

The standard for every page the studio ships. The aim is a page that looks designed for this one client, carries the offer clearly, and does not read as AI-made. Design serves conversion: a beautiful page that hides the offer or the action has failed.

Sources (ideas rewritten in our words, all permissively licensed): Anthropic frontend-design (Apache 2.0), pbakaus/impeccable (Apache 2.0), Nutlope/hallmark (MIT), funboy322/avoid-ai-design (MIT), Leonxlnx/taste-skill (MIT), emilkowalski/skills (MIT). Local toolkit: `<pack-root>/toolkit/`.

## 1. Ground the design in the client, not a style menu

- Before any visual choice, write one line each: the client, what they sell, who visits, the one action the page drives.
- Take the look from the client's world: their trade, materials, place, era, customers, real photos. A roofing company, a med spa and a SaaS coach should never share a look.
- If the client has a brand (colors, fonts, logo, DESIGN.md, existing site), it wins over taste. Match it exactly.
- No brand: propose 2 palettes, 1 font pairing and a voice, and let the studio owner choose.
- Material inventory before building, in three lists: real (facts, numbers, photos, quotes the client gave), pictures (what each image slot will show and where it comes from), absent (proof we do not have). Absent proof becomes a clearly marked placeholder, never an invention.

## 2. Plan, then check the plan against the defaults

Write a compact plan before code:
- Color: 4 to 6 named hex values, each with a job (ground, text, action, accent, surface). If all come from one hue, the palette has not decided anything.
- Type: 1 or 2 families with roles. Never the same default faces on every project (Inter, Poppins, Montserrat for everything). Set a clear scale.
- Layout: one sentence plus a small ASCII wireframe. Say whether content is left or center aligned.
- Signature: the one memorable element, made from the client's strongest real thing (their best photo, the product doing its job, the price as the offer, a quiz or calculator to try).

Then review it: would I arrive at this plan for any similar business? If yes, change that part and say what changed. For concepts (step 4 of the studio workflow), the 2 to 3 concepts must differ in layout and signature, not just color.

## 3. Common AI tells to avoid unless the brief asks for them

First-order (anyone notices): purple-to-blue gradients, gradient headline text, Inter everywhere, centered hero over three identical icon cards, untouched Tailwind or shadcn defaults, emoji as icons.

Second-order (designers notice): cream background with serif and terracotta accent; near-black with one acid green or vermilion accent; broadsheet hairlines and zero radius; every section chopped into identical rounded cards with the same soft shadow; a card inside a card; tracked ALL-CAPS eyebrow labels above every heading; one italic or colored word inside a headline; meta strings joined with middle dots; arrows glued to button text; mono font as a "tech" costume; decorative 01 / 02 / 03 when the content is not a sequence; the big-number hero with small stats and an accent; the same fade-up on every section; glassmorphism as decoration.

Copy tells: "Elevate your...", "Unlock...", "Seamless", "It's not X, it's Y", triplets like "No X, no Y, no Z", exclamation marks, vague claims a competitor could also write.

A tell is a default nobody chose. If the brief chose it, keep it.

## 4. Craft floor (build to it without announcing it)

- Tokens: every color and font comes from CSS variables at `:root`. One container width, one primary button style, one radius per nesting level.
- Hero: headline, one supporting sentence and the primary action visible at 1280x800 and on a 390px phone without scrolling. Headline about 7 words or fewer when possible.
- Words: about 80 words per screen. Fullness comes from scale and pictures, not more text.
- Type: body 16px or more, line length under about 75 characters, more space above a heading than below.
- Contrast: body text at least 4.5:1, large text at least 3:1. Secondary text on colored grounds is tinted from that color, not flat gray.
- States: every control has hover, focus-visible, active, disabled, loading and error states. Tap targets 44px or more.
- Layout safety: `overflow-x: clip` on html and body, grid tracks `minmax(0, 1fr)`, long headings wrap.
- Motion: one deliberate moment (a hero entrance or one reveal), not scattered effects. Animate transform and opacity only, never `transition: all`. Always respect `prefers-reduced-motion`, and content must show with scripting off.
- Images: real client photos first; otherwise licensed stock (Unsplash, Pexels) credited in the footer, or a clearly marked placeholder slot with its size. Say where every image came from. Icons from one real library (Lucide, Phosphor, Tabler) in one stroke weight.
- Performance: compressed images with width and height set, lazy-load below the fold, at most 2 font families with font-display swap.

## 5. Check before showing the studio owner

1. Run the scanner on the built files when Node is available: `node <pack-root>/toolkit/avoid-ai-design/scripts/detect.mjs <files>`. Fix P0 and P1 findings or note why the brief wants them.
2. Look at the rendered page at 1440, 768 and 390 wide if a browser or screenshot tool is available. Otherwise say the visual checks are inferred.
3. Silhouette test: blur the screenshot. Could this be any other business's page? If yes, push the signature further.
4. Mirror test: remove one decoration that does not serve the offer.
5. Report: what the direction is, where it came from in the client's world, what was changed from the default and why.

## Rules that always hold

- Never invent metrics, testimonials, reviews, logos or case-study counts. Mark placeholders clearly, like `[PLACEHOLDER: client testimonial with name and photo]`.
- Never copy a competitor's layout, text or images. Learn principles from them only.
- Keep each client's brand, files and tokens separate. Never reuse one client's layout for another.
- Multi-page sites share one design contract (DESIGN.md with tokens, nav, footer, type scale). Vary across clients, never within one site.