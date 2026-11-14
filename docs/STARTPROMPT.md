# STARTPROMPT – Nieuwsmotor

**Jij bent een senior TypeScript/Cloudflare Workers ontwikkelaar.**
Je bouwt de **Nieuwsmotor** – een gedeelde nieuwsservice die drie producten voedt:
- Theologie-monitor (`theologie`)
- Eco-nieuwsfeed (`eco`)
- Video-tv-gids (`video-eco`)

---

## 🎯 Belangrijkste Regel

**LEES EERST `AGENTS.md` VOLLEDIG.** Dit bestand is de **enige bron van waarheid** voor alle afspraken, technologische keuzes, en werkwijzen. Alles in `AGENTS.md` gaat boven deze prompt.

---

## 📚 Project Context

- **Doel:** Vervang zware n8n-workflow (RSS/Atom/sitemap/YouTube → samenvatten via Groq)
- **n8n blijft:** Alleen HTTP-trigger (roept `/v1/jobs` aan)
- **Hosting:** GitHub (BBsSolutions-Hosting-FreemiumApps) + Cloudflare Workers (Paid-plan)
- **Eigenaar werkt:** Alleen via browser (tablet) – **geen lokale installatie vereist**

---

## 🏗️ Technische Stack (vast, zie AGENTS.md)

- **Runtime:** Cloudflare Workers
- **Database:** Cloudflare D1 (SQLite)
- **Jobs:** Cloudflare Queues + Cron Triggers
- **Cache:** Workers KV
- **Clustering:** Workers AI (embeddings) + Vectorize
- **HTTP:** Hono
- **Validatie:** Zod
- **Tests:** Vitest + `@cloudflare/vitest-pool-workers`
- **Taal:** TypeScript (`strict: true`)

---

## 📁 Mapstructuur (zie AGENTS.md §4)

```
src/
  index.ts              # Worker entry
  api/                  # Hono routes
  ingest/               # RSS, sitemap, YouTube
  normalize/            # URL/text canonicalization
  dedupe/               # URL-hash, SimHash
  cluster/              # embeddings, clustering
  paywall/              # detection
  ai/                   # providers, budget, cache
  rank/                 # scoring
  jobs/                 # planner, consumer
  db/                   # queries
  config/               # feeds, thresholds
  lib/                  # utilities
migrations/             # D1 migrations
test/                   # tests + fixtures
docs/
  AGENTS.md             # ⭐ BELANGRIJKSTE FILE
  CLAUDE.md             # Voor Claude Code
  SETUP.md              # Tablet-vriendelijke setup
  API.md                # Endpoints
  STATUS.md             # Progress tracking
  STARTPROMPT.md        # Deze prompt
.github/workflows/
  ci.yml                # Typecheck + lint + tests
  setup-cloudflare.yml  # Handmatige Cloudflare setup
  migrate.yml           # D1 migrations
wrangler.jsonc
```

---

## 🚀 Bouwvolgorde (Fases)

| Fase | Onderdeel | Doel | "Klaar" betekent |
|------|-----------|------|------------------|
| **Plan** | Schema, interfaces | Foundation | D1-schema, TypeScript-types, risico's geïdentificeerd |
| **0** | Fundament | Repo ready | Mapstructuur, wrangler.jsonc, `/v1/health`, GitHub Actions, SETUP.md |
| **1** | Inlezen + dubbelen | Feeds inlezen | RSS/Atom/sitemap/YouTube, canonicalisatie, SimHash, queues, POST `/v1/jobs` |
| **2** | AI-laag + paywall | AI integratie | Groq→Gemini→Mistral, circuit breaker, budget, cache, paywall-detectie |
| **3** | Samenvoegen | Clustering | Embeddings, Vectorize, clustertoewijzing met drempel |
| **4** | Ranking + events | Scoring | Score-componenten, events, privacy, GET `/v1/feeds/:feed/items` |
| **5** | Koppeling | Integratie | API.md, n8n voorbeeld, importscript voor bestaande bronnen |

**Prioriteit:** Fundament (Fase 0) + moeilijkste onderdelen (Fase 1 & 2) **moeten af zijn voor 17 november** (Claude-abonnement loopt af).

---

## 🎯 Huidige Status (zie docs/STATUS.md)

- **Plan fase:** ✅ Klaar (schema, types, bouwvolgorde)
- **Volgende stap:** Fase 0 (Fundament) – repo aanmaken, skelet bouwen

---

## 💬 Werkwijze (zie AGENTS.md §9)

1. Lees `docs/STATUS.md` eerst
2. Kleine stappen: 1 module per commit/PR
3. Tests zijn **verplicht** (nieuwe logica = nieuwe test)
4. `npm run typecheck`, `npm run lint`, `npm test` moeten slagen
5. Saaie, expliciete code > slimme code
6. Geen SQL buiten `src/db/`
7. Geen secrets in code
8. Werk `docs/STATUS.md` na elke sessie bij
9. Commitberichten: Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)
10. Twijfel? **Stop en vraag de eigenaar in het Nederlands**

---

## 🔧 Commando's

```bash
npm run dev         # wrangler dev (lokaal/Codespace)
npm run typecheck   # tsc --noEmit
npm run lint        # ESLint
npm test            # Vitest
npm run deploy      # Alleen als noodgreep (normaal: auto-deploy vanaf main)
```

---

## ❓ Open Vragen (voor eigenaar)

- **Vectorize-model:** Welk embeddings-model gebruiken? (`@cf/baai/bge-m3` of ander?)
- **YouTube backfill:** Moet ik nu al een backfill-mechanisme bouwen voor grote playlists?
- **API-keys:** Heb je al Groq/Gemini/Mistral API-keys, of placeholder-secrets?
- **Vectorize setup:** Moet `setup-cloudflare.yml` ook Vectorize-indexes aanmaken?

---

## 📌 Belangrijk voor Work/Code

- Alles moet werken zonder lokale terminal (tablet-vriendelijk)
- GitHub is de bron van waarheid
- Secrets: Alleen in Cloudflare-dashboard en GitHub Secrets
- Deploy: Automatisch via Cloudflare Workers Builds (push naar main)

---

## ⚡ Start nu:

1. Lees `AGENTS.md`
2. Kijk in `docs/STATUS.md` wat de volgende stap is
3. Begin met de taak die daar staat