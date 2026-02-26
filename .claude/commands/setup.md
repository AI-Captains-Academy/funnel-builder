# /setup -- Member Customization Wizard

Walk the member through configuring their Funnel Builder instance. Fills out `config/member-profile.md` with their business details, branding, and preferences.

## Input: $ARGUMENTS

No arguments expected. This is an interactive wizard.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- This command runs directly (no agent spawning needed)
- Write the completed profile to `config/member-profile.md`

## Pipeline

### Step 1: Welcome

Tell the member:

```
Welcome to Funnel Builder setup.

I'll ask you a few questions to configure your branding and preferences.
This only needs to be done once -- your settings will be used for every
funnel you build.
```

### Step 2: Collect Information

Ask the member for the following information. Use AskUserQuestion where appropriate for choices. Collect in this order:

**Your Business**
1. What's your business or agency name?
2. What's your name?
3. What's your website URL?
4. What's your contact email?

**Your Niche**
5. What industry do you primarily serve? (e.g., dentists, gyms, coaches, restaurants, general)
6. What terms do your prospects use? (niche-specific language)
7. What are the common pain points in this niche?

**Your Service Packaging**
8. What do you charge for funnel copy-only? (e.g., $1,500)
9. What do you charge for funnel copy + build? (e.g., $3,000)
10. What do you charge for a monthly optimization retainer? (e.g., $500/mo)

**Deliverable Branding**
11. What should the report header say? (e.g., "Prepared by [Name] | [Business]")
12. What should the report footer say? (e.g., "Questions? Email me at [email]")
13. What's your primary brand color? (hex code, e.g., #2563eb)
14. What's your accent color? (hex code, e.g., #f59e0b)

**Preferences**
15. Default client platform? (WordPress / Squarespace / Shopify / other)
16. Include ad copy in funnels? (yes / no)
17. Preferred lead magnet style? (PDF guide / checklist / quiz / let AI decide)
18. Deploy target? (Vercel / Netlify)

### Step 3: Write Profile

Write the completed profile to `config/member-profile.md`:

```markdown
# Member Profile

## Your Business
- Business name: [answer]
- Your name: [answer]
- Website: [answer]
- Email: [answer]

## Your Niche
- Target industry: [answer]
- Niche-specific language: [answer]
- Common pain points in this niche: [answer]

## Your Service Packaging
- Funnel copy-only price: [answer]
- Funnel copy + build price: [answer]
- Monthly optimization retainer: [answer]

## Deliverable Branding
- Report header: [answer]
- Footer: [answer]
- Primary color: [answer]
- Accent color: [answer]

## Preferences
- Default platform: [answer]
- Include ad copy: [answer]
- Lead magnet style: [answer]
- Deploy target: [answer]
```

### Step 4: Confirm

Tell the member:

```
Setup complete. Your profile is saved at config/member-profile.md.

You can edit it anytime. Run /build-funnel to generate your first client funnel.

Note: Tool permissions are pre-configured in .claude/settings.local.json.
You won't need to approve individual tool calls during funnel builds.
```
