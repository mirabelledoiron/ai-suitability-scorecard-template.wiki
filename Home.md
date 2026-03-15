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


<hr>
<p><a href="https://www.notion.so/Project-Overview-324e68c20445811799ffdaca6094b17a?pvs=21">Project Overview</a></p>
<p><a href="https://www.notion.so/Tenant-Configuration-324e68c2044581908bcef1b7841949da?pvs=21">Tenant Configuration</a></p>
<p><a href="https://www.notion.so/Customizing-Per-Team-or-Company-324e68c2044581bb9b1dd6490141c6db?pvs=21">Customizing Per Team or Company</a></p>
<p><a href="https://www.notion.so/Developer-Guide-324e68c20445815cb4b0d52ffa1a708d?pvs=21">Developer Guide</a></p>
<!-- notionvc: fc340ae0-e919-469c-b193-9b77c300e4ef --><aside>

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

