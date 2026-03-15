## Setup

```bash
git clone https://github.com/mirabelledoiron/ai-suitability-scorecard-template.git
cd ai-suitability-scorecard-template
npm install
npm run dev
```

Open → http://localhost:5173

---

## Key Commands

```bash
npm run dev                        # local dev server with HMR
npm run build                      # production build -> dist/
npm run lint                       # ESLint
./node_modules/.bin/tsc -b         # TypeScript check (tsc not in global PATH)
npx shadcn@latest add [component]  # add a shadcn/ui component
```

---

## Adding a `shadcn` Component

```bash
npx shadcn@latest add card
npx shadcn@latest add input
npx shadcn@latest add dialog
```

Components are written to `src/components/ui/`.

---

## CSS Token System

All design values live in `src/tokens.css` as CSS custom properties. To change the default theme, edit the `:root` block. Tenant themes override these at runtime via `applyTenantTheme()` in `src/themeLoader.ts`.

**Important:** `@import './tokens.css'` must be line 1 of `src/index.css` — before all `@tailwind` directives. Moving it will break all styles.

---

## TypeScript Interfaces

All types are in `src/types.ts`. Key interfaces:

| Interface | Description |
|---|---|
| `TenantBranding` | Full tenant config shape |
| `TenantThresholds` | Score cutoff values |
| `TenantTheme` | Runtime CSS overrides |
| `TenantContent` | Homepage copy |
| `Criterion` | A single scoring question |
| `Result` | A scored category definition |
| `Workflow` | A workflow entry |
| `Answers` | `Record<workflowId, Record<criterionId, 1\|3\|5>>` |

---

## Adding a New Criterion

1. Add to `CRITERIA` array in `src/data.ts` with a new unique `id`
2. Add hints for every workflow in `public/workflows.json` under `context.{wfId}.hints.{newId}`
3. Update `DEFAULT_THRESHOLDS` in `src/logic.ts` if scoring range changes
4. Update any tenant JSON files accordingly

---

## File Conventions

- Tenant slugs: lowercase, hyphen-separated (e.g. `acme-corp`)
- Criterion IDs: sequential integers starting at `1`
- Workflow IDs: sequential integers starting at `1`
- All colors: CSS custom properties via `var(--color-*)` — no hardcoded hex values in components

---

## Deployment (Vercel)

`vercel.json` is pre-configured for SPA routing. Push to `main` and Vercel auto-deploys.

For tenant subdomains, configure wildcard DNS:

```bash
*.yourdomain.com -> Vercel project
```

---

## Environment

No environment variables required. All config is loaded from `public/` at runtime via `fetch()`.

## Deployment (Vercel)

vercel.json is pre-configured for SPA routing. Push to main → Vercel auto-deploys.

For tenant subdomains, configure wildcard DNS:
*.yourdomain.com → Vercel project

## CSS Token System

All design values live in src/tokens.css as CSS custom properties. To change the default theme, edit the :root block. Tenant themes override these at runtime via `applyTenantTheme()` in `src/themeLoader.ts`.

Critical: @import './tokens.css' must be line 1 of src/index.css — before all @tailwind directives.

## TypeScript Interfaces

All types are in `src/types.ts`. Key interfaces:

  - TenantBranding — full tenant config shape
  - TenantThresholds — score cutoff values
  - TenantTheme — runtime CSS overrides
  - TenantContent — homepage copy
  - Criterion — a single scoring question
  - Result — a scored category definition
  - Workflow — a workflow entry
  - Answers — Record<workflowId, Record<criterionId, 1|3|5>>

## Adding a New Criterion

  1. Add to CRITERIA array in src/data.ts with a new unique id
  2. Add hints for every workflow in public/workflows.json under context.{wfId}.hints.{newId}
  3. Update DEFAULT_THRESHOLDS in src/logic.ts if scoring range changes
  4. Update any tenant JSON files accordingly

## File Conventions

  - Tenant slugs: lowercase, hyphen-separated (e.g. acme-corp)
  - Criterion IDs: sequential integers starting at 1
  - Workflow IDs: sequential integers starting at 1
  - All colors: CSS custom properties via var(--color-*) — no hardcoded hex values in components