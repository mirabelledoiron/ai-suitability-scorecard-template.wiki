This tool is designed to be deployed once and white-labeled for any number of teams, departments, or client organizations with zero code changes. Everything is driven by a JSON config file.

---

## Step 1 — Create the Config File

Copy the reference config:

```bash
public/tenants/example.json -> public/tenants/{your-slug}.json
```

The slug becomes the URL identifier. Keep it lowercase with hyphens:

- `acme-corp` — access via `?tenant=acme-corp`
- `marketing-team` — access via `?tenant=marketing-team`
- `client-xyz` — access via `?tenant=client-xyz`

---

## Step 2 — Set the Brand

```json
"branding": {
  "productName": "ACME AI Readiness Check",
  "organizationName": "ACME Corp",
  "logoUrl": "/tenants/acme-logo.png",
  "faviconUrl": "/tenants/acme-favicon.ico"
}
```

- Place logo and favicon files in `public/tenants/` alongside the JSON
- `productName` appears in the browser tab and page header
- `organizationName` appears in the sidebar; clicking it returns to the homepage

---

## Step 3 — Apply a Color Theme

```json
"theme": {
  "primaryColor": "#0057b8",
  "accentColor": "#0057b8",
  "bgColor": "#f5f7fa",
  "textColor": "#1a1a2e",
  "sidebarBg": "#0d1b2a",
  "sidebarText": "#c8d6e5",
  "fontFamily": "'Inter', sans-serif"
}
```

All values are injected as CSS custom properties at runtime — no rebuild needed.

**Note:** Ensure foreground/background pairs meet WCAG 2.1 AA (4.5:1 contrast ratio minimum).

---

## Step 4 — Customize the Homepage

```json
"content": {
  "heroTitle": "Is your workflow ready for AI?",
  "heroSubtitle": "A 10-minute discovery exercise for ACME teams",
  "heroBody": [
    "Before we invest in AI tooling, we need to understand which workflows are actually ready.",
    "This scorecard helps you evaluate each workflow against four key dimensions."
  ],
  "heroBullets": [
    "Takes 5-10 minutes per workflow",
    "No technical knowledge required",
    "Results are saved locally — only you can see them"
  ],
  "heroCta": "Start Evaluating",
  "heroNote": "Questions? Reach out to the AI Centre of Excellence.",
  "contactCta": "Contact the AI team"
}
```

---

## Step 5 — Customize the Workflows

Replace the default 15 workflows with your org's actual use cases:

```json
"workflows": [
  { "id": 1, "title": "Weekly Status Reports",    "group": "Operations" },
  { "id": 2, "title": "Client Onboarding Emails",  "group": "Operations" },
  { "id": 3, "title": "Social Media Captions",     "group": "Marketing"  },
  { "id": 4, "title": "Brand Guidelines Review",   "group": "Creative"   }
]
```

- `id` must be a unique number
- `group` controls the sidebar section header
- Add as many workflows as needed — the sidebar and summary grid scale automatically

---

## Step 6 — Add Workflow Context and Hints

For each workflow, provide an intro and per-criterion hints:

```json
"context": {
  "1": {
    "intro": "Think about how your team handles weekly status updates today.",
    "hints": {
      "1": "Count how many times this happens in a typical month.",
      "2": "Is it slow because of manual formatting, approvals, or something else?",
      "3": "What is the worst case if the AI writes something inaccurate?",
      "4": "Does this report include employee names, financials, or client data?",
      "5": "Do you have a standard template or style guide for this?",
      "6": "Is the input (data, format, source) the same every week?",
      "7": "Will a human read and approve before it goes out?",
      "8": "How would you know if the output was wrong or off-brand?"
    }
  }
}
```

---

## Step 7 — Adjust Scoring Language (Optional)

Rename result categories to match your org's terminology:

```json
"categoryOverrides": {
  "no-fit":      { "tag": "Not Yet",   "title": "This workflow is not ready",  "body": "Focus on process standardization first." },
  "automation":  { "tag": "Automate",  "title": "Start with rule-based automation" },
  "ai-assisted": { "tag": "Co-Pilot",  "title": "AI as a team member" },
  "ai-system":   { "tag": "Full AI",   "title": "High ROI candidate" }
}
```

Rename individual scoring questions:

```json
"criteriaOverrides": {
  "1": { "title": "How frequently does this workflow run?",   "sub": "Daily = highest score" },
  "4": { "title": "Does this involve PII or regulated data?", "sub": "Select the most sensitive category that applies" }
}
```

---

## Step 8 — Adjust Score Thresholds (Optional)

```json
"thresholds": {
  "noFit":      16,
  "automation": 24,
  "aiAssisted": 32
}
```

Scores 16 or under = Not Ready · 17–24 = Start Simpler · 25–32 = AI Can Help · 33 or above = Invest in AI

---

## Accessing Your Tenant

| Method | URL Format |
|---|---|
| Query param | `https://yourdomain.com?tenant=acme-corp` |
| Subdomain | `https://acme-corp.yourdomain.com` |

Share the URL directly with the team — no login required. Answers are saved in the browser's localStorage per device.

---

## Example Tenant Deployments

| Tenant | Slug | Access URL |
|---|---|---|
| ACME Corp | `acme-corp` | `?tenant=acme-corp` |
| Marketing Team | `marketing` | `?tenant=marketing` |
| Client XYZ | `client-xyz` | `?tenant=client-xyz` |
| Default (no brand) | — | base URL |