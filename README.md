# Furniture Store MVP

This repository contains a minimal MVP internet-shop for furniture:
- Next.js + TypeScript + Tailwind CSS frontend (with API routes)
- Prisma + PostgreSQL schema and migrations
- Supabase-friendly hooks for Storage/Auth (configurable)
- Stripe test integration (webhook sample)
- Docker & docker-compose for local Postgres
- Seed script to create sample products

Paths:
- `frontend/` - Next.js app
- `prisma/` - Prisma schema & seed
- `docker-compose.yml` - local Postgres

See `frontend/README.md` for frontend-specific setup and commands.

**Download**: `furniture-store.zip` (attached in this workspace)


# Updates in this ZIP
This updated version adds:
- Cart (localStorage) + /cart page
- NextAuth Credentials auth (pages/api/auth)
- Admin UI (pages under /admin) — login, list, create product
- Stripe Checkout demo integration (server API /api/checkout)
- Jest unit test for cart and Playwright e2e test
- Seed creates admin user with password from env `ADMIN_PASSWORD` (default AdminPass123!)

Run tests:
- Unit: `pnpm test`
- E2E: `pnpm e2e` (ensure dev server is running)
