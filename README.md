# CodeSpace

A workspace for developers: projects, tasks, code snippets and notes in one IDE-style interface, with real role-based access.

**Live:** [codespace-five.vercel.app](https://codespace-five.vercel.app)

<!-- Add a screenshot here -->

## Features

- **Projects and tasks** with priority and status filters
- **Snippets and notes** as a personal knowledge base
- **Roles** — `ADMIN`, `MEMBER`, `GUEST`. Sessions are checked in `src/proxy.ts`; what a role may do is checked again inside every Server Action and Route Handler
- **Audit log** of workspace activity, including email delivery events from Resend (Svix-verified webhooks)
- **Dynamic OG images** at `/api/og`
- Light and dark themes

Lighthouse: Performance 90, Accessibility 100, TBT 178 ms — see [`PERFORMANCE.md`](PERFORMANCE.md).

## Stack

`Next.js 16` (App Router, Server Actions) `React 19` `TypeScript` · `PostgreSQL` `Prisma` · `Better Auth` · `Tailwind` `shadcn/ui` · `Zod` `React Hook Form` `Zustand` · `Resend` `React Email`

## Run locally

```bash
git clone https://github.com/neevrambhia06/codespace.git
cd codespace
npm install
cp .env.example .env
npx prisma migrate dev
npx prisma db seed
npm run dev
```

`.env`: `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `NEXT_PUBLIC_APP_URL`, `RESEND_API_KEY`, `RESEND_WEBHOOK_SECRET`.

The seed creates `admin@codespace.dev` and `guest@codespace.dev` (password `password123`) plus three members. New sign-ups start as `GUEST`; promote them with `npx prisma studio`.

## Docs

[`ARCHITECTURE.md`](ARCHITECTURE.md) · [`STATE_MANAGEMENT.md`](STATE_MANAGEMENT.md) · [`PERFORMANCE.md`](PERFORMANCE.md) · [`DEVELOPMENT.md`](DEVELOPMENT.md)
