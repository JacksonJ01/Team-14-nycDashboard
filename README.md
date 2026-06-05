# Student Signal

> _The City Hacks The State_ — Challenge 01 + Challenge 02
> Team `213 East 63rd Street` · workspace `213e63.stg.criticalasset.com`

The product is **not a dashboard** and **not a chatbot**.
It is a **signal → evidence → action → verification** loop:

```
 student / field user             AI                 operator                student
─────────────────────  ─────────────────────  ──────────────────────  ──────────────────
 1 sentence + photo     structures the signal   sees enriched work     "did it get fixed?"
 (voice or text)        joins to asset, loc,    order + suggested      one tap → loop closes
                        NYC public data,        next action            or escalates
                        compliance context
```

The work order is **not the truth**. The truth lives with the student who
walked past the broken bathroom four days in a row before anyone wrote it down.

## Repo layout

```
.
├── data/                  CSV snapshots pulled from the CriticalAsset GraphQL API
│   ├── workorders.csv     3 work orders (Steam, Electrical, Emergency Exit) – all "To Do"
│   ├── assets.csv         100 assets across 213 East 63rd Street
│   ├── locations.csv      1 site (the building)
│   └── users.csv          1 user (Brian Thompson — assignee on all 3 WOs)
├── scripts/               Re-runnable pull scripts; reads creds from env, no deps
│   ├── pull.mjs           Work orders only
│   ├── pull_all.mjs       Work orders + assets + locations + users (paginated)
│   └── ocr.swift          macOS Vision-API OCR helper (used for the team-credentials slide)
└── web/                   Next.js 15 frontend — the Challenge 02 build
```

## Quickstart

```bash
# 1. pull the data (optional — CSVs are committed for demo)
cp .env.example .env.local
# fill in CA_CLIENT_ID + CA_CLIENT_SECRET from the team credentials slide
node scripts/pull_all.mjs

# 2. run the frontend
cd web
npm install
npm run dev          # http://localhost:3000
```

## Challenge 01 — Pull → Dashboard

The data pull is done. See `data/*.csv` and `scripts/pull_all.mjs`.
Notable deltas between the briefing and the real schema (caught via introspection):

| Briefing said | Reality |
|---|---|
| `workOrders(limit:)` returns a list | Returns `WorkOrderConnection { nodes, totalCount }` |
| `status`, `priority`, `dueDate`, `asset`, `assignee` fields | Actual: `workOrderStage{name}`, `executionPriority`, `endDate`, `workOrderAssets[]`, `workOrderAssignments[]` |
| Token via `POST /oauth/token` (REST) | Token via GraphQL mutation `applicationClientCredentialsToken` at the same `/api` endpoint |
| Scopes `workorders:read assets:read locations:read` (colons) | Real scopes use dots; `workorders.read` is separate from `workorders.write` |
| Endpoint `api.criticalasset.com/api` | Endpoint `{workspace}.stg.criticalasset.com/api` (per-team) |

## Challenge 02 — Field truth → action → verification

| Surface | Route | What lives here |
|---|---|---|
| Role pick | `/` | Student vs Operator entry — minimal landing |
| Student intake | `/report` | Voice + photo + one sentence. **No form**. AI structures behind the scenes. |
| Operator queue | `/operator` | Incoming signals ranked by severity × recency, with linked CA work order, asset, location |
| Signal detail | `/operator/[id]` | AI-structured fields, NYC public-data enrichment, compliance flags, recommended next action |
| Closure ping | `/closure/[id]` | Public shareable link — the student confirms whether the fix worked |

The flow is intentionally short: **one screen for the student, one screen for the operator, one ping to close the loop.**

### Required product features mapped to code

| Brief requirement | Lives in `web/` |
|---|---|
| Work-order selection (from CA Challenge 01 feed) | `app/operator/page.tsx` |
| Student / field observation intake | `app/report/page.tsx` |
| AI structuring (messy text → clean fields) | `app/api/structure/route.ts` (server) |
| Enrichment layer (NYC public data, compliance, asset history) | `app/api/enrich/route.ts` (server) |
| Workflow recommendation (next best action) | rendered in `app/operator/[id]/page.tsx` |
| Feedback / closure loop | `app/closure/[id]/page.tsx` |

## What's deferred until the API contract lands

The `app/api/*` route handlers in `web/` are **stubs that return mock JSON** in
the shape the UI expects. When the API contract is finalized, swap the mock
implementations for real CA + AI + NYC-data calls without touching the UI layer.

## Anti-pitfalls (from the brief)

- [x] Not a chatbot — single-screen capture, no message thread
- [x] Not a long form — voice/photo/one sentence
- [x] Work order is not the source of truth — student observation is
- [x] Closure loop exists from day one
- [ ] Public data must be translated into operational meaning, not just dumped
- [ ] Compliance context surfaces obligations, not legal advice
