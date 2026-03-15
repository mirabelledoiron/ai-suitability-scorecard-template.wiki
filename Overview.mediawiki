<h2>What It Does</h2>
<p>Organizations use this tool to run a structured Discovery Pre-Flight before investing in AI for any workflow. It asks 8 questions across 4 quadrants and returns one of four scored recommendations.</p>
<hr>
<h2>The 4-Quadrant Framework</h2>

Quadrant | Criterion IDs | Questions
-- | -- | --
Repeatability | 1, 2 | How often does it happen? What is causing the pain?
Legality & Risk | 3, 4 | What if the output is wrong? Does it touch sensitive data?
Grounding | 5, 6 | Is there a documented source of truth? How consistent is the input?
Human Loop | 7, 8 | Is a human available to review? How would you detect an error?


<p>Thresholds are configurable per tenant.</p>
<hr>
<h2>Architecture</h2>
<pre><code>public/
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
</code></pre>
<hr>
<h2>Design System</h2>
<ul>
<li><strong>Palette:</strong> <code>#F2F2F2</code> light bg · <code>#4A4A4A</code> dark bg/sidebar · <code>#CBCBCB</code> mid grey · <code>#6D8196</code> brand blue</li>
<li>All values are CSS custom properties in <code>src/tokens.css</code></li>
<li>Light/dark mode via <code>[data-theme]</code> attribute + <code>prefers-color-scheme</code> media query</li>
<li>Runtime tenant theming via <code>applyTenantTheme()</code> — injects CSS vars on <code>document.documentElement</code></li>
<li>All color pairs verified WCAG 2.1 AA compliant (4.5:1 minimum contrast ratio)</li>
</ul>
<!-- notionvc: 2dd50c49-9b85-4d69-be57-17e860a17c06 -->