# Buyer Leads App (SQLite demo scaffold)

This is a ready-to-run scaffold for the **Buyer Lead Intake** assignment using Next.js App Router, TypeScript, Prisma (SQLite), and Zod.

## Quick start (local)

1. Copy env:
   ```bash
   cp .env.example .env
   ```
2. Install:
   ```bash
   npm install
   ```
3. Run Prisma migrate to create SQLite DB:
   ```bash
   npx prisma migrate dev --name init
   ```
   (This will create `dev.db` in the project root.)
4. Start dev server:
   ```bash
   npm run dev
   ```
5. Open http://localhost:3000

## Notes
- This scaffold uses a **demo ownerId** (`demo-user-id`) in API routes. Replace with proper auth (NextAuth/Supabase) for real use.
- Validation rules are implemented with Zod in `src/lib/validators/buyer.ts` and used both server & client.
- CSV import/export endpoints are not fully implemented in this scaffold — they are left as an exercise but the validators and database schema are present.
- Unit test example included under `tests/validators.test.ts`.

## What to do next
- Add authentication and replace the demo owner id.
- Implement CSV import endpoint with PapaParse server-side and transactional inserts.
- Add UI polish, tag typeahead, and rate-limiting middleware for production.
