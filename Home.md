A multi-tenant, white-label web tool that helps organizations evaluate whether internal workflows are good candidates for AI. Users answer 8 guided questions across 4 strategic quadrants and receive a scored recommendation designed for non-technical stakeholders and leadership teams.

---

## Quick Navigation

- [Project Overview](#) — Framework, scoring, architecture
- [Tenant Configuration](#) — Full JSON config reference
- [Customizing Per Team or Company](#) — Step-by-step setup guide
- [Developer Guide](#) — Setup, commands, extending the codebase

---

## Run Locally
```bash
git clone https://github.com/mirabelledoiron/ai-suitability-scorecard-template.git
cd ai-suitability-scorecard-template
npm install
npm run dev
```

Open → http://localhost:5173

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | React 19 + TypeScript 5.9 |
| Build tool | Vite 7.3 |
| Styling | Tailwind CSS v3 + CSS custom properties |
| UI components | shadcn/ui (Nova preset) + Radix UI |
| State | React `useState` / `useMemo` — no external store |
| Persistence | `localStorage` (client-side only, no backend) |
| Deployment | Vercel (static SPA) |