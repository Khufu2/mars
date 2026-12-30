# MARS Cloudflare edition

Production preview: https://mars.ivogeraldladjr.workers.dev/
Health: https://mars.ivogeraldladjr.workers.dev/health

This is a dependency-free Cloudflare Worker public edition. The original Next.js newsroom, publishing workflows, routes, and database migrations are preserved. The Worker reads only published articles with the existing public Supabase key and uses a 90-second edge cache. The newsroom links currently point to the backup Vercel deployment. Radar articles direct readers to the original source instead of republishing the provider's full text.

## Configuration

Cloudflare Worker **mars** → Settings → Variables and Secrets. Required for public news:
- SUPABASE_URL (existing MARS project)
- SUPABASE_ANON_KEY (existing publishable/anon key)

Private credentials for intake/newsletters:
- SUPABASE_SERVICE_ROLE_KEY (secret)
- NEWSAPI_AI_KEY (secret)
- GEMINI_API_KEY (secret, only for draft generation)
- MARS_EDITOR_MODEL (the model available to your Gemini account)

Hourly Cron Trigger: `0 * * * *`. It makes no news-provider or model requests until explicitly enabled. Set `MARS_INTAKE_ENABLED=true` only after confirming the source account / quota and that the existing Supabase schema is reachable. One NewsAPI.ai query per hour, rotating the original five desks; up to 30 leads per call, deduplicated by provider and external ID. This is potentially 24 provider searches/day. `MARS_DRAFTS_ENABLED=true` adds at most one Gemini-generated private draft per run after the intake succeeds. It requires the service key, Gemini key and editor model. All generated drafts are unverified, linked to the original lead, and never automatically published. Use the existing MARS newsroom to review and verify claims, source rights and editorial checks.

Current blocker: public Supabase upstream returned 530 from the Worker. Existing Vercel backup also displays the six design samples. Reconnect/restore the original MARS Supabase project and verify `/health` shows `status: ok` before enabling intake. Do not run migrations on an unrelated project or disclose service keys to browser clients. No data was removed.

## Deploy
From the repository root: `npx wrangler deploy --config cloudflare/wrangler.jsonc`. For a subsequent deploy, verify current Worker vars/secrets and schedule in the dashboard. Use `wrangler secret put` for secret values. Do not commit credentials.

## Editorial routes
Front page, section pages, article pages, search, briefing, standards, source page, RSS, health. The Worker is a public edition; it does not yet migrate the full Next.js studio/runtime or Khufu Studio's separate service.

## Public source wire (no provider keys required)

The hourly Worker cron additionally retrieves headline, publisher, publication date and original URL from public UN News Africa and African Development Bank RSS feeds. It filters stale/non-relevant headlines, deduplicates by source URL and persists the last successful snapshot in the `WIRE_CACHE` KV namespace. It stores no publisher article body or remote imagery and never publishes source-wire entries as original MARS reporting. The source wire is also refreshed on demand when the cached snapshot is old; it retains a last successful snapshot during a temporary provider failure with a visible stale indicator. Source feeds and health are exposed at /wire, /health and /newsroom-status. The private intake flags remain intentionally disabled until the database and provider credentials are restored. The Khuffu Studio repository has a read-only MARS workspace at /studio/mars; it depends on Studio's own control-plane deployment.
