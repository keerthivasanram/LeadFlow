# LeadFlow

A CRM for sales and marketing teams. It collects leads from many channels, merges duplicates, runs email and WhatsApp campaigns, and uses AI to help staff decide what to do next.

## The problem

Enquiries arrive from websites, Facebook, WhatsApp and marketplaces. Duplicates split a customer's history, and people who opted out must not be messaged.

## Features

- Collects leads from web forms, Meta lead ads, WhatsApp and IndiaMART.
- Merges duplicates, scores leads and assigns them to staff.
- Sends email and WhatsApp campaigns with progress, resume and opt-out checks.
- Runs follow-up sequences that stop when a person replies or opts out, and respect quiet hours.
- Creates and manages Facebook and Instagram ads.
- Uses AI to write messages, score leads, summarise conversations and suggest next actions.
- Serves several companies, with licences that control paid features.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS, React Router 7, Recharts |
| Backend | Node.js 22, Express 4, Helmet, rate limiting |
| Database and login | Supabase (PostgreSQL and Auth) |
| AI | Google Gemini 3.5 Flash |
| Integrations | Meta Graph API, WhatsApp Business, IndiaMART, SMTP, web push |
| Testing | Jest, Supertest, Vitest, React Testing Library |
| Deployment | Vercel (frontend), Render (backend), GitHub Actions |

## How it works

Lead sources share one intake function. It looks for a match by Meta lead ID, then email, then the last ten phone digits. If it finds one, it fills in missing details without overwriting what staff entered. Otherwise it creates, scores and assigns a new lead.

## Design decisions

- **Stored third-party credentials are encrypted** with AES-256-GCM when the encryption key is configured.
- **Meta webhooks are verified** with an HMAC signature compared in constant time.
- **Campaign sends can resume** after a restart and skip people already messaged.
- **Sending stops after 25 failures in a row,** because the provider is probably refusing.

## Run locally

You need Node.js 22, a Supabase project and a Gemini API key.

**Database.** Paste [setup_all.sql](backend/supabase/setup_all.sql) into the Supabase SQL Editor and run it once. The [database guide](backend/supabase/README.md) covers the remaining steps.

**Backend**

```sh
cd backend
npm install
cp .env.example .env
npm run dev
```

Fill in `.env` before starting.

**Frontend**, in a second terminal

```sh
cd frontend
npm install
cp .env.example .env
npm run dev
```

## Settings

| Setting | Purpose |
|---|---|
| `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Database and login. Keep the service key on the server |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | AI features |
| `ENCRYPTION_KEY` | 32-byte key that encrypts stored credentials |
| `META_APP_ID`, `META_APP_SECRET`, `META_WEBHOOK_VERIFY_TOKEN` | Facebook, Instagram and WhatsApp |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | Browser push notifications |
| `CORS_ORIGIN` | Frontend addresses allowed to call the API |
| `VITE_API_URL`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Frontend settings |

Never commit real keys or passwords.

## Folder structure

| Path | Contents |
|---|---|
| `backend/server.js` | API entry point, AI routes and background jobs |
| `backend/routes/` | Campaign, Meta, WhatsApp, ads and sequence routes |
| `backend/services/` | Lead intake, sending, scoring and encryption |
| `backend/middleware/` | Login, roles, licences and audit |
| `backend/supabase/` | Database SQL files |
| `frontend/src/components/` | React screens |

## Data model

Main tables: `accounts`, `users`, `licenses`, `leads`, `lead_activities`, `campaigns`, `campaign_sends`, `conversations`, `sequences`, `sequence_enrollments`, `consent_events`, `suppressions`, `audit_logs`.

## Main API routes

| Route | Purpose |
|---|---|
| `POST /api/ai/generate-message` | Write campaign messages |
| `POST /api/ai/score-lead` | Score a lead |
| `GET /api/ai/next-action/:leadId` | Suggest the next action |
| `POST /api/ai/summarize-conversation` | Summarise a conversation |

These are the AI routes. The other routes are in [backend/routes](backend/routes).

## Tests

```sh
cd backend && npm test
cd frontend && npm test
```

Run each line from the repository root. The backend uses Jest and Supertest. The frontend uses Vitest and React Testing Library. GitHub Actions runs both on every push to `main`.

## Current limits

Background jobs run inside the API process, so several servers would need a shared queue. Follow-up sequences have replaced the older visual workflow builder.

## More information

- [PROJECT_REPORT.md](PROJECT_REPORT.md)
- [meta_integration_guide.md](meta_integration_guide.md)
