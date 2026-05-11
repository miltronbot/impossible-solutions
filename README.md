# Impossible Solutions

AI-leveraged software that turns hard, expensive workflows into one-click automations.

## How to run this

```bash
pnpm install
pnpm dev
```

Then open http://localhost:3000.

## Other commands

- `pnpm build` — production build
- `pnpm lint` — ESLint
- `pnpm typecheck` — TypeScript without emit
- `pnpm format` — Prettier write
- `pnpm format:check` — Prettier check (CI uses this)

## Environment

Copy `.env.example` to `.env.local` and fill in values. Real secrets live in Vercel
project env vars (Production / Preview / Development) — never commit them.

## Stack

See [STACK.md](./STACK.md).
