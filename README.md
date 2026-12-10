# PocketOS API

Backend API for **PocketOS** — an offline-first personal finance & life-management platform featuring multi-wallet tracking, delta sync, collaborative Family Saving / Team Funds, cloud receipt backup, and a Gemini-powered AI assistant.

## Tech Stack

- **Framework**: [NestJS v12](https://nestjs.com/) (ESM, Express adapter) + TypeScript 6
- **Database & ORM**: PostgreSQL + [Drizzle ORM](https://orm.drizzle.team/) (`@nestjs/drizzle`, `pg`, `drizzle-kit`)
- **Cache & Rate-Limit Store**: Redis via [`ioredis`](https://github.com/redis/ioredis)
- **Authentication & RBAC**: `@nestjs/authentication`, `@nestjs/authorization` (JWT Access/Refresh + Google OAuth)
- **Validation**: [Zod](https://zod.dev/) (NestJS 12 `StandardSchemaValidationPipe`)
- **AI Engine**: Google Gemini API (`@google/genai`)
- **Object Storage**: Cloudflare R2 / S3-compatible (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`)
- **API Docs & Observability**: `@nestjs/swagger`, `@nestjs/terminus`
- **Security & Performance**: `helmet`, `compression`, `@nestjs/throttler`
- **Testing & Tooling**: Vitest, Supertest, `oxlint`, Prettier

## Prerequisites

- **Node.js** v22+
- **PostgreSQL** 16+
- **Redis** 7+

## Getting Started

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Configure environment variables**

   Copy `.env.example` to `.env` and fill in your local credentials:

   ```bash
   cp .env.example .env
   ```

3. **Run the application**

   ```bash
   # development (watch mode)
   npm run start:dev

   # standard start
   npm run start

   # production
   npm run build
   npm run start:prod
   ```

## Scripts

| Command | Description |
| :--- | :--- |
| `npm run build` | Compile TypeScript via Nest CLI |
| `npm run start:dev` | Start dev server with file watching |
| `npm run lint` | Run `oxlint --type-aware` on `src/` and `test/` |
| `npm run format` | Format `src/` and `test/` with Prettier |
| `npm test` | Run unit tests with Vitest |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run test:cov` | Run unit tests with coverage |
| `npm run test:e2e` | Run end-to-end tests (`vitest.config.e2e.ts`) |

## Core Architecture & Modules

- **Auth & Sessions**: JWT access + long-lived refresh tokens, Google OAuth, and guest-to-user merge support for offline-first clients.
- **Delta Sync (`/sync/push`, `/sync/pull`)**: Incremental offline-first synchronization using `updated_at` and soft-delete (`deleted_at`) timestamps.
- **Personal Finance & Life OS**: Wallets, transactions, budgets, tasks, habits, goals, and net-worth tracking.
- **Family Saving & Team Fund**: Shared pools with role-based permissions (`Admin`, `Member`), contribution tracking, audit logs, and real-time updates.
- **AI Assistant**: Natural language expense/task parsing, financial insights, and per-user daily quota enforcement via Redis.
- **Receipt Storage**: Pre-signed upload/download URLs backed by Cloudflare R2.
- **Exchange Rates**: Scheduled daily currency rate updates (`@nestjs/schedule`) cached in Redis.

## Project Conventions

- **ESM-only**: Relative TypeScript imports must end in `.js` (e.g., `import { AppModule } from './app.module.js'`).
- **Vitest**: Unit tests live beside source files as `*.spec.ts` and use `vi.fn()` for mocks.
- **No `__dirname`**: Use `import.meta.dirname` where directory paths are needed.
