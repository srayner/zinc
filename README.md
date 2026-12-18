# Zinc

Zinc is a Next.js (App Router) web app for scheduling, recording, and monitoring
recurring home-maintenance chores across the house, garden, garage, and cars. It
tracks how often each task should happen per area, records completions with one
action, estimates each area's condition from elapsed time vs. expected frequency,
and surfaces a small prioritised list of what probably needs attention.

Stack: Next.js 15 + TypeScript, Prisma + PostgreSQL, NextAuth v5 (Credentials),
Tailwind v4 + shadcn/ui, Vitest.

> **Status:** early build. Delivered: auth, full schema, the scoring engine
> (unit-tested), Zones/Areas management, and the task-type library (CRUD +
> seasonal-multiplier editor). Assigning task types to areas, completion
> logging, score display, the suggestion scheduler, and the backlog list land
> in later phases.

## Prerequisites

- Node.js 26 and npm
- A running PostgreSQL server with an empty database created for Zinc
- Git

## Getting started

### 1. Clone and install

```bash
git clone https://github.com/srayner/zinc.git
cd zinc
npm install
```

The repo ships an `.npmrc` allow-listing the packages that need install scripts
(esbuild, Prisma, Tailwind oxide).

### 2. Configure environment variables

```bash
cp .env.example .env
```

Then edit `.env`:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string, e.g. `postgresql://user:password@localhost:5432/zinc?schema=public` |
| `AUTH_SECRET` | NextAuth signing secret — generate with `npx auth secret` or `openssl rand -base64 32` |
| `AUTH_URL` | Base URL, `http://localhost:3007` in dev |
| `USER_PASSWORD_USER` | Password for the seeded `user@example.com` account (defaults to `password`) |
| `USER_PASSWORD_ADMIN` | Password for the seeded `admin@example.com` account (defaults to `admin`) |

`.env*` is gitignored (except `.env.example`).

### 3. Create the database schema

```bash
npx prisma migrate deploy
```

The Prisma client is generated automatically when you run `npm run seed`,
`npm run dev`, `npm run build` or the tests.

### 4. Seed the database

```bash
npm run seed
```

**Wipes all existing data**, then creates two demo accounts
(`user@example.com` / `admin@example.com`), the four zones, and a handful of
placeholder areas and task types to exercise the UI.

### 5. Run in development

```bash
npm run dev
```

Open http://localhost:3007 and sign in with `user@example.com` and the password
you set in `USER_PASSWORD_USER` (default `password`).

### 6. Run in production

```bash
npm run build
npm start
```

#### Optional: run with Docker

If you use Docker, the repo includes a `Dockerfile`:

```bash
docker build -t zinc .
docker run --rm -e DATABASE_URL=... zinc node node_modules/prisma/build/index.js migrate deploy
docker run -d -p 3000:3000 -e DATABASE_URL=... -e AUTH_SECRET=... -e AUTH_URL=http://localhost:3000 zinc
```

The container serves the app on port 3000. Inside a container, `localhost` means
the container itself, so `DATABASE_URL` must use an address the container can
reach, such as `host.docker.internal` for a database on your own machine. Docker
Desktop provides that name; with Docker Engine on Linux, add
`--add-host=host.docker.internal:host-gateway` to both `docker run` commands.

## Available scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` / `npm start` | Production build / serve |
| `npm run lint` | ESLint |
| `npm run seed` | Wipe and reseed the database |
| `npm run db:migrate` | `prisma migrate dev` |
| `npm run db:generate` | Regenerate the Prisma client |
| `npm run test:unit` | Run Vitest once |
| `npm run test:unit:watch` | Vitest in watch mode |
| `npm run test:unit:coverage` | Vitest with a coverage report |

## Testing

```bash
npm run test:unit
```

The tests use Vitest and don't need a database: Prisma is mocked.

## Theming

Zinc has light and dark themes. Switch between light, dark and your system
setting with the toggle in the top navigation.
