# Soul Miner's Eden

## Model declaration
- Codex routine for storefront, Codex complex for Medusa checkout/auth. Claude incumbent for established terminal workflow; focused/complex candidates for approved evaluations. Gemini Review and Fast/Multimodal for content/visual triage; Grok local reviewer for regressions. Resolve role to exact model ID using the single global policy and declare actual running model/effort. Do not activate candidate model changes before approval.

Astro 5 storefront in `frontend/`, Vercel SSR, remote Medusa v2 commerce on Railway. This is the regenerative farm brand; use its own identity. Browser cart requests remain same-origin via `/api/medusa` (`frontend/src/pages/api/medusa/[...path].ts`) and the `frontend/src/lib/medusa-v2.ts` client. There is no local `backend/`. Do not run the obsolete Docker Compose setup.

## Commands
- Install frontend dependencies using its lockfile; `npm run dev` or `npm run build` from root delegates to frontend. Alternatively `cd frontend && npm run dev` (port 4321) or `npm run build`.
- Frontend manifest has no dedicated lint/test/check script. Verify the affected behavior, build, and appropriate Astro validation. Do not claim a test gate that does not exist.

## Commerce and brand
- Preserve current hosted Stripe payment at checkout, pickup flow, and same-origin commerce proxy. Never call Railway from the browser. Use current Medusa code and config to verify handle, price and product state before changing or quoting them. Stripe changes require explicit approval. Do not revert checkout to pay-at-pickup.
- Compost is the primary store product. Preserve the homepage buy-compost flow, yard as the unit, and practical purchase UX. Do not create free-traffic explainer pages or use localhost:9000 for commerce. Do not introduce unapproved solar-grazing routes or reroute them without owner approval. Product and pricing decisions must use current source evidence.
- Read `frontend/src/brand/BRAND_GUIDE.md`, `VOICE_GUIDE.md`, `design-tokens.css`, and `DESIGN_LOG.md` for design work. Farm economics were moved to Mothership `docs/sme/farm`; verify current original. Architecture details in `docs/context/architecture.md` need verification against current frontend; old roadmap, handoff and session summaries are historical.
- Do not use the Supabase MCP (wrong project). Use the authorized tenant project via CLI if explicitly needed. No raw credential access or unauthorized production operations. Do not launch Chrome or an automated browser against Mike’s accounts. Respect Mike’s Safari preference and current authorization.
- Use the shared isolated worktree/PR/Guardian workflow, stage only files Mike names and use the verified clean-end procedure. Preserve Mike’s right to explicitly take over a commit or review.

Routine low-risk PR merges are permitted only after every required current-head check, independent review and Guardian verdict pass under the approved shared policy. High-risk or uncertain changes require Mike.
