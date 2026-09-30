# Akshaya Sahayi

WhatsApp-based document verification for Kerala Akshaya Centers. Citizens chat with a Kapso WhatsApp bot, upload photos of their supporting documents, and an AI verifier (Google Gemini, with an OpenRouter free-vision fallback) checks each photo against the center's saved rules. Verified submissions appear on a React dashboard for center officials and superadmins.

> Live backend: `https://akshaya-sahayi.onrender.com`

## How it works

1. Citizen picks a center and service in WhatsApp (Kapso interactive lists, served from this backend).
2. Bot replies with the saved document requirements for that service (`document_rules` in Supabase, center-specific first).
3. Citizen uploads a document photo; Kapso forwards it to `POST /api/webhook/document-upload`.
4. Backend downloads the image (10s cap), then asks Gemini for a strict PASS/FAIL JSON verdict (20s total AI budget across a 6-model fallback chain, 8s per attempt, capped output tokens).
5. If all Gemini models fail and `OPENROUTER_API_KEY` is set, a free OpenRouter vision model is tried (10s cap).
6. On PASS the document is saved to `user_documents` (Supabase) and mirrored into `service_requests` (Postgres) with a per-center sequential queue token (`INC-001`, …). The reply message tells the citizen what is accepted and what is still remaining.
7. Center officials / superadmins review everything on the dashboard.

## Repo layout

```
akshaya-backend/     Express API + WhatsApp webhooks + AI verification (deployed on Render)
  server.js          All routes, session memory, Gemini/OpenRouter logic
  setup-db.js        Creates akshaya_centers / service_requests tables
  seed-rules.js      Seeds document_rules
akshaya-dashboard/   Vite + React dashboard (run locally)
  src/App.jsx        Login, stats, usage views, request cards, doc viewer
  src/AddRuleForm.jsx Center rule editor (document guidelines)
AKSHAYA-SAHAYI-main/ Stale mirror copy — not deployed, do not edit
```

## Prerequisites

- Node.js 18+
- PostgreSQL database (`DATABASE_URL`)
- Supabase project (`SUPABASE_URL`, `SUPABASE_KEY`)
- Google AI Studio key (`GEMINI_API_KEY`)
- Kapso WhatsApp bot pointing its webhooks at the backend
- Optional: OpenRouter key (`OPENROUTER_API_KEY`) for the free vision fallback

## Environment variables (names only — never commit values)

```text
PORT
DATABASE_URL
SUPABASE_URL
SUPABASE_KEY            # or SUPABASE_ANON_KEY
GEMINI_API_KEY
OPENROUTER_API_KEY      # optional free vision fallback
OPENROUTER_MODEL        # optional, default: openrouter/free
CLOUDINARY_CLOUD_NAME / CLOUDINARY_API_KEY / CLOUDINARY_API_SECRET
JWT_SECRET
KAPSO_API_KEY
KAPSO_PHONE_ID
KAPSO_WEBHOOK_SECRET
KAPSO_WEBHOOK_URL       # optional auto-sync on center creation
VITE_API_URL            # dashboard only: backend URL (defaults to Render)
```

`.env` and `local_db.json` are git-ignored. If a secret ever lands in git history, rotate it immediately — purging history does not un-see it.

## Run locally

```bash
# Terminal 1 — backend (http://localhost:5000)
cd akshaya-backend
node server.js

# Terminal 2 — dashboard (http://localhost:5173)
cd akshaya-dashboard
npm run dev
```

Superadmin demo login: `admin@akshaya.com` / `admin123` (placeholder — change it).

## API reference

| Method | Route | Auth | Purpose |
|---|---|---|---|
| GET | `/api/public/centers` | no | Center list + Kapso interactive-list options |
| POST | `/api/webhook/chat` | no | Service selection → saved requirements reply |
| POST | `/api/webhook/document-upload` | no | Photo verification (Kapso) |
| POST | `/api/webhook/document-upload-legacy` | no | Legacy Cloudinary upload flow |
| POST | `/api/auth/login` | no | Dashboard login → JWT |
| PUT | `/api/auth/change-password` | JWT | Change own password |
| POST | `/api/admin/create-center` | superadmin | Create center account (+ Kapso sync) |
| GET | `/api/dashboard/requests` | JWT | Requests (all for superadmin, own center otherwise) |
| POST | `/api/add-rule` | — | Save a document rule (embedding optional) |
| PUT | `/api/edit-rule/:id` | — | Edit a document rule |
| GET | `/api/center-rules/:centerId` | — | Rules for the dashboard editor |
| GET | `/api/debug/gemini` | — | Check which Gemini models answer |

Webhook replies use `{ success, reply_message, verification_status, is_valid, ... }`, which the Kapso workflow forwards to WhatsApp.

## Dashboard

- Stat cards: applications, services, citizens, documents
- Search + service filter chips (search also matches center codes)
- Request cards grouped per citizen application, with document viewer modal
- Center rule editor, create-center panel (superadmin), change password
- **Superadmin only:** center-wise usage table and interactive usage graph (metric toggle, click a bar to filter), seeded with the full center registry so zero-activity centers appear

## AI verification design

- 6-model Gemini chain (`flash-lite-latest` → `flash-latest` → `2.5-flash-lite` → `2.0-flash-lite` → `2.5-flash` → `2.0-flash`), one attempt each, no backoff sleeps
- 8s cap per attempt + 20s total AI budget so Kapso always gets a reply in time
- Only PASS verdicts are persisted; FAIL/RETRY save nothing
- Per-center sequential queue tokens per service (`INC-001`, …), counted from saved rows

## Deployment

- Backend deploys from `main` on Render (`node server.js`). Confirm env vars in the Render dashboard after every key rotation.
- Dashboard has no production host configured; run with `npm run dev` or `npm run build` + any static host.

## Project status

Live: WhatsApp intake, AI verification with fallbacks, dashboard review, center management, usage analytics.
Not implemented: online payments, citizen web portal, SMS/email notifications, OCR-only mode.
