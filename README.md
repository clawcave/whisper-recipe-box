# Whisper Recipe Box

A cozy, audio-free “listening” recipe organizer where you add recipes and tag them with mood, time, and difficulty, then the app generates a short cooking “whisper plan” (step-by-step checklist) tailored to your available time. Browse with fast filters, a playful shuffle button, and a cooking mode that shows one step at a time with big controls and timers for steps you mark as timed. Everything is client-side with localStorage, built as a React + Vite SPA using Tailwind and shadcn/ui cards, tabs, dialogs, and toasts.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
