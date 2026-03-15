Organizations use this tool to run a structured Discovery Pre-Flight before investing in AI for any workflow. It asks 8 questions across 4 quadrants and returns one of four scored recommendations.

## The 4-Quadrant Framework

Quadrant | Criterion IDs | Questions
-- | -- | --
Repeatability | 1, 2 | How often does it happen? What is causing the pain?
Legality & Risk | 3, 4 | What if the output is wrong? Does it touch sensitive data?
Grounding | 5, 6 | Is there a documented source of truth? How consistent is the input?
Human Loop | 7, 8 | Is a human available to review? How would you detect an error?


## Thresholds are configurable per tenant.

### Architecture

```bash
public/
  workflows.json              &lt;- default config (15 workflows, no branding)
  tenants/{slug}.json         &lt;- per-tenant overrides

src/
  tenantLoader.ts             &lt;- resolves tenant: subdomain -&gt; ?tenant= -&gt; default
  themeLoader.ts              &lt;- injects CSS vars at runtime, swaps favicon
  useTheme.ts                 &lt;- light/dark mode hook
  tokens.css                  &lt;- full design token system (CSS custom properties)
  data.ts                     &lt;- 8 criteria + 4 result categories (base content)
  logic.ts                    &lt;- scoring engine + risk override logic
  types.ts                    &lt;- all TypeScript interfaces
  App.tsx                     &lt;- root: loads tenant, computes effective criteria/results
  components/
    Sidebar.tsx               &lt;- Radix NavigationMenu, score chips, theme toggle
    WorkflowView.tsx          &lt;- per-workflow questionnaire (grouped by quadrant)
    SummaryView.tsx           &lt;- all workflows scored in a grid
    MethodologyView.tsx       &lt;- How to Read Results explainer page
    HomePage.tsx              &lt;- dynamic hero from tenant branding.content
    ui/
      button.tsx              &lt;- shadcn Button
      badge.tsx               &lt;- shadcn Badge
      navigation-menu.tsx     &lt;- Radix NavigationMenu (vertical sidebar)
  lib/
    utils.ts                  &lt;- shadcn cn() helper
```

