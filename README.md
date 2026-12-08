# Funnel Builder

A Claude Code rig that generates marketing funnels for client businesses. Runs in two modes: **light mode** (landing page + live site + cold email for prospecting) and **full mode** (complete funnel package with all deliverables). Give it a business name, URL, what they sell, and who their target customer is -- it researches their business, designs a funnel, writes all the copy, builds a deployable landing page, and writes a personalized outreach email.

Built for the "proof-of-work" sales motion: build the funnel first, send the prospect a link to their live landing page, close the deal.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup) CLI installed and configured
- [Git](https://git-scm.com/downloads), to copy the rig
- For `/deploy` only: [Node.js](https://nodejs.org/) and a free [Vercel](https://vercel.com/signup) or [Netlify](https://app.netlify.com/signup) account

## Setup

1. Copy the rig and open it in Claude Code:

   ```bash
   git clone https://github.com/AI-Captains-Academy/funnel-builder.git
   cd funnel-builder
   claude
   ```

2. Run `/setup` to configure your branding, niche, and pricing
3. Run `/build-funnel` to build your first funnel

## Usage

### Build a funnel

```
/build-funnel
```

You'll be asked for:
- Business name
- Website URL
- What they sell
- Target customer
- Client logo (path or URL)
- Mode: light or full

The rig runs an 8-agent pipeline:

1. **Business Researcher** -- analyzes the client's website and market
2. **Funnel Strategist** -- designs the funnel architecture
3. **Copywriter** (x5 full, x1 light) -- writes landing page, lead magnet outline, emails, thank-you page, ads
4. **Front-End Designer** -- creates a unique visual design brief per client
5. **Page Builder** -- generates deployable HTML pages from scratch
6. **Cover Letter Writer** -- writes a personalized sales letter (150-250 words, 3 subject lines)
7. **Design Reviewer** -- validates HTML layout, typography, and design brief adherence
8. **Quality Reviewer** -- validates everything before delivery

Output lands in `output/<client-slug>/`.

### Deploy the landing page

```
/deploy <client-slug>
```

Publishes the landing page to your configured deploy target (Vercel or Netlify).

## What You Get

```
output/<client-slug>/
  README.md                    # Table of contents + delivery checklist
  plan.md                      # Approved funnel plan
  research/
    business-brief.md          # Client analysis (website, competitors, brand identity)
  strategy/
    funnel-plan.md             # Funnel architecture + lead magnet concept
  copy/
    landing-page.md            # Landing page copy
    lead-magnet-outline.md     # Lead magnet content outline
    email-sequence.md          # 5-email welcome sequence
    thank-you-page.md          # Thank-you page copy
    ad-copy.md                 # 3 ad variants
  design/
    visual-brief.md            # Per-client visual design brief
  sales/
    cover-letter.md            # Personalized sales cover letter (you -> prospect)
  site/
    index.html                 # Deployable landing page (client-branded)
    thank-you.html             # Deployable thank-you page
    logo.png                   # Client logo (if provided)
  deliverables.html            # Print-ready client package (your agency brand)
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

Light mode runs research + strategy + single landing page copy + design + page build, then produces a cold email. Deploy the landing page, send the email, run full mode if the prospect responds.

### Branding

- **Site pages** (index.html, thank-you.html) are branded to the **client's business** -- their logo, their colors, their name. These are what the prospect's customers see.
- **Deliverables doc** (deliverables.html) is branded to **your agency** -- your header, footer, and colors. This is what you send the prospect to close the deal.
- **Cover letter** (cover-letter.md) is written from **you** to the prospect -- personalized to their business.

## How the Sales Motion Works

1. **Pick a prospect** -- a local business, a coach, a consultant. Anyone who needs a better online presence.
2. **Run `/build-funnel`** -- use light mode for initial prospecting (landing page + cold email). If the prospect responds, run full mode for the complete package.
3. **Deploy the page** -- run `/deploy <slug>` to push the landing page live.
4. **Send the package** -- the cover letter introduces what you built. Attach the deliverables PDF and include the live landing page link.
5. **Close the deal** -- the prospect sees a working funnel built specifically for their business. The work is already done. The conversation is about implementation, not pitching.

This is proof-of-work selling. You don't ask "would you like a funnel?" -- you show them a funnel you already built for them.

## Configuration

Your settings live in `config/member-profile.md`. Run `/setup` to configure, or edit directly.

## Commands

| Command | What it does |
|---------|-------------|
| `/setup` | Configure your branding, niche, and preferences |
| `/build-funnel` | Generate a complete funnel for a client |
| `/deploy <slug>` | Publish the landing page |

## Credits

Inspired by the [safe-agentic-workflow](https://github.com/bybren-llc/safe-agentic-workflow) pattern by Bybren LLC.
