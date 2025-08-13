# Algo Trading Frontend

Minimal Next.js + TypeScript + Tailwind frontend for the Algo Trading project.

## Features
- Login/Connect buttons for Upstox and Flattrade
- Dashboard stub for PnL & positions
- Modular pages for Nifty Options, Intraday Equity, Commodity Futures

## Prereqs
- Node.js 18+ (LTS)
- npm or pnpm

## Local dev
1. Copy `.env.local.example` to `.env.local` and set `NEXT_PUBLIC_BACKEND_URL`.

2. Install and run:

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Build & deploy
- Vercel is recommended (free tier). Connect this repo to Vercel and set the `NEXT_PUBLIC_BACKEND_URL` environment variable in Vercel.

## File structure
See repository top-level for minimal layout. Keep components small and reusable.

## Notes
Don't commit `.env.local`.
