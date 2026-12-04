---
paths:
  - "app/api/**"
---
# API route handlers

- Every route returns JSON, including on errors (`NextResponse.json({ error: ... }, { status })`). `npm run smoke` treats any non-JSON response (Next's HTML error page) as a crash, so an unhandled throw fails it.
- Resolve the Gemini key with `geminiKeyFromValue(body.geminiApiKey) ?? resolveGeminiKey(request)` from `lib/resolveApiKey.ts`. If there is none, return `missingGeminiResponse()` from `lib/userErrors.ts` so the UI shows parent-friendly copy instead of a raw error.
- Supabase access on the server goes through `getSupabaseServer()` (`lib/supabase/server.ts`), which returns `null` when env vars are missing. Handle the `null` case instead of assuming the database is configured, because production has run without it before.
- `scripts/smoke.mjs` is meant to hit every `/api` route. When you add a route, add it to its `routes` list.
