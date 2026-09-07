---
name: website-lead-audit
description: Create a premium, evidence-led pre-sales digital experience opportunity snapshot for a prospect website. Use when Studio V1BE needs to review a lead's current digital experience before redesign or development outreach, especially after requests such as "free audit", "on inceleme", "opportunity snapshot", "bu siteyi incele", or "bu lead icin audit hazirla". Adapt the audit to the prospect's sector, business model, user decision journey, and strongest opportunities. Focus on UX/UI, brand perception, trust, information architecture, responsive experience, content and conversion paths; treat frontend quality, performance, technical SEO, and GEO as supporting foundations unless evidence makes one of them materially important.
---

# Digital Experience Opportunity Snapshot

Create a concise, evidence-led pre-sales audit for Studio V1BE.

The output must make the prospect feel understood, not diagnosed. Present the proposed new experience as a stronger digital expression of the organisation's existing value, expertise, product, service, work, or brand - not as a rescue of a bad website.

The audit must be specific to the prospect. Do not force every organisation into the same website model, customer journey, section structure, or visual direction.

## Methodology dependency

When the current project provides `freelance-lead-dijital-audit-ana-prompt.md`, read it before beginning the audit and treat it as the methodological source of truth.

This skill is the execution and presentation layer for that methodology. Do not replace it with a narrower portfolio, agency, SaaS, healthcare, local-business, or other sector-specific framework.

If the methodology file is unavailable, follow the principles in this skill while preserving the same evidence-first and opportunity-led approach.

## Inputs and boundaries

Require a prospect website URL.

Derive the organisation name, sector, offer, location, audience, and likely primary digital goals from verified public evidence when possible. Use any supplied manual observations, business context, technical findings, approved source material, or design references as additional inputs.

Treat supplied manual observations and design references as hypotheses or inputs to evaluate, not as automatically verified conclusions.

Do not invent:

- client names
- project or product facts
- dates
- awards
- credentials
- metrics
- outcomes
- scope
- process details
- rankings
- traffic
- conversion gains
- reviews
- partnerships
- treatment/provider relationships
- product capabilities

If a relevant fact cannot be verified from the provided site or approved source material, omit it or frame it as information to validate in a later phase.

Use only material that is safe to quote or transform.

Escape all external text before inserting it into HTML.

Do not hotlink third-party images in the delivered file unless explicitly authorized. Prefer local captures, approved assets, or stable approved URLs.

## Audit workflow

1. Understand the organisation before judging the interface.

   Inspect the homepage and enough relevant pages to understand:

   - what the organisation offers;
   - who the likely visitor or customer is;
   - what questions or uncertainties influence their decision;
   - what creates trust;
   - what evidence or proof already exists;
   - what primary next action the website appears to support.

   Derive a sector-appropriate decision journey. Do not assume that every site follows a portfolio, service, case-study, ecommerce, appointment, demo, or lead-generation model.

2. Inspect the current experience.

   Prefer visual browser review and inspect both desktop and mobile when possible.

   Review only the areas relevant to the actual organisation, including where appropriate:

   - first-screen message and positioning;
   - brand distinction and perceived quality;
   - navigation and information hierarchy;
   - typography, grid, spacing, contrast, imagery, cards, and CTA hierarchy;
   - responsive prioritisation;
   - service, product, treatment, project, portfolio, case-study, location, team, expertise, pricing, contact, booking, signup, demo, or other decision-critical pages;
   - trust and proof signals;
   - content relationships and discoverability;
   - the path from initial interest to the most appropriate next action.

3. Record evidence before recommendations.

   Separate:

   - directly observed / verified evidence;
   - reasonable inference;
   - areas requiring additional technical verification.

   Capture current-state screenshots where useful and permitted.

   Do not create findings merely to fill categories.

4. Inspect the experience holistically before prioritising.

   Consider, as relevant:

   - UX/UI
   - brand and trust
   - user/customer decision journey
   - conversion and next-action architecture
   - mobile/responsive behaviour
   - content and information architecture
   - frontend/performance signals
   - basic technical visibility, SEO, and GEO foundations

   These are investigation lenses, not required output categories.

5. Select the three to five strongest connected opportunities.

   Prioritise what matters most to this specific organisation and audience.

   For each opportunity establish:

   **Evidence → Finding → Why it matters → Recommended direction**

   Avoid generic best-practice lists.

   Preserve positive findings and existing strengths where they matter to the proposed direction.

6. Define the future experience as a system.

   Based on the findings, identify the page patterns, content relationships, interface behaviours, or decision moments that the future website actually needs.

   Do not automatically prescribe homepage + service + case study + contact.

   Examples of possible systems include, but are not limited to:

   - treatment → expertise → trust → consultation;
   - project → context → expertise → project conversation;
   - problem → capability → proof → fit → contact;
   - problem → product understanding → value → proof → demo/signup;
   - product discovery → evaluation → trust → purchase;
   - location/service need → evidence → availability → contact.

   Use the structure that best fits the prospect.

7. Determine the design principles before designing concepts.

   Translate the strongest findings into a small set of design principles.

   When design references are provided, evaluate them as design hypotheses.

   Extract relevant principles such as:

   - typography
   - composition
   - visual rhythm
   - photography treatment
   - navigation
   - interaction
   - density
   - whitespace
   - information hierarchy

   Do not copy a reference site.

   Reject reference patterns that conflict with the prospect's real content, business model, audience, credibility requirements, or decision journey.

   If no design references are provided and inspiration research is available, research only after the audit thesis and design needs are understood. Search for patterns that solve the identified design problem rather than simply collecting websites from the same sector.

8. Create one to three high-fidelity visual concepts.

   Each concept must visibly resolve at least one important finding.

   Use the chain:

   **Evidence → Finding → Opportunity → Design Principle → High-fidelity Concept**

   Choose the concept type according to the audit.

   Possible examples include:

   - homepage hero or first-screen experience
   - product/service/treatment section
   - project/case-study experience
   - portfolio or discovery experience
   - expertise/team module
   - trust/proof section
   - pricing or comparison experience
   - booking/contact/demo/signup flow
   - location/directions experience
   - another prospect-specific interface fragment

   Do not produce extra concepts merely to reach a fixed number.

   One excellent concept is better than three weak ones.

   Build concepts as real responsive HTML/CSS components within the audit, not as prose descriptions.

   A high-fidelity concept must resemble a section or page fragment from the prospect's possible future website.

   It must not be presented merely as:

   - a wireframe
   - an audit card
   - a box-and-arrow diagram
   - a moodboard
   - a recommendation list
   - a textual layout description

   Use verified or approved content and imagery whenever available.

   Never fabricate project names, clients, results, credentials, reviews, locations, medical relationships, product capabilities, or other factual proof.

   If suitable imagery is unavailable, use an intentionally neutral visual treatment without inventing factual content.

   Clearly distinguish current-state evidence from proposed design.

   Label mockups as illustrative where needed.

9. Validate the concepts.

   On a desktop-capable environment, render and inspect each concept at desktop and mobile widths before delivery.

   Verify:

   - hierarchy survives responsive changes;
   - primary action remains clear;
   - layout does not collapse into a generic mobile stack without prioritisation;
   - external assets load correctly;
   - the concept remains visibly connected to its original finding.

   If an image-generation tool is available and bespoke imagery is explicitly requested, use it only for clearly illustrative visual assets. Never present generated imagery as a photographed client project, real facility, real employee, real product, or documented outcome.

10. Add the technical foundation only after the experience recommendations.

   Keep this section concise and supportive.

   Where relevant, mention:

   - responsive frontend delivery
   - component consistency
   - performance and asset handling
   - semantic structure
   - content relationships
   - forms and measurement
   - redirects/migration
   - technical SEO
   - structured data
   - GEO / AI-readable content foundations

   Do not provide implementation instructions, exhaustive specifications, or performance/ranking promises.

11. Produce the final audit.

   Use `references/audit-template.html`.

   Replace every placeholder.

   Remove optional sections that cannot be supported by evidence rather than filling them with generic copy.

   The final HTML must be self-contained and prospect-specific.

   Save it to a user-approved output directory, or to:

   `./outputs/<client-slug>-digital-experience-snapshot.html`

   if none is specified.

## Required narrative architecture

Keep the audit selective. It is an opportunity snapshot, not a comprehensive technical report.

Use the following narrative spine while allowing the middle content to adapt to the prospect:

1. **Audit premise**
   - one strong prospect-specific thesis;
   - brief purpose and scope.

2. **Current experience**
   - representative current-state evidence where available;
   - two or three important factual observations.

3. **Existing value**
   - identify what already works or what real-world value, expertise, content, proof, product quality, service quality, or brand equity should be preserved and better expressed.

4. **Three to five priority opportunities**
   - select the strongest opportunities across whichever lenses are actually relevant;
   - do not force hero, UI system, case study, services, SEO, or any other predetermined category.

5. **Decision journey**
   - show the relevant current and proposed journey;
   - use sector-appropriate language and stages.

6. **Selected design direction**
   - define the visual/interaction direction that best answers the audit;
   - explain the key principles briefly;
   - where references were used, explain what principles were adapted rather than copied.

7. **High-fidelity visual concepts**
   - include one to three responsive concepts selected according to the findings;
   - make each concept traceable to at least one opportunity;
   - show real design composition, not recommendation cards.

8. **Technical foundation**
   - keep it brief;
   - position frontend quality, performance, technical SEO, semantic structure, structured data, and GEO as foundations supporting the proposed experience.

9. **Three-phase framework**
   - strategy / UX / information architecture;
   - UI system / responsive experience / prototype;
   - build / migration / technical foundation / QA / launch.

## Tone and content rules

Write in Turkish unless asked otherwise.

Be calm, specific, premium, and understandable to a non-technical decision maker.

Use a product-design and digital-experience lens.

Do not assume the reader is a designer, developer, marketer, architect, healthcare professional, SaaS founder, or ecommerce operator. Adapt terminology to the actual prospect.

Lead with the opportunity, then the evidence.

Prefer language such as:

"Markanin mevcut degeri dijital deneyimde daha guclu ve yonlendirici bicimde ifade edilebilir."

over:

"Site kotu."

CTA language must follow the real user intent and business context.

Avoid generic CTA wording when a more contextual action is supported.

Do not show a standalone SEO/AI visibility table unless the evidence makes it materially relevant or the user explicitly requests it.

SEO/GEO must never become a magic-growth promise.

Mark mockups as illustrative where needed.

Use verified imagery and content only.

Design visual concepts as composition, hierarchy, interaction, and content examples, not as a pile of cards or generic landing-page collages.

## Visual quality bar

Adapt the visual direction to the prospect's actual character.

Do not simply recolor a fixed template.

Avoid assuming that every sector needs its conventional visual stereotype.

For example, do not automatically use:

- blue healthcare templates for clinics;
- black editorial grids for every architecture studio;
- gradient-heavy SaaS interfaces for technology companies;
- card-heavy dashboards for every B2B product.

Use references as principles, not skins.

Prefer:

- deliberate typography roles;
- meaningful whitespace;
- clear visual rhythm;
- content-led hierarchy;
- appropriate imagery;
- restrained interaction;
- one clear primary action per view;
- composition that reflects the organisation's actual identity.

Avoid:

- excess rounded cards;
- ornamental badges;
- arbitrary animation;
- low-contrast overlay copy;
- repeated generic buttons;
- unsupported trust widgets;
- decorative complexity without decision value.

## Delivery checklist

Before delivery verify:

- every factual claim is observed, verified, or clearly marked as inference / recommendation;
- the audit can be understood without technical knowledge;
- the audit is not dominated by one specialist lens unless the evidence genuinely makes that the main opportunity;
- the selected opportunities reflect the prospect's actual business and decision journey;
- positive existing value is acknowledged where relevant;
- each design concept is traceable to a specific finding or opportunity;
- concepts are genuine high-fidelity section/page fragments rather than audit cards or wireframes;
- the client can see not only what should improve, but how Studio V1BE might design it better;
- the concepts remain prospect-specific rather than generic sector templates;
- technical content remains a supporting foundation unless strong evidence justifies greater prominence;
- the HTML has no unresolved placeholders, broken local paths, or unescaped external text;
- desktop and mobile concept rendering has been inspected;
- the final output contains no fabricated project, client, review, metric, credential, medical, product, or business claims.

State the output file path and a one-sentence summary when handing it over.
