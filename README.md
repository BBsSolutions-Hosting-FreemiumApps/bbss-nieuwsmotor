# Nieuwsmotor (bbss-nieuwsmotor)

Gedeelde nieuwsservice op Cloudflare Workers die drie producten voedt:
- **Theologie-monitor** (`theologie`)
- **Eco-nieuwsfeed** (`eco`)
- **Video-tv-gids** (`video-eco`)

Vervangt de zware n8n-workflow (RSS/Atom/sitemap/YouTube → samenvatten via Groq). n8n blijft alleen als HTTP-trigger die `/v1/jobs` aanroept.

## Documentatie

![Preview](preview.png)


- [`docs/STARTPROMPT.md`](docs/STARTPROMPT.md) – startprompt voor elke AI (Claude Code, Mistral Vibe, Cline)
- [`docs/STATUS.md`](docs/STATUS.md) – huidige status en volgende stap
- `docs/AGENTS.md` – ⭐ bron van waarheid (wordt opgesteld in Fase 0 door Claude Code)

## Stack

Cloudflare Workers · D1 · Queues + Cron Triggers · KV · Workers AI + Vectorize · Hono · Zod · Vitest (`@cloudflare/vitest-pool-workers`) · TypeScript (`strict: true`)

Eigenaar werkt alleen via browser (tablet) — zie `docs/SETUP.md` (Fase 0).
