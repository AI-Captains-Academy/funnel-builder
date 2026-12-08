# Funnel Builder -- Marketing Funnel Generator Rig

## What This Is

A multi-agent rig that generates marketing funnels for small businesses. Runs in two modes:

- **Light mode**: Research + landing page copy + live landing page + cold email. Fewer tokens, produces a proof-of-concept for initial prospecting. Run this first to see if the prospect bites.
- **Full mode**: Complete funnel package — landing page, lead magnet outline, 5-email sequence, thank-you page, ad copy, deployed landing page, deliverables doc, and cover letter. Run when closing the deal.

A member provides a business name, URL, what they sell, and who their target customer is.

Members use the output to close $1,500 - $8,000 deals with the "proof-of-work" motion: build the funnel first, send the prospect a link to their live landing page, close the deal.

## Quick Start

- `/setup` -- Configure your branding, niche, and preferences (run once)
- `/build-funnel` -- Generate a funnel for a client (you'll choose light or full mode)
- `/deploy <client-slug>` -- Publish the landing page to Vercel

## The Agent Team

| Agent | Role | When to Use |
|-------|------|-------------|
| **Business Researcher** | Analyzes client website, extracts positioning, voice, brand identity, competitors | Phase 2 of /build-funnel |
| **Funnel Strategist** | Designs funnel architecture, lead magnet concept, email outline | Phase 3 of /build-funnel |
| **Copywriter** | Writes assigned copy deliverable in client's voice (spawned 5x) | Phase 4 of /build-funnel |
| **Front-End Designer** | Creates unique visual design brief (palette, typography, layout, animations) per client | Phase 4.5 of /build-funnel |
| **Page Builder** | Builds landing page + thank-you page from scratch using design brief + deliverables doc | Phase 5 of /build-funnel |
| **Design Reviewer** | Reviews HTML deliverables for layout quality, responsiveness, typography, conversion patterns | Phase 5.7 of /build-funnel |
| **Cover Letter Writer** | Writes personalized sales cover letter from member to prospect | Phase 5.5 of /build-funnel |
| **Quality Reviewer** | **GATE**: Validates all output for quality, consistency, completeness, design adherence | Phase 6 of /build-funnel (mandatory) |

## Context Engineering (CRITICAL)

### Rules for the Orchestrator (YOU)

1. **NEVER read skill files yourself.** Skills are for agents. They are at `.claude/skills/*/SKILL.md`.
2. **NEVER read agent definition files yourself.** Pass the agent file path in the Task prompt so the agent reads its own instructions. They are at `.claude/agents/*.md`.
3. **Pass file PATHS, not file CONTENTS** to agents. Tell the agent: "Read the file at `<path>`."
4. **Agents write directly to disk.** You do NOT receive generated content back.
5. **Track status, not content.** After an agent finishes, you need: (a) status, (b) file paths, (c) issues. NOT file contents.
6. **Quality Reviewer reads from disk.** Pass it the output directory path.
7. **For copy generation, spawn ONE Copywriter per deliverable.** Each spawn writes one file.
8. **Use max_turns on Task calls.** Researchers: 10, Strategists: 15, Copywriters: 20, Front-End Designer: 15, Page Builder: 30, Design Reviewer: 15, Cover Letter Writer: 10, Quality Reviewer: 20.

### How to Spawn Agents (Context-Safe Pattern)

CORRECT -- agent reads its own files, writes to disk:
```
Task tool:
  subagent_type: "general-purpose"
  prompt: |
    You are the [Agent Name] for the Funnel Builder.
    Read your full instructions at: .claude/agents/<agent>.md

    ## Your Task
    [Brief task description]

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - [Other inputs]: <path>

    ## Output Files (write these yourself)
    - <path-to-output>

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

WRONG -- orchestrator reads everything and pastes it in:
```
Read .claude/agents/<agent>.md          <- wastes orchestrator context
Read .claude/skills/<skill>/SKILL.md    <- wastes orchestrator context
Task tool with all that content pasted  <- doubled context usage
```

## Workflow: /build-funnel

### Phase 1: Input & Planning (MANDATORY)
1. Read `config/member-profile.md` for member branding/niche. If it does not exist, tell the user to run `/setup` first and stop.
2. Collect: business name, URL, what they sell, target customer, client logo (path or URL)
3. **Ask: "Light mode or full mode?"**
   - **Light**: Landing page + live site + cold email. Faster, fewer tokens. Good for initial prospecting.
   - **Full**: Complete funnel package with all deliverables. Good for closing deals.
4. Create output directory: `output/<client-slug>/` with subdirs (including `design/`)
5. Copy `site-template/vercel.json` to `output/<client-slug>/site/` (do NOT copy deprecated HTML templates)
6. Present funnel plan (including mode), wait for user approval
7. Save plan to `output/<client-slug>/plan.md` (include `mode: light` or `mode: full`)

### Phase 2: Research
7. Spawn **Business Researcher** (max_turns: 10)
8. Verify `research/business-brief.md` exists

### Phase 3: Strategy
9. Spawn **Funnel Strategist** (max_turns: 15)
10. Verify `strategy/funnel-plan.md` exists

### Phase 4: Copy Generation
- **Light mode**: Spawn only 1 Copywriter for `landing-page.md` (skip all other copy). Proceed to Phase 4.5.
- **Full mode**: Run full copy generation below.

11. Spawn **Copywriter** x3 in parallel (Group A): landing-page.md, lead-magnet-outline.md, thank-you-page.md (max_turns: 20 each)
12. Verify Group A files exist
13. Spawn **Copywriter** x2 (Group B, can be parallel): email-sequence.md, ad-copy.md (max_turns: 20 each)
14. Verify all 5 copy files exist

### Phase 4.5: Design
15. Spawn **Front-End Designer** (max_turns: 15)
16. Verify `design/visual-brief.md` exists

### Phase 5: Page Build
- **Light mode**: Page Builder builds `index.html` ONLY (no thank-you.html, no deliverables.html). Use max_turns: 20.
- **Full mode**: Run full build below.

17. Spawn **Page Builder** (max_turns: 30) -- builds deliverables.html, thank-you.html, index.html from scratch (smallest first)
18. Verify site/index.html, site/thank-you.html, deliverables.html exist

### Mode Branch (after Phase 5)
- If `mode: light` → skip to **Phase L: Light Output**
- If `mode: full` → continue to Phase 5.5

### Phase 5.5: Cover Letter
19. Spawn **Cover Letter Writer** (max_turns: 10) -- personalized sales letter from member to prospect
20. Verify `sales/cover-letter.md` exists

### Phase 5.7: Design Review
21. Spawn **Design Reviewer** (max_turns: 15)
22. If NEEDS FIXES: re-spawn **Page Builder** with design feedback, max 1 iteration

### Phase L: Light Output (light mode only)

Reached via Mode Branch after Phase 5. Produces cold-outreach email.

L1. Spawn **Cover Letter Writer** (max_turns: 10) for cold email:
- Same agent, but with light mode instructions:
  - Say "I went ahead and built a landing page" NOT "I built a complete funnel package"
  - Reference the live landing page `[LANDING_PAGE_URL]`
  - CTA: "I built this specifically for your business -- happy to walk you through it"
  - Output to `sales/cold-email.md` (NOT `sales/cover-letter.md`)

L2. Verify `sales/cold-email.md` exists.

L3. Generate `output/<client-slug>/README.md` with light mode file list, Signup Form section, and Live URL section.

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
23. Spawn **Quality Reviewer** (model: opus, max_turns: 20) -- includes design brief adherence + cover letter checks
24. If APPROVED: proceed
25. If BLOCKED: re-spawn relevant agent(s) with QAS feedback, max 2 iterations

### Phase 7: Output
26. Verify all files exist (including `design/visual-brief.md` and `sales/cover-letter.md`)
27. Generate `output/<client-slug>/README.md`
28. Report results

## Quality Gate Checklist (Quality Reviewer Owns This)

### Landing Page Copy
- [ ] Headline uses proven formula (not generic)
- [ ] Problem > Solution > Proof > CTA flow
- [ ] Specific to client's business (not template-sounding)
- [ ] Single clear CTA (not competing CTAs)
- [ ] Social proof section included
- [ ] FAQ addresses real objections

### Email Sequence
- [ ] 5 emails, each with distinct purpose
- [ ] Subject lines use proven patterns
- [ ] One CTA per email
- [ ] Builds logically (deliver > value > story > proof > offer)
- [ ] Tied to the specific lead magnet

### Ad Copy
- [ ] 3 distinct angle variants
- [ ] Within platform character limits
- [ ] Hooks are scroll-stopping
- [ ] No compliance red flags
- [ ] CTAs drive to the landing page

### Deployed Landing Page & Thank-You Page (HTML)
- [ ] All copy sections present and correctly placed
- [ ] No remaining {{PLACEHOLDER}} values
- [ ] Form action URL set
- [ ] Thank-you page link works
- [ ] CLIENT branding applied (client's colors, voice, business name -- NOT agency branding)
- [ ] No agency attribution visible (no "Prepared by", no agency footer)
- [ ] Color palette matches visual design brief
- [ ] Google Fonts loaded, typography matches brief
- [ ] Section ordering and layout match brief
- [ ] Decorative elements present (gradients, shadows, shapes as specified)
- [ ] CSS animations present (fade-ins, hover effects as specified)
- [ ] Built from scratch (not old template structure)
- [ ] Responsive (mobile/tablet/desktop)
- [ ] Valid HTML, no errors

### Deliverables Document (HTML)
- [ ] All 5 copy deliverables included
- [ ] MEMBER/AGENCY branding applied (agency header, footer, colors)
- [ ] Print-optimized (page breaks, clean typography)
- [ ] Valid HTML, no errors

### Cover Letter
- [ ] Written from member's perspective (first person)
- [ ] References specific prospect business details (not generic)
- [ ] Mentions specific gaps/opportunities from research
- [ ] Includes landing page URL or clear `[LANDING_PAGE_URL]` placeholder
- [ ] Lists deliverables package
- [ ] Soft CTA with member contact info
- [ ] 150-250 words with 3 subject lines, single gap focus, no pricing

### Cross-Deliverable Consistency
- [ ] Voice consistent across all pieces
- [ ] Offer description matches everywhere
- [ ] CTA language aligned
- [ ] Lead magnet referenced correctly in all relevant pieces

## Output Structure

```
output/<client-slug>/
  README.md                    # Table of contents + delivery checklist
  plan.md                      # Approved funnel plan
  research/
    business-brief.md          # Client analysis (includes brand identity)
  strategy/
    funnel-plan.md             # Funnel architecture
  copy/
    landing-page.md            # Landing page copy
    lead-magnet-outline.md     # Lead magnet content outline
    email-sequence.md          # 5-email welcome sequence
    thank-you-page.md          # Thank-you page copy
    ad-copy.md                 # 3 ad variants
  design/
    visual-brief.md            # Per-client visual design brief
  sales/
    cover-letter.md            # Personalized sales cover letter (member -> prospect)
  site/
    index.html                 # Deployable landing page (built from scratch)
    thank-you.html             # Deployable thank-you page (built from scratch)
    logo.png                   # Client logo (if provided)
    vercel.json                # Deploy config (or netlify.toml)
  deliverables.html            # Print-ready client package
```

### Light Mode Output
```
output/<client-slug>/
  plan.md                      # Funnel plan (mode: light)
  research/
    business-brief.md          # Client analysis
  strategy/
    funnel-plan.md             # Funnel architecture
  copy/
    landing-page.md            # Landing page copy
  design/
    visual-brief.md            # Visual design brief
  sales/
    cold-email.md              # Cold outreach email + 3 subject lines
  site/
    index.html                 # Deployable landing page
    logo.png                   # Client logo (if provided)
    vercel.json                # Deploy config
```

## Skills (Domain Knowledge)

| Skill | Location | Used By |
|-------|----------|---------|
| Copywriting | `.claude/skills/copywriting/SKILL.md` | Copywriter, Funnel Strategist |
| Email Sequence | `.claude/skills/email-sequence/SKILL.md` | Copywriter (email assignment) |
| Page CRO | `.claude/skills/page-cro/SKILL.md` | Funnel Strategist |
| Ad Copy | `.claude/skills/ad-copy/SKILL.md` | Copywriter (ad assignment) |
| Landing Page HTML | `.claude/skills/landing-page-html/SKILL.md` | Page Builder |
| QAS Checklist | `.claude/skills/qas-checklist/SKILL.md` | Quality Reviewer (ONLY skill the QAS reads) |

## File Reference

| What | Where |
|------|-------|
| This file (orchestration hub) | `CLAUDE.md` |
| Commands | `.claude/commands/build-funnel.md`, `deploy.md`, `setup.md` |
| Agents | `.claude/agents/business-researcher.md`, `funnel-strategist.md`, `copywriter.md`, `front-end-designer.md`, `page-builder.md`, `design-reviewer.md`, `cover-letter-writer.md`, `quality-reviewer.md` |
| Skills | `.claude/skills/copywriting/`, `email-sequence/`, `page-cro/`, `ad-copy/`, `landing-page-html/` |
| Site template | `site-template/vercel.json` (HTML templates deprecated -- pages built from scratch) |
| Member config | `config/member-profile.md` |
| Output | `output/<client-slug>/` |
