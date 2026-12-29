# Global KYC & AI Review Workbench

A production-oriented React 19 + Next.js App Router portfolio project demonstrating global multi-region dynamic compliance forms, AI-assisted pre-screening with human-in-the-loop approval gates, and high-reliability frontend testing.

## Architecture Highlights (Planned Roadmap)

1. **Multi-Region Dynamic Schema Form Engine**: Region-aware field schemas (`HK` / `SG` / `EU` / `MENA-RTL`), Zod conditional validation, draft persistence, and resilient file upload with concurrency control.
2. **AI Pre-Screening & Dual Approval Gate**: Streaming SSE risk summary rendering, DOMPurify safe HTML sanitization, PII client-side masking, and mandatory human confirmation before state mutation.
3. **Reliability & Quality Guardrails**: Finite state machine for complex review edge cases, race-condition cancellation (`AbortController`), Vitest unit test suite, and Playwright E2E regression tests.

## Target Tech Stack

- **Frontend**: React 19, Next.js (App Router), TypeScript, Tailwind CSS
- **State & Data**: TanStack Query (React Query), Zustand, Zod
- **Quality**: Vitest, Playwright, ESLint
