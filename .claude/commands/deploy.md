# /deploy -- Deploy Landing Page

Deploy a client's landing page to Vercel (or Netlify).

## Input: $ARGUMENTS

Expects a client slug (e.g., `acme-dental`). If not provided, ask the user.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- Do NOT read agent or skill files yourself
- This command runs directly (no agent spawning needed)

## Pipeline

### Step 1: Validate

1. Read `config/member-profile.md` to check the deploy target (Vercel or Netlify)
2. Read `output/$ARGUMENTS/plan.md` to find the mode. If the plan's mode is light (in any wording or case), skip item 4. If `plan.md` is missing, treat it as full mode.
3. Verify `output/$ARGUMENTS/site/index.html` exists
4. Full mode only: verify `output/$ARGUMENTS/site/thank-you.html` exists (light mode does not build a thank-you page)
5. Verify `output/$ARGUMENTS/site/vercel.json` exists

If any file is missing, report the error and stop.

### Step 2: Deploy

**For Vercel (default):**
```bash
npx vercel output/$ARGUMENTS/site/ --yes
```

**For Netlify (if configured in member profile):**
```bash
npx netlify deploy --dir=output/$ARGUMENTS/site/ --prod
```

If the deploy command fails:
- Check that the user has the Vercel CLI authenticated (`npx vercel whoami`)
- If not authenticated, instruct them to run `npx vercel login` first
- Report the error and stop

### Step 3: Report

1. Capture the deployed URL from the command output
2. Update `output/$ARGUMENTS/README.md` -- replace the "Live URL" section:

```markdown
## Live URL

[Live URL](https://deployed-url-here.vercel.app)
Deployed: [current date]
```

3. Report to the user:

```
Landing page deployed for [client name].

Live URL: [deployed URL]

Send this link to your prospect.
```

Full mode only, add:

```
The thank-you page is at: [deployed URL]/thank-you
```

Light mode only, and only if `output/$ARGUMENTS/site/index.html` still contains `{{FORM_ACTION_URL}}`, add:

```
The signup form on this page is not connected yet. Anyone who fills it in gets an error page.
See "Signup Form" in output/$ARGUMENTS/README.md.
```
