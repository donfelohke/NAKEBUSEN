# NAKEBUSEN — Website UX & Publication SOP

**Date:** 12 December 2026  
**Status:** CURRENT DESIGN/QA SPECIFICATION; implementation and live testing remain unverified.  
**Primary identity:** NAKEBUSEN · LOCS · ELDORET, KENYA  
**Commercial promise:** Beautiful Roots. Considered Loc Care.

## 1. Scope

This SOP governs the NAKEBUSEN public information and enquiry experience. It is not a booking, checkout, payment, customer-management or WARENA service interface.

The site remains a static, one-page HTML/CSS experience:
- no framework or build system unless separately approved;
- no analytics, tracking pixels or behavioural surveillance;
- no remote fonts/CDN dependencies;
- no unnecessary runtime JavaScript;
- English/Kiswahili content parity;
- mobile-first responsive layout;
- semantic HTML, keyboard access, visible focus and reduced-motion support.

## 2. Canonical content

- NAKEBUSEN · LOCS · ELDORET, KENYA.
- Beautiful Roots. Considered Loc Care.
- Current and sole operating base: Eldoret Town, Uasin Gishu County, Kenya.
- Cultural/business provenance: Kanamkemer, Lodwar, Turkana County; not a current branch.
- Retouch & Styling — fixed KES 700.
- Sisterlocs Retie — fixed KES 1,500.
- Artificial Locs Installation — fixed KES 3,500; mid-back length, materials included.
- Braiding and nail care are private/on-demand enquiries, not public headline offers.
- Enquiry is not a booking; human confirmation is required.
- CTA: **ENQUIRE ON WHATSAPP**.

The Service Catalogue is authoritative for service names, prices and public scope. Do not add unconfirmed inclusions, duration, qualifications, availability, opening hours or location details.

## 3. Information hierarchy

1. **Identity and promise:** immediate recognition and specialist loc-care positioning.
2. **Services and fixed prices:** three clear entries; no variable-price markers.
3. **Work evidence:** authentic photography only with separate publication consent.
4. **Service approach:** scope, suitability and human confirmation.
5. **Location:** Eldoret operating base and verified arrival cue; Lodwar only as provenance.
6. **Enquiry:** prominent WhatsApp action, readable phone number and email.
7. **Footer:** concise brand attribution and legal/privacy links.

## 4. Interaction requirements

- WhatsApp link opens the approved business contact.
- Phone and email links work on mobile.
- No form collects customer data unless its purpose, retention, access and privacy handling are explicitly approved.
- No fake buttons, dead links, auto-confirmation, fabricated availability or success states.
- A CTA must state the actual next step; an enquiry must not be represented as a confirmed appointment.
- Language switching, if implemented, must preserve equivalent meaning and all current prices.

## 5. Visual system

- AMOLED black/charcoal foundation.
- Forest green anchor.
- Warm ivory text.
- Clay secondary tone.
- Muted ochre highlight.
- Cormorant Garamond headings; Inter body; JetBrains Mono prices/labels.
- Fonts must be locally hosted with appropriate licensing or fall back to system fonts.
- Photography is unfiltered, authentic and consented; no beauty scoring, face analysis or deceptive retouching.

## 6. Accessibility and responsive QA

- Use semantic landmarks, heading order, labels and alt text.
- Ensure keyboard navigation and visible focus.
- Verify text/background contrast and non-colour status cues.
- Respect reduced-motion preferences.
- Test at narrow mobile widths, tablet and desktop.
- Check zoom/reflow, touch target spacing, readable line length and no horizontal overflow.
- Review EN/SW copy for meaning parity with a fluent human reviewer.

## 7. Acceptance record

A release review must record:
- commit and deployed version;
- browser/device and viewport;
- internal/external link results;
- service names/prices checked against catalogue;
- contact CTA result;
- accessibility checks performed;
- consent status for every published image;
- unresolved defects and reviewer;
- whether live deployment was actually inspected.

Source-code review and CI are not evidence that the deployed site passed manual browser QA. No deployment is claimed by this SOP.
