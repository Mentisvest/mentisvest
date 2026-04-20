# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Artifacts

### Mentisvest (`artifacts/mentisvest`)

- **Kind**: React + Vite SPA
- **Preview path**: `/`
- **Description**: Skill marketplace where experts invest skills in startups for Skill Tokens (future equity/revenue share).
- **Persistence**: `localStorage` (no backend needed)
- **Brand**: Instrument Serif + Syne fonts, Emerald #1a5c3a, Gold #c8a84b, Cream #f5f0e8, Ink #0a0a0f

### Pages
- `/` — Marketplace: grid of project cards with "Invest My Skills" CTA
- `/dashboard` — Founder Dashboard: post new projects with a validated form
- `/wallet` — Investor Wallet: total tokens earned + investment history

### Features
- Skill-to-Equity Calculator modal: `(Rate × Hours) × Multiplier = Skill Tokens`
- LocalStorage persistence for projects and user wallet
- 6 seeded sample projects on first load

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
