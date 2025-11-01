## Accounting System Next.js Foundation

This repository hosts the Next.js 14 rebuild of the Egyptian Construction Accounting System. It follows the enterprise migration plan to deliver server-rendered performance, centralized authentication, and a consistent Tailwind/shadcn design system.

## Prerequisites

- Node.js 18.18+ or 20+
- npm 10+
- Supabase project credentials for the new environment

## Environment Variables

Copy `.env.example` to `.env.local` and fill in your Supabase credentials:

```bash
cp .env.example .env.local
# then edit .env.local
```

Required keys:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`

## Install Dependencies

```bash
npm install
```

## Available Commands

```bash
npm run dev         # Start local dev server
npm run build       # Production build
npm run start       # Run the compiled app
npm run lint        # ESLint with Next.js rules
npm run type-check  # TypeScript strict checks
```

Run `npm run dev` and open http://localhost:3000 to verify the foundation is working.

## Next Steps

This branch (`feature/phase-1-foundation`) continues Phase 1 of the migration plan. Upcoming tasks include:

1. Configuring Supabase client middleware.
2. Establishing shared UI primitives with Tailwind + shadcn.
3. Preparing database migration scripts.

Refer to `ENTERPRISE-PLAN-Complete-Execution-With-AI-Agents (1).md` for the full timeline and deliverables.
