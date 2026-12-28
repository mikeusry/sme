# Soul Miner's Eden

65-acre regenerative farm in Bogart, Georgia. This repo is the storefront.

**Cursor reads this file.** Do not treat `README.md`, `ROADMAP.md`, `TODO-NEXT-SESSION.md`, `SESSION_SUMMARY.md`, `HANDOFF.md`, `docker-compose.yml`, or `docs/archive/` as current.

## Live stack (2026-08-31)

| Layer | What is actually running |
|---|---|
| Site | https://www.soulminerseden.com (Vercel / Astro 5) |
| Local | `cd frontend && npm run dev` → http://localhost:4321 |
| Commerce | Medusa **v2** on Railway: `https://backend-production-2bafd.up.railway.app` |
| Browser cart | Same-origin `/api/medusa` → Railway. Never call Railway from the browser. |
| Checkout | Pay at pickup (`pp_system_default`). **No Stripe on the site.** |
| Images | Cloudinary `southland-organics` / `Soul Miner's/` |
| Video | MUX |

There is **no `backend/` folder**. `docker-compose.yml` points at a deleted local Medusa. Do not run it. Do not invent localhost:9000.

## Sell path

- Compost is the product. URL: `/products/compost/`. SKU handle: `humus-compost`. **$45 / yard.**
- A yard is the unit. Do not write explainer pages for free traffic (`/products/compost/` used to be “What is Composting?” — that killed add-to-cart).
- Homepage must sell compost (mobile: Buy Compost + Call).
- Next commerce hook is **Stripe**, not another platform.

## Do not

- Launch Chrome / Cursor browser / browser-use against Mike's accounts. He uses **Safari**. Give him the URL.
- Restore solar-grazing pages. Those routes 301 to `/land-management`.
- Use the Supabase MCP. Wrong project. Use `npx supabase` if you need it.
- Stage or commit unless Mike names the files. He commits from the Source Control sidebar.

## Brand

Sibling of Southland Organics, not a sub-brand. Positioning: *A regenerative farm in Bogart, Georgia.*

Read before visual or voice work:

- `frontend/src/brand/BRAND_GUIDE.md`
- `frontend/src/brand/VOICE_GUIDE.md`
- `frontend/src/brand/design-tokens.css`
- `frontend/src/brand/DESIGN_LOG.md`

Skill: `/design` (logo / color / review / check).

## Commands

```bash
cd frontend && npm run dev      # storefront
cd frontend && npm run build    # Vercel output
```

Cart client: `frontend/src/lib/medusa-v2.ts`
Proxy: `frontend/src/pages/api/medusa/[...path].ts`

## Docs that are still useful

- Farm economics → [Mothership](https://github.com/mikeusry/mothership/tree/main/docs/sme/farm) (moved 2026-09-26)
- `docs/context/architecture.md` — structure (stack table can be stale; this file wins)
- `frontend/src/brand/` — identity

## Routine releases

Standing owner approval covers scoped, low-risk, reversible PRs, merges, production deploys (including automatic deploys on merge) and safe rollbacks. Use the existing protected release path. Never push directly to main or bypass checks. New features, money, checkout, authentication, permissions, tenant boundaries, material customer-data changes, migrations, spend, destructive changes, business decisions, explicit holds and uncertain risk need specific owner approval. Apply the highest risk in the change.

- Work in isolation. Stage named files only. Check the affected entry point and run repository checks. Require passing checks on the exact PR head, independent cross-vendor review for substantive changes and all required approvals. Reuse valid results for unchanged code and configuration. Recheck affected work after a change.
- No employee testing, sample groups, staff sign-off or staged user pilots. Release to the authorized audience. Agents verify role-specific scenarios. Task handoffs do not gate release.
- Define a safe live check, observation window and recovery target before release. Verify the live revision, behavior and errors using permitted read-only evidence. For documentation, verify the default-branch content and applicable local entry points. Never test with real transactions or customer outreach. Report gaps honestly.
- On regression stop rollout, safely restore the last good state through the approved path and verify recovery. Escalate if recovery is risky or would undo unrelated work. Check automatic post-deployment Guardian results where configured. Never trigger Guardian manually.
- Remove only clean, unlocked, inactive task worktrees after verifying the work landed and no unique files, ignored work, other sessions or open PRs remain. Never force removal.
