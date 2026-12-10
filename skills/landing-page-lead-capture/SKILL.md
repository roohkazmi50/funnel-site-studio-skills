---
name: "landing-page-lead-capture"
description: "Use when building a landing page, opt-in, booking or sales page, form, popup or quiz in GoHighLevel, WordPress or plain HTML, so leads are captured, tracked and passed to follow-up."
---

# Landing page and lead capture build

The build step of the studio workflow. Use it after the brief, funnel map and concept are approved (see funnel-strategy-cro and studio-design-quality). The output is a full page with working lead capture, tracking and a clear handoff to follow-up.

Sources (ideas rewritten in our words, MIT licensed): coreyhaines31/marketingskills (form CRO, popups, conversion-tracking, signup), GabrielAmz/web-anatomy (build-page), nextlevelbuilder/ui-ux-pro-max-skill (landing patterns; data in `<pack-root>/toolkit/ui-ux-pro-max-data/landing.csv`).

## 1. Inputs to have before building

Approved concept (tokens, type, layout, signature), the written copy for every section, the one conversion goal, the platform, what happens after submit (thank-you page, calendar, email and SMS), and the list of real assets plus the placeholders still needed.

## 2. Sections to build

Hero, problem, offer and how it works, proof, benefits, objections and FAQ, guarantee if any, final CTA, a simple footer (privacy, terms, contact, image credits). Each section has one job. Real copy in every section, never lorem ipsum. Missing proof shows as a visible placeholder, e.g. `[PLACEHOLDER: Google review screenshot]`.

Mobile first: the hero CTA is visible on a 390px screen, there is a sticky or repeated CTA on long pages, text is 16px or more, tap targets are 44px or more, and nothing scrolls sideways.

## 3. Forms that convert

- Ask only what the next step needs. Lead magnet: email (plus first name if the emails use it). Booking: name, email, phone, and one qualifying question. Each extra field costs completions; ask the rest later or let the CRM enrich it.
- Single column. Visible labels above fields (placeholders are examples, not labels). The right input types: `type="email"`, `type="tel"` with `autocomplete` set, so phones show the right keyboard.
- Say why a field is needed when it is sensitive ("Phone, so we can text your appointment reminder").
- Inline validation with clear errors that say how to fix the problem. Never clear the form on error.
- Button text names the result ("Get my free quote"). Put a short reassurance line under it (no spam, how fast they hear back), and only claims that are true.
- More than 5 or 6 fields, or a quote or qualification flow: use a multi-step form, starting with the easiest question, with a progress indicator.
- Consent: privacy link on every form. A separate, unticked SMS consent checkbox with the required wording when texting US leads (A2P 10DLC and TCPA). GDPR consent wording for EU or UK audiences.
- Hidden fields for `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `gclid` and `fbclid`, so the CRM records where the lead came from.
- Spam protection: honeypot field or reCAPTCHA or Turnstile, not an extra visible question.

## 4. Other capture elements

- Popups: trigger on exit intent, after 50% scroll or on click, never instantly on mobile load (Google penalizes intrusive mobile interstitials). Easy close button, a polite decline line, frequency capped, keyboard accessible.
- Quiz or calculator: 3 to 7 questions, ask for email before showing results, send each segment to its own offer.
- Click-to-call and click-to-text buttons for local service businesses. Booking calendar embedded on the page or the thank-you page for booking funnels.
- Thank-you page: confirm what happens next, set expectations (when they will hear back), offer one next step (book now, watch, join group), and fire the conversion event here or on the form's success event.

## 5. Platform notes

**GoHighLevel**
- Build in Funnels or Websites using sections and rows. Keep one global color and font setup per client. Add custom CSS in page or funnel settings when the builder cannot reach a design detail, and keep it scoped to the client.
- Use native Forms, Surveys (multi-step) and Calendars so leads land in Contacts with tags. Map hidden fields to custom fields for UTMs.
- Workflows: trigger on Form Submitted, Survey Submitted or Appointment Booked. Then: add a tag, create or move the opportunity in the pipeline, send instant email and SMS, notify the owner, start the nurture or reminder sequence.
- Tracking: head tracking code in funnel or website settings for the GA4 and Meta Pixel base codes. Fire Lead or Schedule events on the thank-you step or form success. Check whether a native integration already sends conversions, to avoid doubles.
- Test the full path in preview with a test contact, then confirm the contact, tags, pipeline stage and messages all arrived. the studio owner approves before publishing or connecting a domain.

**WordPress**
- Prefer the client's existing theme and builder (block editor, Elementor, Bricks, GenerateBlocks). Put tokens in the theme's global styles or CSS variables, not inline on each block.
- Forms: the client's form plugin (Gravity Forms, WPForms, Fluent Forms) or an embedded GHL form. Send entries to the CRM by native integration or webhook.
- Tracking with Google Tag Manager or Site Kit. Use the form plugin's confirmed-submit event, not button clicks.
- Speed: cache plugin, compressed WebP images, no slider plugins, few third-party scripts. Run a performance review before launch.

**Plain HTML**
- One self-contained file or a small folder: semantic HTML (`header`, `main`, `section`, `footer`), CSS variables for tokens, no frameworks unless needed.
- The form posts to the client's CRM endpoint or form service. Until that exists, mark it `[PLACEHOLDER: form endpoint]`, never a fake URL.
- Add `meta` description, Open Graph tags, favicon, and `width` and `height` on images.

## 6. Accessibility and quality checklist before review

- One H1, logical heading order, alt text on meaningful images, labels tied to inputs, visible focus states, contrast AA, works by keyboard, reduced motion respected.
- Loads fast on mobile (LCP under 2.5s, no layout shift from images or fonts).
- One clear goal per page; every CTA leads to the same action.
- Tracking plan written: which event, where it fires, where it lands (GA4, Meta, GHL).
- Follow-up plan written: tags, pipeline stage, emails and SMS, owner notification.
- Run the studio-design-quality checks, including the AI-tell scanner.

## 7. Hand over

Show the studio owner the page (preview link or file), a short list of what was built and why, the open placeholders with their sizes, the tracking and follow-up map, and 2 A/B test ideas. Nothing is published or changed live without the studio owner's approval, and the studio owner enters any passwords or API keys.