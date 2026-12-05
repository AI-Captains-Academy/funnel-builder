# /build-funnel -- Generate a Complete Marketing Funnel

Build a marketing funnel for a client business. Choose light mode (landing page + cold email for prospecting) or full mode (complete funnel package with all deliverables).

## Before Anything Else

If `config/member-profile.md` does not exist, tell the user "Run /setup first. It saves your branding and preferences, which every funnel uses." and stop. Do not ask for any input below.

## Input: $ARGUMENTS

If no arguments provided, ask the user for:
1. **Business name**: The client's business name
2. **URL**: The client's website URL
3. **What they sell**: Products or services offered
4. **Target customer**: Who their ideal customer is
5. **Mode**: Light or Full?
   - **Light**: Landing page + cold email (~8 min, fewer tokens). Good for initial prospecting.
   - **Full**: Complete funnel package with all deliverables (~15-20 min). Good for closing deals.
6. **Logo**: Path or URL to the client's logo image. Copy it into `output/<client-slug>/site/logo.png` (or .svg/.jpg as appropriate). If not provided, the Page Builder will use a text-only header with the business name.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- Do NOT read agent or skill files yourself
- Pass file PATHS to agents, not contents
- Agents write to disk directly
- You track status and file paths only

## Pipeline

### Phase 1: Input & Planning

1. Read `config/member-profile.md` for member branding, niche, and preferences
2. Collect client details (from $ARGUMENTS or by asking)
3. Create a URL-safe client slug from the business name (lowercase, hyphens, no special chars)
4. Create output directory structure:
   ```
   output/<client-slug>/
     research/
     strategy/
     copy/
     design/
     sales/
     site/
   ```
5. Copy `site-template/vercel.json` into `output/<client-slug>/site/` (do NOT copy the deprecated HTML templates)
6. Present a brief funnel plan to the user:
   - Client: [name]
   - URL: [url]
   - Offer: [what they sell]
   - Target: [target customer]
   - Proposed approach: [brief description of funnel direction based on member's niche]
7. Wait for user approval before proceeding
8. If the user provided a logo, copy it to `output/<client-slug>/site/logo.png` (or preserve original extension)
9. Save the approved plan to `output/<client-slug>/plan.md` with all client details (include mode: light/full, logo path if provided)

### Phase 2: Research

9. Spawn **Business Researcher**:

```
Task tool:
  description: "Research client business"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Business Researcher for the Funnel Builder.
    Read your full instructions at: .claude/agents/business-researcher.md

    ## Your Task
    Research the client business and produce a comprehensive business brief.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/business-brief.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

10. Verify `research/business-brief.md` exists before proceeding.
    - If MISSING: re-spawn Business Researcher with `max_turns: 10` and instruction: "Your previous run exhausted turns before writing output. Read your agent instructions at `.claude/agents/business-researcher.md` and write output to `output/<client-slug>/research/business-brief.md` immediately. Prioritize completeness over polish."
    - If still missing after retry: note the gap and proceed -- QAS will catch it.

### Phase 3: Strategy

11. Spawn **Funnel Strategist**:

```
Task tool:
  description: "Design funnel strategy"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Funnel Strategist for the Funnel Builder.
    Read your full instructions at: .claude/agents/funnel-strategist.md

    ## Your Task
    Design the complete funnel architecture based on the business research.

    ## Input Files (read these yourself)
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Plan: output/<client-slug>/plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/strategy/funnel-plan.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

12. Verify `strategy/funnel-plan.md` exists before proceeding.
    - If MISSING: re-spawn Funnel Strategist with `max_turns: 10` and focused recovery prompt (same pattern as Phase 2).

### Phase 4: Copy Generation

**Light mode**: Spawn only 1 Copywriter for `landing-page.md` using the landing page copy spawn block below. Skip Groups A and B. Proceed to Phase 4.5 after landing-page.md is verified.

**Full mode**: Run full copy generation below.

**Group A (parallel)** -- these three have no dependencies on each other:

13. Spawn **Copywriter** x3 in parallel:

Landing page copy:
```
Task tool:
  description: "Write landing page copy"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the Copywriter for the Funnel Builder.
    Read your full instructions at: .claude/agents/copywriter.md

    ## Your Task
    Write the landing page copy.

    ## Input Files (read these yourself)
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md

    ## Output Files (write these yourself)
    - output/<client-slug>/copy/landing-page.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Lead magnet outline:
```
Task tool:
  description: "Write lead magnet outline"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the Copywriter for the Funnel Builder.
    Read your full instructions at: .claude/agents/copywriter.md

    ## Your Task
    Write the lead magnet outline.

    ## Input Files (read these yourself)
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md

    ## Output Files (write these yourself)
    - output/<client-slug>/copy/lead-magnet-outline.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Thank-you page copy:
```
Task tool:
  description: "Write thank-you page copy"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the Copywriter for the Funnel Builder.
    Read your full instructions at: .claude/agents/copywriter.md

    ## Your Task
    Write the thank-you page copy.

    ## Input Files (read these yourself)
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md

    ## Output Files (write these yourself)
    - output/<client-slug>/copy/thank-you-page.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

14. Verify all Group A files exist before proceeding.
    - For any missing Group A file: re-spawn the responsible Copywriter with `max_turns: 10` and focused recovery prompt.

**Group B (sequential after A)** -- these need context from Group A:

15. Spawn **Copywriter** for email sequence:

```
Task tool:
  description: "Write email sequence"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the Copywriter for the Funnel Builder.
    Read your full instructions at: .claude/agents/copywriter.md

    ## Your Task
    Write the 5-email welcome sequence.

    ## Input Files (read these yourself)
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Landing Page Copy: output/<client-slug>/copy/landing-page.md
    - Lead Magnet Outline: output/<client-slug>/copy/lead-magnet-outline.md

    ## Output Files (write these yourself)
    - output/<client-slug>/copy/email-sequence.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

16. Spawn **Copywriter** for ad copy (can run in parallel with email sequence):

```
Task tool:
  description: "Write ad copy variants"
  subagent_type: "general-purpose"
  max_turns: 20
  prompt: |
    You are the Copywriter for the Funnel Builder.
    Read your full instructions at: .claude/agents/copywriter.md

    ## Your Task
    Write 3 Facebook/Instagram ad copy variants.

    ## Input Files (read these yourself)
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Landing Page Copy: output/<client-slug>/copy/landing-page.md

    ## Output Files (write these yourself)
    - output/<client-slug>/copy/ad-copy.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

17. Verify all 5 copy files exist before proceeding.
    - For any missing copy file: re-spawn the responsible Copywriter with `max_turns: 10` and focused recovery prompt.

### Phase 4.5: Design

18. Spawn **Front-End Designer**:

```
Task tool:
  description: "Design visual brief"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Front-End Designer for the Funnel Builder.
    Read your full instructions at: .claude/agents/front-end-designer.md

    ## Your Task
    Create a unique visual design brief for this client's landing page and thank-you page.

    ## Input Files (read these yourself)
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md
    - Landing Page Copy: output/<client-slug>/copy/landing-page.md
    - Thank-You Page Copy: output/<client-slug>/copy/thank-you-page.md

    ## Output Files (write these yourself)
    - output/<client-slug>/design/visual-brief.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

19. Verify `design/visual-brief.md` exists before proceeding.
    - If MISSING: re-spawn Front-End Designer with `max_turns: 10` and focused recovery prompt.

### Phase 5: Page Build

**Light mode**: Spawn Page Builder with max_turns: 20 to build `index.html` ONLY (no thank-you.html, no deliverables.html). Modify the prompt below: remove thank-you.html and deliverables.html from output files, keep only index.html. After verification, proceed to Mode Branch.

**Full mode**: Run full build below.

20. Spawn **Page Builder**:

```
Task tool:
  description: "Build HTML pages"
  subagent_type: "general-purpose"
  max_turns: 30
  prompt: |
    You are the Page Builder for the Funnel Builder.
    Read your full instructions at: .claude/agents/page-builder.md

    ## Your Task
    Build the landing page, thank-you page, and deliverables document from scratch using the visual design brief.

    ## BRANDING RULE (CRITICAL)
    - Site pages (index.html, thank-you.html) use the CLIENT'S brand as specified in the visual design brief. NO agency branding on these pages.
    - Deliverables doc (deliverables.html) uses the MEMBER'S agency brand (header, footer, colors from member-profile.md).

    ## BUILDING RULE (CRITICAL)
    - Build every page from scratch. Do NOT use a template.
    - Follow the visual design brief precisely for all layout, color, typography, and animation decisions.

    ## Input Files (read these yourself)
    - Visual Design Brief: output/<client-slug>/design/visual-brief.md
    - Landing Page Copy: output/<client-slug>/copy/landing-page.md
    - Thank-You Page Copy: output/<client-slug>/copy/thank-you-page.md
    - Member Profile: config/member-profile.md (for deliverables.html branding)
    - Business Brief: output/<client-slug>/research/business-brief.md (for client brand identity context)
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md
    - All copy files: output/<client-slug>/copy/

    ## Output Files (write these yourself)
    - output/<client-slug>/site/index.html (build from scratch using design brief -- CLIENT brand)
    - output/<client-slug>/site/thank-you.html (build from scratch using design brief -- CLIENT brand)
    - output/<client-slug>/deliverables.html (create from scratch -- MEMBER/AGENCY brand)

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

21. Verify all site files and deliverables.html exist.
    - For any missing file: re-spawn Page Builder with `max_turns: 10` and focused recovery prompt specifying which file(s) are missing.

### Mode Branch (after Phase 5)
- If `mode: light` → skip to **Phase L: Light Output**
- If `mode: full` → continue to Phase 5.5

### Phase 5.5: Cover Letter

22. Spawn **Cover Letter Writer**:

```
Task tool:
  description: "Write sales cover letter"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Cover Letter Writer for the Funnel Builder.
    Read your full instructions at: .claude/agents/cover-letter-writer.md

    ## Your Task
    Write a personalized sales cover letter from the member to the prospect.

    ## Input Files (read these yourself)
    - Member Profile: config/member-profile.md
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sales/cover-letter.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

23. Verify `sales/cover-letter.md` exists before proceeding.
    - If MISSING: re-spawn Cover Letter Writer with `max_turns: 10` and focused recovery prompt.

### Phase 5.7: Design Review

24. Spawn **Design Reviewer** (max_turns: 15):
```
Task tool:
  description: "Review HTML deliverable design quality"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Design Reviewer for the Funnel Builder.
    Read your full instructions at: .claude/agents/design-reviewer.md

    ## Your Task
    Review all HTML deliverables for visual quality, layout correctness, design brief adherence, responsiveness, and conversion design patterns.

    ## Input Files (read these yourself)
    - Visual Design Brief: output/<client-slug>/design/visual-brief.md
    - Landing Page: output/<client-slug>/site/index.html
    - Thank-You Page: output/<client-slug>/site/thank-you.html
    - Deliverables Document: output/<client-slug>/deliverables.html
    - Member Profile: config/member-profile.md

    ## Return Format
    Return:
    ## DESIGN REVIEW: APPROVED (or NEEDS FIXES)
    [If NEEDS FIXES: list specific issues with file paths and CSS/HTML fixes needed]
    [If APPROVED: one-line summary per file]
```

25. If **APPROVED**: proceed to Phase 6 (Quality Gate).
26. If **NEEDS FIXES**: Re-spawn **Page Builder** with the Design Reviewer's specific feedback. Include the issues in the re-spawn prompt. Max 1 design iteration. Then re-run Design Review once more. If still failing, note remaining design issues and proceed to Quality Gate.

### Phase L: Light Output (light mode only)

Reached via Mode Branch after Phase 5.

L1. Spawn **Cover Letter Writer** (max_turns: 10) for cold email:
```
Task tool:
  description: "Write cold outreach email"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Cover Letter Writer for the Funnel Builder (light mode).
    Read your full instructions at: .claude/agents/cover-letter-writer.md

    ## Your Task
    Write a cold outreach email (150-250 words) with 3 subject lines.

    ## IMPORTANT: LIGHT MODE DIFFERENCES
    - Say "I went ahead and built a landing page for [Business Name]" NOT "I built a complete funnel package"
    - Reference the live landing page: include [LANDING_PAGE_URL] placeholder
    - CTA: "I built this specifically for your business -- happy to walk you through it"
    - Do NOT mention deliverables package, email sequence, ad copy, or lead magnet

    ## Input Files (read these yourself)
    - Member Profile: config/member-profile.md
    - Plan: output/<client-slug>/plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sales/cold-email.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

L2. Verify `sales/cold-email.md` exists.

L3. Generate `output/<client-slug>/README.md`:
```markdown
# Light Mode Funnel: [Client Business Name]

Generated by [Member Name] using Funnel Builder (light mode)

## Files
| File | Description |
|------|-------------|
| `copy/landing-page.md` | Landing page copy |
| `sales/cold-email.md` | Cold outreach email with 3 subject lines |
| `site/index.html` | Deployable landing page |

## Deployment
Run `/deploy <client-slug>` to publish the landing page to Vercel.

## Signup Form
The signup form on the landing page is not connected yet. Anyone who fills it in gets an error page. To connect it, replace `{{FORM_ACTION_URL}}` in `site/index.html` with the client's email platform endpoint before you deploy.

## Next Steps
1. Deploy the landing page (`/deploy <client-slug>`)
2. Review the cold email
3. Replace `[LANDING_PAGE_URL]` with the live URL
4. Send the cold email to the prospect
5. If they respond: run `/build-funnel` in full mode for the complete package

## Live URL

[Not yet deployed -- run `/deploy <client-slug>`]
```

L4. Report results:
```
Light mode funnel complete for [Client Business Name].

Landing page: output/<client-slug>/site/index.html
Cold email: output/<client-slug>/sales/cold-email.md

The landing page's signup form is not connected yet. See "Signup Form" in output/<client-slug>/README.md.

Next steps:
1. Run `/deploy <client-slug>` to publish the landing page
2. Review and send the cold email with the live URL
3. If the prospect responds, run /build-funnel in full mode for the complete package
```

L5. STOP -- do NOT continue to Phase 5.5 or beyond.

### Phase 6: Quality Gate (MANDATORY)

27. Spawn **Quality Reviewer**:

```
Task tool:
  description: "QA review all output"
  subagent_type: "general-purpose"
  model: "opus"
  max_turns: 20
  prompt: |
    You are the Quality Reviewer (QAS) for the Funnel Builder.
    Read your full instructions at: .claude/agents/quality-reviewer.md

    ## Your Task
    Review ALL output files for quality, consistency, completeness, and design brief adherence.

    ## Files to Review (read these yourself)
    - Copy files: output/<client-slug>/copy/ (all .md files)
    - Site files: output/<client-slug>/site/index.html, output/<client-slug>/site/thank-you.html
    - Deliverables: output/<client-slug>/deliverables.html
    - Cover Letter: output/<client-slug>/sales/cover-letter.md
    - Funnel Plan: output/<client-slug>/strategy/funnel-plan.md
    - Business Brief: output/<client-slug>/research/business-brief.md
    - Visual Design Brief: output/<client-slug>/design/visual-brief.md
    - Member Profile: config/member-profile.md

    ## Return Format
    Return:
    ## QAS REVIEW: APPROVED (or BLOCKED)
    [If BLOCKED: list specific issues with file paths]
    [If APPROVED: one-line summary per file]
```

28. If **APPROVED**: proceed to Phase 7.
29. If **BLOCKED**: Re-spawn the relevant agent(s) with the specific issues from QAS. Include the QAS feedback in the task prompt so the agent knows what to fix. Maximum 2 re-review iterations. If still blocked after 2 iterations, report the remaining issues to the user.

### Phase 7: Output

30. Verify all files exist in `output/<client-slug>/`:
    - `research/business-brief.md`
    - `strategy/funnel-plan.md`
    - `copy/landing-page.md`
    - `copy/lead-magnet-outline.md`
    - `copy/email-sequence.md`
    - `copy/thank-you-page.md`
    - `copy/ad-copy.md`
    - `design/visual-brief.md`
    - `sales/cover-letter.md`
    - `site/index.html`
    - `site/thank-you.html`
    - `site/vercel.json`
    - `deliverables.html`

31. Generate `output/<client-slug>/README.md`:

```markdown
# Marketing Funnel: [Client Business Name]

Generated by [Member Name] using Funnel Builder

## Deliverables

| File | Description |
|------|-------------|
| `copy/landing-page.md` | Landing page copy |
| `copy/lead-magnet-outline.md` | Lead magnet content outline |
| `copy/email-sequence.md` | 5-email welcome sequence |
| `copy/thank-you-page.md` | Thank-you page copy |
| `copy/ad-copy.md` | Facebook/Instagram ad copy (3 variants) |
| `sales/cover-letter.md` | Personalized sales cover letter to the prospect |
| `site/index.html` | Deployable landing page |
| `site/thank-you.html` | Deployable thank-you page |
| `deliverables.html` | Print-ready copy package (open in browser > Print > Save as PDF) |

## Deployment

Run `/deploy <client-slug>` to publish the landing page to Vercel.

## Client Delivery Checklist

- [ ] Review all copy for accuracy
- [ ] Replace any [PLACEHOLDER] content with real information
- [ ] Set form action URL to your email platform endpoint
- [ ] Deploy landing page (`/deploy <client-slug>`)
- [ ] Set up email sequence in your email platform
- [ ] Create lead magnet (use the outline as your guide)
- [ ] Upload lead magnet and update download URL on thank-you page
- [ ] Create Facebook/Instagram ads using the ad copy variants
- [ ] Generate PDF: open `deliverables.html` in browser > Print > Save as PDF
- [ ] Review and personalize the cover letter (`sales/cover-letter.md`)
- [ ] Replace `[LANDING_PAGE_URL]` in the cover letter with the live URL
- [ ] Send prospect the cover letter + live landing page URL + PDF package

## Live URL

[Not yet deployed -- run `/deploy <client-slug>`]
```

32. Report results to the user:

```
Funnel complete for [Client Business Name].

Copy files: output/<client-slug>/copy/
Landing page: output/<client-slug>/site/
Cover letter: output/<client-slug>/sales/cover-letter.md
Deliverables: output/<client-slug>/deliverables.html

Next steps:
1. Review the copy and replace any [PLACEHOLDER] content
2. Run `/deploy <client-slug>` to publish the landing page
3. Update [LANDING_PAGE_URL] in the cover letter with the live URL
4. Open deliverables.html in your browser and Print > Save as PDF for the client package
5. Send the prospect the cover letter + landing page link + PDF
```
