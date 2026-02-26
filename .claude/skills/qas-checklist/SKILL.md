---
name: QAS Checklist (Funnel Builder)
version: 1.0.0
description: Consolidated validation criteria for the Quality Reviewer agent. Extracts only the quality checks, structural requirements, and compliance rules from the 5 domain skills. This is the ONLY skill file the QAS needs to read.
---

# QAS Checklist -- Funnel Builder

This file contains everything you need to validate a marketing funnel build. You do NOT need to read the individual domain skill files (copywriting, email-sequence, ad-copy, page-cro, landing-page-html). All validation criteria are consolidated here.

## Reading Strategy (CRITICAL)

Read output files in this priority order to manage your turn budget:
1. **Shipped files first**: `site/index.html`, `site/thank-you.html`, `deliverables.html` (what the client sees)
2. **Copy files second**: `copy/*.md` (the content that drives conversion)
3. **Design brief third**: `design/visual-brief.md` (check HTML matches the brief)
4. **Sales files**: `sales/cover-letter.md`
5. **Strategy for reference**: `strategy/funnel-plan.md`, `research/business-brief.md`

Use Grep before deep reading:
- `Grep for "{{" in site/` -- catches placeholder values in HTML
- `Grep for "PLACEHOLDER" in site/` -- catches marked placeholders
- `Grep for "{{" in deliverables.html` -- catches placeholder values

---

## Copy Quality Checks

### Headline Quality
A strong headline must:
- Use a proven formula (result-based, problem-based, curiosity, social proof, or direct offer)
- Be specific to the client's business (not generic like "Welcome" or "Grow Your Business")
- Pass the "so what" test -- a stranger couldn't shrug at it
- Communicate core benefit within 5 seconds

**Red flags**: Generic phrasing, feature-focused instead of benefit-focused, could apply to any business

### Landing Page Copy Structure
Required flow: Problem > Solution > Proof > CTA
- [ ] Headline uses a proven formula
- [ ] Subheadline adds specificity or qualifies the audience
- [ ] Problem section shows understanding of pain
- [ ] Solution section presents offer as the answer
- [ ] Social proof section included (real or clearly marked placeholder)
- [ ] FAQ addresses real objections (not softball questions)
- [ ] Single clear CTA (not competing CTAs)
- [ ] Meta title and description present and within character limits
- [ ] Written in the client's voice (per business brief voice profile)

### CTA Quality
- Strong: "Get My Free Checklist", "Start My Trial", "Download the Guide"
- Weak: "Submit", "Click Here", "Learn More", "Contact Us"
- Formula: [Action Verb] + [What They Get]
- One primary CTA per page, repeated in hero and final section

---

## Email Sequence Checks

- [ ] 5 emails, each with distinct purpose (deliver, quick win, story, proof, offer)
- [ ] Subject lines 40-60 characters, proven patterns
- [ ] Preview text 90-140 characters, does NOT repeat subject line
- [ ] One CTA per email
- [ ] Sequence builds logically (deliver > value > story > proof > offer)
- [ ] Tied to the specific lead magnet (not generic)
- [ ] Send timing specified (Day 0, 1, 3, 5, 7)

### Email Length Targets
- Email 1 (Deliver): 100-200 words
- Email 2 (Quick Win): 150-300 words
- Email 3 (Story): 300-500 words
- Email 4 (Proof): 200-400 words
- Email 5 (Offer): 300-500 words

---

## Ad Copy Checks

### Structure (3 variants required)
- Variant 1: Pain-Point angle
- Variant 2: Benefit angle
- Variant 3: Social Proof angle

### Character Limits (CRITICAL -- count carefully)

| Component | Visible Limit | Max |
|-----------|--------------|-----|
| Primary text | 125 chars before truncation | 500+ chars |
| Headline | 40 chars | 255 chars |
| Description | 30 chars | 255 chars |

- [ ] Primary text hooks land within first 125 characters
- [ ] Headlines at or under 40 characters
- [ ] Descriptions at or under 30 characters
- [ ] Each variant has a targeting suggestion block

### Compliance (Must Pass)
- [ ] No misleading claims or guaranteed outcomes
- [ ] No income/earnings promises without disclaimers
- [ ] No before/after language implying guaranteed results
- [ ] No personal attribute targeting ("Are you overweight?")
- [ ] No fake urgency (countdown timers, "only 3 spots left" unless real)
- [ ] No deceptive formatting (fake UI, fake play buttons)
- [ ] All claims supportable by actual results or industry benchmarks
- [ ] If no real testimonials exist, hypothetical framing used ("Our clients typically...")
- [ ] Landing page matches ad's promise

---

## Landing Page HTML Checks
Note: HTML design quality (layout, brief adherence, responsiveness, typography, conversion patterns) is handled by the Design Reviewer in Phase 5.7. The checks below focus on content correctness in the HTML, not visual design. However, if you notice egregious visual issues that the Design Reviewer missed, flag them.

### Technical Requirements
- [ ] Single self-contained HTML file (no external CSS/JS beyond Tailwind CDN + Google Fonts)
- [ ] Max 2 Google Font families loaded
- [ ] No JavaScript beyond Tailwind config block
- [ ] CSS animations only (no JS animation libraries)
- [ ] `scroll-behavior: smooth` on `<html>`
- [ ] Form `id="signup"` for anchor linking

### Design Brief Adherence
- [ ] Color palette matches visual design brief (check CSS custom properties against brief's palette)
- [ ] Google Fonts loaded (correct `<link>` tags matching brief's typography spec)
- [ ] Typography matches brief (font families, sizes, weights)
- [ ] Section ordering matches brief's section-by-section direction
- [ ] Layout treatments match brief (split layouts, grids, asymmetric elements)
- [ ] Decorative elements present (gradients, shadows, shapes, dividers as specified)
- [ ] CSS animations present (`@keyframes`, transitions, hover effects as specified)
- [ ] `prefers-reduced-motion` media query wraps animations

### Branding (CRITICAL -- Two Brands in Play)
**Client brand** on site pages (index.html, thank-you.html):
- [ ] CLIENT colors, fonts, and voice -- NOT agency branding
- [ ] No agency attribution visible (no "Prepared by [agency]", no agency footer)
- [ ] Footer references client's business

**Member/agency brand** on deliverables.html ONLY:
- [ ] Agency header, footer, and colors from member-profile.md
- [ ] "Prepared by [member]" header

### Content Quality
- [ ] All copy sections present and correctly placed
- [ ] No remaining `{{PLACEHOLDER}}` values or `{{` markers
- [ ] Form action URL set or clearly documented with HTML comment
- [ ] Thank-you page link present
- [ ] Built from scratch (NOT old template structure)
- [ ] Responsive classes present (md: and lg: breakpoints)
- [ ] Valid HTML structure (proper nesting, closing tags)
- [ ] Semantic HTML (section, h1-h3 hierarchy, single h1)

### Thank-You Page
- [ ] All placeholders replaced
- [ ] Lead magnet download link present (or text fallback)
- [ ] Visual style consistent with landing page
- [ ] Design brief's "Thank-You Page Direction" followed
- [ ] Client branding only

### Deliverables HTML
- [ ] Contains all 5 copy deliverables
- [ ] Print styles present (@media print)
- [ ] Page breaks between sections
- [ ] MEMBER/AGENCY branding applied
- [ ] Clean formatting, valid HTML

---

## CRO Quick Checks

- [ ] 5-second test: headline communicates core benefit immediately
- [ ] Single CTA (no competing actions, no navigation links)
- [ ] Social proof before final signup form
- [ ] FAQ before final CTA
- [ ] Form asks only for name + email (minimum fields)
- [ ] Mobile responsive (stack on mobile, expand on desktop)
- [ ] Whitespace generous (py-16 minimum per section)

---

## Cover Letter Checks

- [ ] Written from member's perspective (first person, "I noticed...", "I built...")
- [ ] References specific prospect business details from the business brief
- [ ] Mentions specific gaps/opportunities found in research
- [ ] Includes landing page URL or clear `[LANDING_PAGE_URL]` placeholder
- [ ] Lists the deliverables package that was built
- [ ] Soft CTA with member contact info (name/email from member profile)
- [ ] 150-250 words, no pricing
- [ ] 3 subject line options provided (proof hook, gap hook, curiosity hook)
- [ ] Focuses on single key gap/opportunity (not a summary of everything)
- [ ] No corporate filler phrases ("I hope this finds you well")
- [ ] Tone matches member's niche
- [ ] Standalone file (not duplicated inside deliverables.html)

---

## Cross-Deliverable Consistency

- [ ] Voice consistent across all pieces (same tone, vocabulary, reading level)
- [ ] Offer description matches everywhere (same product/service name and framing)
- [ ] CTA language aligned (consistent terminology)
- [ ] Lead magnet referenced correctly in landing page, thank-you page, email 1, and ads
- [ ] Client business name spelled consistently
- [ ] No contradictions between pieces (pricing, promises)

---

## Design Quality

- [ ] Visually distinct from a generic template (not just centered text on solid backgrounds)
- [ ] Design choices tied to client's brand and industry
- [ ] Visual design brief fully adhered to (palette, typography, layouts, decorative elements)
- [ ] Color palette cohesive (colors work together, sufficient contrast)
- [ ] Clear visual hierarchy (headline > subheadline > body text > supporting text)
- [ ] Page looks credible as professionally designed for this client's industry

---

## Common Failure Patterns (Grep for These)

| Pattern | What It Means | How to Check |
|---------|--------------|--------------|
| `{{` in HTML files | Unreplaced placeholder | `Grep for "{{" in site/` and `deliverables.html` |
| `[PLACEHOLDER]` in HTML | Marked placeholder not replaced | `Grep for "PLACEHOLDER" in site/` |
| Agency branding on site pages | Wrong brand on client-facing pages | Check index.html footer, headers |
| Template structure evidence | Not built from scratch | Look for generic section IDs, template comments |
| Generic headlines | "Welcome" or "Grow Your Business" | Check h1 content in index.html |

---

## Severity Levels

- **CRITICAL**: Must fix. Broken HTML, compliance violations, missing required sections, placeholder values in deployed files, wrong branding on client pages.
- **IMPORTANT**: Should fix. Generic copy, voice inconsistency, weak headlines, missing trust signals, design brief deviations.

Do NOT flag minor stylistic preferences. Focus on the top 5-10 most impactful issues.
