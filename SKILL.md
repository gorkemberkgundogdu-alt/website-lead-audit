---
name: website-lead-audit
description: Create a premium pre-sales digital portfolio opportunity snapshot for a prospect website. Use when a design-led studio needs to review a lead’s current site before a redesign pitch, especially after requests such as “free audit”, “ön inceleme”, “opportunity snapshot”, “bu siteyi incele”, or “bu lead için audit hazırla”. Focus on UX, UI quality, brand perception, project storytelling, case studies, services, and the path to a project conversation; treat SEO, GEO, and technical quality only as supporting foundations.
---

# Digital Portfolio Opportunity Snapshot

Create a concise, evidence-led pre-sales audit for Studio V1BE. The output must make a prospect feel understood, not diagnosed. Present the new site as a stronger digital expression of existing work—not as a rescue of a bad site.

## Inputs and boundaries

Require a prospect website URL. Derive the organisation name from the site when possible. Use any supplied sector, audience, offer, or sales context.

Do not invent client names, project facts, dates, awards, metrics, outcomes, scope, process details, rankings, traffic, or conversion gains. If a relevant fact cannot be verified from the provided site or approved source material, either omit it or frame it as an information requirement for the next phase.

Use only material that is safe to quote or transform. Escape all external text before inserting it into HTML. Do not hotlink third-party images in the delivered file unless the user explicitly authorizes it; use local captures or stable approved URLs.

## Audit workflow

1. Inspect the homepage and the most relevant primary journey. Prefer a visual browser review; use page text/HTML only as a fallback. Capture a current-state screenshot only when permitted and available.
2. Record observable evidence before writing recommendations. Assess:
   - first-screen message, brand distinction, proof, and next action;
   - navigation, information hierarchy, typography, grid, spacing, contrast, visual-overlay text, cards, and CTAs;
   - portfolio/project pages as editorial case studies rather than galleries;
   - service pages as answers to “Are they right for my project?”;
   - the path from service or project interest to an appropriate project conversation.
3. Select three to five connected findings. For each, write: **finding → why it matters → recommended direction**. Avoid generic lists of best practices.
4. Describe the future experience as a product system: homepage, portfolio/case-study pattern, service pattern, and contextual contact path.
5. Design three concrete visual concept sections after the findings: a hero/banner, a portfolio or case-study module, and a footer/contact module. Build these as responsive HTML/CSS components within the audit—not as prose descriptions. Use a real project image only when its use is approved and its details are verified. Otherwise, create an editorial typographic wireframe with neutral image blocks; do not fabricate project names, locations, dates, clients, or results.
6. Make each concept visibly resolve a specific finding. Include a short caption and two to four “solves” labels. On a desktop-capable environment, render and inspect the concepts at desktop and mobile widths before delivery. If an image-generation tool is available and the user asks for bespoke imagery, use it only to create an explicitly illustrative visual asset; never present it as a photographed client project.
7. Add a short technical-foundation note only after the experience recommendations. Mention responsive delivery, performance, semantic structure, media handling, redirects, technical SEO, and GEO as enablers. Do not provide implementation instructions, code, exhaustive specifications, or performance promises.
8. Produce a self-contained HTML audit using `references/audit-template.html`. Replace every placeholder; remove any section that cannot be supported by observed evidence. Save it to a user-approved output directory, or to `./outputs/<client-slug>-digital-portfolio-snapshot.html` if none is specified.

## Required narrative and section order

Use this order. Keep the audit selective: it is an opportunity snapshot, not a comprehensive technical report.

1. **Hero / audit premise** — one strong sentence about turning the studio’s work into a decisive digital portfolio experience, plus a brief audit purpose.
2. **Current experience** — one current-site image, if available, and two or three factual observations.
3. **Five core UX/UI findings** — prioritise hero, UI system, portfolio/case-study system, services, and conversion path. Include a recommended direction for each.
4. **Hero: Do / Don’t** — recommend an authentic, project-led first screen; reject generic landing-page patterns.
5. **UI system: Do / Don’t** — define consistent navigation, typography, spacing, grid, image treatment, contrast, cards, and CTAs. Describe template-like or “vibecoded” signals constructively as inconsistency, decorative excess, or weak content hierarchy—not as a criticism of a person.
6. **Case-study flow** — use this sequence when project information can support it:

   `Project cover → context / client need → scope and role → design approach → selected decisions / material / spatial logic → project result → related expertise → project conversation CTA`

   If a project lacks any information, label it as content to validate; never fill the gap with plausible fiction.
7. **Service page and user journey** — show the route:

   `Service → relevant projects → working approach → project conversation`

8. **Visual concept sections** — include responsive, designed examples of: (a) hero/banner, (b) selected-project or case-study module, and (c) footer/contact. Each must use the chosen visual system and context-specific CTA language.
9. **Technical foundation** — keep it brief and explicitly supportive.
10. **Three-phase framework** — UX & information architecture; UI system & responsive prototype; build, migration, technical foundation & launch.

## Tone and content rules

- Write in Turkish unless asked otherwise. Be calm, specific, premium, and simple enough for a non-technical studio owner.
- Use an editorial, product-design lens. SEO/GEO must never appear as the headline promise or a magic-growth claim.
- Lead with the opportunity, then the evidence. Say “the digital expression does not yet reflect the quality of the work,” not “the site is bad.”
- Keep headings and CTA labels specific to the audience and project context. Prefer “Benzer ölçekte bir workplace projesini konuşalım” over generic “İletişime geçin”.
- Do not show a standalone SEO/AI visibility table unless the user explicitly requests one. If requested, label it a supporting foundation and use opportunity language only.
- Mark mockups as illustrative. Use verified project imagery only; when imagery is unavailable, use a typographic wireframe rather than fabricated project details.
- Design visual concepts as composition, hierarchy, and interaction examples—not a pile of cards or a generic landing-page collage. A concept must show its intended responsive hierarchy, empty states where needed, and one clear action.

## Visual quality bar

Adapt the visual direction to the prospect’s actual character; do not simply recolor a fixed template. Use a limited palette, deliberate typography roles, clear whitespace, a restrained grid, and one primary interaction per view. Avoid carousel heroes, excess rounded cards, ornamental badges, arbitrary animation, low-contrast overlay copy, and repeated generic buttons.

## Delivery checklist

- Verify every claim is observed or clearly marked as a recommendation.
- Verify the audit can be read without technical knowledge.
- Verify technical content occupies less space than product, UX, and portfolio content.
- Verify the HTML has no unresolved placeholders, broken local paths, or unescaped external text.
- State the output file path and a one-sentence summary when handing it over.
