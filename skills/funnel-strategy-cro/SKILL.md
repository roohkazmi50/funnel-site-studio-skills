---
name: "funnel-strategy-cro"
description: "Use when planning a funnel, writing its offer and copy, auditing why a page or funnel is not converting, or choosing tracking, follow-up and A/B tests for leads, bookings or sales."
---

# Funnel strategy and CRO

Every site or funnel needs a marketing plan before it needs a design. This skill covers the brief, the funnel map, the offer, the copy, the conversion audit, tracking and follow-up.

Sources (ideas rewritten in our words, MIT licensed): coreyhaines31/marketingskills (cro, form CRO, copywriting, offers, lead-magnets, popups, conversion-tracking, ab-testing, emails), GabrielAmz/web-anatomy, CosmoBlk/email-marketing-bible. The value equation comes from Alex Hormozi's $100M Offers, as summarized in marketingskills.

## 1. Brief (ask only for what is missing)

Client, offer, audience, main goal (opt-in, booking or sale), traffic source (Meta ads, Google ads, organic, email, referrals), platform (GHL, WordPress, HTML), deadline, proof on hand (reviews, results, photos, credentials), current conversion rate if live.

## 2. Map the funnel before any page

Write the path as stages, one goal per page:

- Traffic source and its promise (the ad or post) -> landing page (one action) -> thank-you or confirmation page (next step: book, watch, join, check inbox) -> follow-up (email and SMS) -> sale or appointment -> after-sale (review request, referral, upsell).

Pick the funnel type by goal:
- Lead magnet funnel: free checklist, guide, quiz or calculator -> email capture -> nurture -> call or offer.
- Booking funnel (local services, coaches, clinics): offer page -> short form or calendar -> confirmation with what to expect -> reminders to cut no-shows.
- Webinar or VSL funnel: registration -> reminders -> event or video -> offer -> follow-up.
- Tripwire or sales funnel: low-cost offer -> order bump -> upsell or downsell -> onboarding.
- Quiz funnel: questions that segment -> email gate before results -> tailored offer per segment.

For each stage name the one metric that matters (click-through, opt-in rate, show rate, close rate).

## 3. Market research (step 2 of the studio workflow)

Look at 5 competitors and 3 best-in-class pages in the niche. For each, note the offer, headline, section order, proof, CTA and form length. Say what to copy in principle and what to avoid. Never copy their text, images or layout. Use one exemplar for layout direction only, never a blend of several and never its words.

## 4. Offer

Value = (dream outcome x perceived likelihood) / (time delay x effort and sacrifice). Strengthen the offer by raising outcome and believability or cutting time and effort, before touching price.

A complete offer has: the core deliverable, bonuses, a guarantee, an honest reason to act now (real deadlines or real capacity only, never fake countdown timers), a name, and a price with payment options. Flag any part that is missing.

## 5. Copy

- Lead with clarity: a visitor understands what this is, who it is for and what to do within 5 seconds.
- Headline patterns: "Get [outcome] without [pain]", or a specific promise with a number or timeframe the client can support.
- Message match: the headline repeats the promise of the ad or link that sent the visitor.
- Benefits over features, specific over vague, the customer's own words over industry jargon.
- Three tests for every line: can the reader picture it? Can it be proven true or false? Could a competitor say the exact same thing? Rewrite lines that fail.
- Buttons name the result: "Book my free consult", "Send me the checklist", not "Submit" or "Learn more".
- Claims need a source. If a claim is not supported, write `[NEED: proof, e.g. review export or before/after photos]` instead of softening it.
- Plain words, active voice, no exclamation marks, no "elevate, unlock, seamless, game-changer".

## 6. Page structure that persuades

Typical order, adapted to the client: hero (promise, one sentence, primary CTA, real visual) -> problem in the customer's words -> the offer and how it works (3 steps only if it really is a sequence) -> proof (attributed testimonials, results, photos, credentials) -> benefits -> objections and FAQ (price, "will it work for me", time, risk) -> guarantee -> final CTA. Repeat the CTA at decision points. On paid-traffic landing pages, remove the main navigation.

## 7. CRO audit (step 6) in order of impact

1. Value proposition clarity. 2. Headline and message match. 3. CTA copy, placement and one clear primary action. 4. Visual hierarchy and scanning. 5. Trust signals near the CTA and after claims. 6. Objection handling. 7. Friction: form length, unclear next step, mobile problems, slow load (aim for LCP under 2.5s).

Output as: quick wins, high-impact changes, test ideas, and 2 to 3 copy alternatives for the headline and CTA. List fixes by impact.

## 8. Tracking (always plan it, never guess)

- Decide what counts as a conversion first: a confirmed form submission, a booked appointment, a purchase. A button click is not a conversion.
- Fire on confirmed success only (the platform's success event, or a thank-you page guarded against refreshes and direct visits).
- Ask what already sends conversions from a server or native integration (Meta Conversions API, GHL native integrations) before adding a pixel event, to avoid double counting.
- Standard events: GA4 `generate_lead` or a named conversion, Meta Pixel `Lead`, `Schedule`, `Purchase`; GHL form, survey and appointment triggers. Add UTM capture into hidden fields so the CRM knows the source.
- Mark every finding as observed, reported or inferred. Never fire a real test conversion on a live account without the studio owner's yes.

## 9. Follow-up and lead conversion

- Speed to lead: instant confirmation email and SMS, then a call task or AI reply within 5 minutes for booking funnels.
- Welcome or nurture sequence (3 to 7 emails): deliver the promise, quick win, story and proof, objection, clear offer, last call.
- Booking reminders: confirmation, 24 hours before, 1 to 2 hours before, no-show recovery.
- Pipeline stages in the CRM match funnel stages, so drop-off is visible.
- Respect consent: opt-in checkbox for SMS (A2P/TCPA in the US), unsubscribe in every email, privacy link on every form.

## 10. Review and A/B tests (step 7)

Show what changed and why, then suggest 2 A/B tests, each as: hypothesis (because we saw X, changing Y will improve Z), primary metric, and minimum sample before calling it. Test one big thing at a time: headline angle, offer framing, form length or step count, proof placement, CTA copy.

## Rules

No made-up results, reviews or numbers. Placeholders are clearly marked. Show the studio owner before anything goes live, and never enter passwords or API keys.