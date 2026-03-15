## What It Does

Organizations use this tool to run a structured **Discovery Pre-Flight** before investing in AI for any workflow. It asks 8 questions across 4 quadrants and returns one of four scored recommendations.

---

## The 4-Quadrant Framework

| Quadrant | Criterion IDs | Questions |
|---|---|---|
| Repeatability | 1, 2 | How often does it happen? What is causing the pain? |
| Legality & Risk | 3, 4 | What if the output is wrong? Does it touch sensitive data? |
| Grounding | 5, 6 | Is there a documented source of truth? How consistent is the input? |
| Human Loop | 7, 8 | Is a human available to review? How would you detect an error? |

Each question scores **1 / 3 / 5**. Maximum total score = **40**.

> **Risk override:** If criterion 7 = 1 (no human review) AND criterion 3 = 1 (serious stakes), the result is automatically downgraded one level regardless of total score.

---

## Result Categories

| Score | Category | Tag | Meaning |
|---|---|---|---|
| 16 or under | Not Ready | `no-fit` | Too risky or too variable for AI now |
| 17–24 | Start Simpler | `automation` | Rule-based automation is a better first step |
| 25–32 | AI Can Help | `ai-assisted` | Human-in-the-loop AI is appropriate |
| 33 or above | Invest in AI | `ai-system` | Strong candidate for a full AI system |

> Thresholds are configurable per tenant.

---

## Architecture
```
public/
  workflows.json              # default config (15 workflows, no branding)
  tenants/{slug}.json         # per-tenant overrides

src/
  tenantLoader.ts             # resolves tenant: subdomain -> ?tenant= -> default
  themeLoader.ts              # injects CSS vars at runtime, swaps favicon
  useTheme.ts                 # light/dark mode hook
  tokens.css                  # full design token system (CSS custom properties)
  data.ts                     # 8 criteria + 4 result categories (base content)
  logic.ts                    # scoring engine + risk override logic
  types.ts                    # all TypeScript interfaces
  App.tsx                     # root: loads tenant, computes effective criteria/results
  components/
    Sidebar.tsx               # Radix NavigationMenu, score chips, theme toggle
    WorkflowView.tsx          # per-workflow questionnaire (grouped by quadrant)
    SummaryView.tsx           # all workflows scored in a grid
    MethodologyView.tsx       # How to Read Results explainer page
    HomePage.tsx              # dynamic hero from tenant branding.content
    ui/
      button.tsx              # shadcn Button
      badge.tsx               # shadcn Badge
      navigation-menu.tsx     # Radix NavigationMenu (vertical sidebar)
  lib/
    utils.ts                  # shadcn cn() helper
```

---

## Design System

- **Palette:** `#F2F2F2` light bg · `#4A4A4A` dark bg/sidebar · `#CBCBCB` mid grey · `#6D8196` brand blue
- All values are CSS custom properties in `src/tokens.css`
- Light/dark mode via `[data-theme]` attribute + `prefers-color-scheme` media query
- Runtime tenant theming via `applyTenantTheme()` — injects CSS vars on `document.documentElement`
- All color pairs verified **WCAG 2.1 AA compliant** (4.5:1 minimum contrast ratio)