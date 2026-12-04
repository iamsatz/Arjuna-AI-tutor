# Arjuna

Voice-first homework tutor for Indian school kids, used by a small group of alpha families. A child photographs or speaks their homework, Arjuna extracts the tasks and teaches them by voice. Parents manage keys and feedback in Settings; the owner manages invites and sessions at `/owner`. The web app runs on Vercel (`arjuna-ai-tutor.vercel.app`) and an Android APK (Capacitor) wraps the same URL in a WebView.

Product docs (PRD, roadmap, V0 gate, observation logs) live in the sibling folder `../arjuna-prd/`, not in this repo.

## Stack

- Next.js 14 (App Router), React 18, TypeScript (strict), Tailwind CSS 3
- AI: Google Gemini (`lib/gemini.ts`, prompts in `lib/prompts.ts`). Speech: Sarvam AI (`lib/sarvam.ts`)
- Data: Supabase (`lib/supabase/`, SQL in `supabase/migrations/`), plus browser localStorage for per-child state
- Android: Capacitor 7 (`capacitor.config.ts`, `android/`, placeholder web dir `www/`)
- Optional: WhatsApp Cloud API (`lib/whatsapp.ts`)

## Commands

```bash
npm install
cp .env.example .env.local   # then fill keys; see .env.example for the full list
npm run dev                  # next dev on 0.0.0.0:3000 (reachable from phones on the LAN)
npm run build                # production build
npx tsc --noEmit             # typecheck
npm run smoke                # needs `npm run dev` running; hits every /api route, fails on non-JSON
npm run release              # build, then prints the deploy + APK checklist
npm run cap:sync             # sync Android project; cap:open / cap:android open Android Studio
npm run supabase:setup       # runs scripts/run-supabase-setup.mjs with .env.local
```

There is no test suite and no ESLint config (`npm run lint` would prompt to create one). Before calling a change done: `npx tsc --noEmit` and `npm run build` clean, then a live click-through of the touched flow on the dev server.

## Folder map

- `app/` pages: `/` (homework lesson), `/english`, `/exam`, `/settings`, `/tv`, `/join/[code]`, `/owner` (+ `login`, `analytics`), `/download`, `/roadmap`
- `app/api/` route handlers, one folder per endpoint (chat, extract-tasks, photo, transcribe, speak, exam/*, english/*, curriculum, owner/*, health, ...)
- `components/` feature components; `components/ui/` shared primitives (Button, Card, ProgressRing, ...)
- `hooks/` `useLessonSession`, `useSupabaseRoom`
- `lib/` all logic: AI client and prompts, `*Store.ts` persistence modules, types, settings, phase flags
- `data/` local JSON files: `sessions.json` (sessions store) and `invites.json` (invite fallback when Supabase is not configured; production requires Supabase)
- `scripts/` release, Supabase setup, invite seeding, smoke test
- `supabase/migrations/` numbered SQL files, run by hand in the Supabase SQL editor
- `docs/DEPLOY.md` deploy and APK steps; `docs/SESSIONS.md` work plan, decisions, defect list
- `middleware.ts` guards `/owner`, `/api/owner/*` and `GET /api/events` with the `OWNER_PASSWORD` cookie

## Conventions

- Import with the `@/` alias (maps to repo root).
- Client code calls the API through `arjunaFetch` (`lib/apiClient.ts`), not raw `fetch`. It attaches the parent's validated Gemini key (`x-gemini-key` header and body) and defaults to POST when a JSON body is passed. Raw `fetch` here caused real bugs (English tab dead, Exam failing for key-only families).
- Server routes resolve the Gemini key with `resolveGeminiKey` / `geminiKeyFromValue` (`lib/resolveApiKey.ts`): body key, then header, then `GEMINI_API_KEY`.
- Errors shown to kids and parents go through `lib/userErrors.ts` (friendly copy, never mention `.env.local`). Log the real error in dev with `logDevError` (`lib/devLog.ts`).
- Phase flag: `NEXT_PUBLIC_ARJUNA_PHASE` (`v0` or `alpha`, read via `lib/phase.ts`).
- Git: one branch per session, owner review on the local dev server, then a PR merged on GitHub. Never push to `main` directly (Vercel deploys it to the alpha families). Steps in `docs/SESSIONS.md` (Workflow).
- Never put real key values in committed files. Set production env vars in the Vercel dashboard.
- AI provider stays Gemini (free tier matters for the alpha families). See the 2026-07-07 decision in `docs/SESSIONS.md` before proposing a switch.

## Where things live

- `.claude/rules/api-routes.md` constraints for `app/api/**`
- `docs/SESSIONS.md` session plan, status, open items, standing workflow
- `docs/DEPLOY.md` web deploy, Supabase migrations, Android APK build
