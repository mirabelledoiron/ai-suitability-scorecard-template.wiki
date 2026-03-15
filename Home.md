<p>&lt;aside&gt;</p>
<p>A multi-tenant, white-label web tool that helps organizations evaluate whether internal workflows are good candidates for AI. Users answer 8 guided questions across 4 strategic quadrants and receive a scored recommendation designed for non-technical stakeholders and leadership teams.</p>
<p>&lt;/aside&gt;</p>
<h2>Quick Navigation</h2>
<ul>
<li><strong>Project Overview</strong> — Framework, scoring, architecture</li>
<li><strong>Tenant Configuration</strong> — Full JSON config reference</li>
<li><strong>Customizing Per Team or Company</strong> — Step-by-step setup guide</li>
<li><strong>Developer Guide</strong> — Setup, commands, extending the codebase</li>
</ul>
<hr>
<h2>Run Locally</h2>
<pre><code class="language-bash">git clone &lt;https://github.com/mirabelledoiron/ai-suitability-scorecard-template.git&gt;
cd ai-suitability-scorecard-template
npm install
npm run dev
</code></pre>
<p>Open → <a href="http://localhost:5173">http://localhost:5173</a></p>
<hr>
<h2>Tech Stack</h2>

Layer | Choice
-- | --
Framework | React 19 + TypeScript 5.9
Build tool | Vite 7.3
Styling | Tailwind CSS v3 + CSS custom properties
UI components | shadcn/ui (Nova preset) + Radix UI
State | React useState / useMemo — no external store
Persistence | localStorage (client-side only, no backend)
Deployment | Vercel (static SPA)


<!-- notionvc: 7f99ebe2-c03b-44eb-8a10-6d7151879371 --><aside>

A multi-tenant, white-label web tool that helps organizations evaluate whether internal workflows are good candidates for AI. Users answer 8 guided questions across 4 strategic quadrants and receive a scored recommendation designed for non-technical stakeholders and leadership teams.

</aside>

## Quick Navigation

- **Project Overview** — Framework, scoring, architecture
- **Tenant Configuration** — Full JSON config reference
- **Customizing Per Team or Company** — Step-by-step setup guide
- **Developer Guide** — Setup, commands, extending the codebase

---

## Run Locally

```bash
git clone https://github.com/mirabelledoiron/ai-suitability-scorecard-template.git
cd ai-suitability-scorecard-template
npm install
npm run dev
```

Open → http://localhost:5173/

---

## Tech Stack

| **Layer** | **Choice** |
| --- | --- |
| Framework | React 19 + TypeScript 5.9 |
| Build tool | Vite 7.3 |
| Styling | Tailwind CSS v3 + CSS custom properties |
| UI components | shadcn/ui (Nova preset) + Radix UI |
| State | React useState / useMemo — no external store |
| Persistence | localStorage (client-side only, no backend) |
| Deployment | Vercel (static SPA) |