## How Multi-Tenancy Works

Each team or company gets their own JSON config file. The app detects which tenant to load based on:

1. **Subdomain** — `agency.yourdomain.com` loads `public/tenants/agency.json`
2. **Query param** — `yourdomain.com?tenant=agency` loads `public/tenants/agency.json`
3. **Default** — loads `public/workflows.json` (no branding)

**Per-tenant localStorage isolation:** all saved answers are prefixed with `slug:` so data never bleeds between tenants (e.g. `acme:scorecard-answers-v1`).

---

## Adding a New Tenant

1. Copy `public/tenants/example.json` to `public/tenants/{slug}.json`
2. Edit the fields (see Full Config Structure below)
3. Access via `yourdomain.com?tenant=slug` or configure your subdomain

---

## Full Config Structure

```json
{
  "workflows": [...],
  "context": {
    "1": {
      "intro": "Workflow intro text",
      "hints": {
        "1": "Hint for criterion 1",
        "2": "Hint for criterion 2"
      }
    }
  },
  "branding": {
    "productName": "Your Tool Name",
    "organizationName": "Your Org",
    "logoUrl": "/logo.png",
    "faviconUrl": "/favicon.ico",

    "theme": {
      "primaryColor": "#4f6070",
      "accentColor": "#4f6070",
      "bgColor": "#F2F2F2",
      "textColor": "#4A4A4A",
      "sidebarBg": "#4A4A4A",
      "sidebarText": "#CBCBCB",
      "fontFamily": "'Inter', sans-serif"
    },

    "content": {
      "heroTitle": "Is this workflow ready for AI?",
      "heroSubtitle": "A structured discovery tool for your team",
      "heroBody": ["Paragraph one.", "Paragraph two."],
      "heroBullets": ["Bullet one", "Bullet two"],
      "heroCta": "Start Evaluating",
      "heroNote": "Takes about 5 minutes per workflow.",
      "contactCta": "Questions? Contact your AI lead."
    },

    "criteriaOverrides": {
      "1": { "title": "Custom question text", "sub": "Custom sub-text" }
    },

    "categoryOverrides": {
      "no-fit":      { "tag": "Not Now",       "title": "Custom title", "body": "Custom body" },
      "automation":  { "tag": "Automate First" },
      "ai-assisted": { "tag": "AI Can Help" },
      "ai-system":   { "tag": "Build It" }
    },

    "thresholds": {
      "noFit": 16,
      "automation": 24,
      "aiAssisted": 32
    }
  }
}
```

---

## What Each Section Controls

| Section | What it changes |
|---|---|
| `productName` | Browser tab title + page header |
| `organizationName` | Sidebar brand name |
| `logoUrl` | Sidebar logo image |
| `faviconUrl` | Browser tab favicon |
| `theme` | All colors and font — injected as CSS vars at runtime |
| `content` | Homepage hero: title, body, bullets, CTAs |
| `criteriaOverrides` | Rename or rephrase any of the 8 scoring questions |
| `categoryOverrides` | Rename or rephrase any of the 4 result categories |
| `thresholds` | Score cutoffs for each result category |
| `workflows` | Replace or extend the 15 default workflows |