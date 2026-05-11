# Stack

The substrate Impossible Solutions builds on. Smallest viable footprint, vendor-first.

## Decisions

| Layer              | Choice                                                                       | Why                                                                                                                                                                     |
| ------------------ | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| App / frontend     | Next.js 16 (App Router) + TypeScript + Tailwind CSS v4                       | Default for fast product iteration. React server components let us co-locate LLM calls with the UI without standing up a separate API.                                  |
| Hosting / deploy   | Vercel                                                                       | Zero-config Next.js, instant preview deploys per PR, edge runtime when needed.                                                                                          |
| Package manager    | pnpm                                                                         | Fast, strict, fewest surprises. Vercel supports it natively.                                                                                                            |
| Lint / format      | ESLint (via `eslint-config-next`) + Prettier                                 | Standard, low-config, IDE support out of the box.                                                                                                                       |
| Python (data / ML) | uv-managed, lint with ruff                                                   | When we add Python (data, scrapers, scripts), uv is the fast/modern toolchain. Ruff is the format+lint default. Not installed yet — added only when first Python lands. |
| LLM                | Anthropic Claude SDK (`@anthropic-ai/sdk`)                                   | Default per company AGENTS.md. Production model `claude-opus-4-6`, cheap calls `claude-haiku-4-5`. Re-check IDs when used — Anthropic ships new ones.                   |
| Auth               | Deferred. Will use a vendor (Clerk, Supabase Auth, or NextAuth) when needed. | No customer data yet.                                                                                                                                                   |
| Storage            | Deferred. Vercel Postgres or Supabase first when needed.                     | No persistence requirement yet.                                                                                                                                         |
| Observability      | Deferred. Will add Vercel Analytics + Sentry before first launch.            | No traffic yet.                                                                                                                                                         |
| CI                 | GitHub Actions — typecheck + lint on PR                                      | Cheap, native to the repo. Vercel handles build/deploy itself.                                                                                                          |
| Secrets            | Vercel project env vars (Production / Preview / Development)                 | Never committed. `.env.example` documents required keys. Local dev uses `.env.local` (gitignored).                                                                      |

## Repo Layout

```
.
├── src/app/          # Next.js App Router routes
├── public/           # Static assets
├── .github/workflows # CI
├── STACK.md          # this file
├── README.md         # how to run
├── .env.example      # required env vars (no secrets)
└── package.json
```

When Python lands, it goes in `python/` with its own `pyproject.toml` and `uv` lockfile. The Next.js app stays at the repo root for Vercel's default settings.

## Deviations from defaults

None. Stack matches the defaults in [AGENTS.md](./AGENTS.md) (the agent operating instructions).

## How to change this

Stack changes after the first product ships are a one-way door and require CEO review (see AGENTS.md). Pre-product, edit this doc with a brief rationale and ship.
