# Project Allocation System: plan.md

## Context
Academic departments need to allocate project teams to faculty guides. The system covers team formation, guide preferences, allocation, reviews, documents, marks and reports. Roles are Admin/HOD, Faculty (guide) and Student. Stack: **Next.js on Vercel + Supabase** (Postgres, Auth, Storage, RLS).

## Roles
- **Admin/HOD**: sets up batches and guides, approves allocations, views reports.
- **Faculty**: sets topic areas and capacity, accepts or rejects teams, reviews progress, gives marks.
- **Student**: forms a team, submits preferences, uploads documents, views marks and feedback.

## Stack mapping
- Supabase Auth replaces `users.password_hash`. A `profiles` table (id, email, role) links to `auth.users`.
- RLS enforces roles: students see only their team, faculty only their allocated teams, admin everything.
- Supabase Storage (private bucket, signed URLs) holds abstract, report and PPT files.
- Allocation runs as a Postgres function (`run_allocation`) in one transaction so a guide can't be overbooked.
- Next.js route handlers produce Excel (`exceljs`) and PDF (`pdfkit`) exports.

## Modules
1. Login and role-based access (middleware guards, `/admin`, `/faculty`, `/student`).
2. Student, faculty and batch management (CRUD + CSV import; accounts created server-side with the service-role key).
3. Team formation (2–4 members, one leader).
4. Topic proposal and guide preference (up to 3 choices).
5. Guide allocation: manual approval, or auto-allocation by preference and capacity.
6. Review scheduling and progress tracking (Review 1, 2, Final).
7. Document upload (abstract, report, PPT).
8. Marks and feedback entry by the guide.
9. Reports: guide-wise load, unallocated teams, final marks (Excel/PDF).

## Database
Spec tables plus additions:
- `profiles` (replaces users), `students`, `faculty`, `teams`, `team_members`, `guide_preferences`, `allocations`, `reviews`, `documents`.
- **Added `batches`** (year, semester, active flag), with `batch_id` on students, teams and allocations.
- Constraints:
  - Team size 2–4 enforced before submission (trigger).
  - One team per student per batch.
  - The leader must be a member of their own team.
  - Preference rank 1–3, unique per team, no duplicate guides.
  - One allocation per team.
  - `reviews.review_no` in (1, 2, 3 = final), with a `max_marks` per review type.
- Allocation statuses: pending → approved by admin; guide accepts or rejects; a rejection returns the team to the pool.

## Allocation logic
Spec version (greedy): go through teams in order, try rank 1, 2, then 3, assign if the guide has capacity. Leftovers go to the admin for manual assignment.

Recommended refinements (pending decision):
- **Round-by-round:** do all rank-1 requests first, then rank 2, then rank 3. This stops an early team's rank-3 pick from taking a slot another team wanted as rank 1.
- **Dry-run preview:** the admin reviews and edits the proposed allocation before committing.
- **Rejected-guide memory:** a guide who rejected a team is skipped for that team on re-run.
- **Later phase:** research-area matching as a tiebreaker.
- `lib/allocation.ts` is a pure function with unit tests, called by the Postgres RPC logic.

## Gaps found in the spec
Missing batch table, no team-size or leader enforcement, undefined allocation status values, no marks scale, and no rule for what happens after a guide rejects a team. All are covered above.

## Optional extras (later)
Notifications on allocation/accept/reject, audit log, review-deadline reminders, duplicate-topic warning.

## Open decisions
1. One department or several? **Decided: one department.**
2. Admin-created student accounts, or self-signup?
3. Plain greedy or round-by-round allocation?
4. Research-area matching now or later?
5. Marks: one scale for all reviews, or weighted for the final?

**Decided: defaults used** (one department, admin-created accounts, round-by-round with dry-run, research-area matching later, `max_marks` per review type).

## Files (when building)
`package.json`, `middleware.ts`, `.env.example`, `lib/supabase/{client,server,admin}.ts`, `lib/allocation.ts`, `lib/exports.ts`, `app/(auth)/login`, `app/admin|faculty|student/*`, `app/api/reports/[type]/route.ts`, `supabase/migrations/0001_init.sql`, `supabase/seed.sql`, `README.md`.

## Setup and deploy
Creating the Supabase and Vercel projects and setting env vars are outward-facing, so confirm before doing them. Build and test locally first.

## Verification
- Vitest unit tests for allocation: capacity respected, rank fallback, leftovers unallocated, deterministic order.
- Team-size validation tests (1 and 5 members rejected, 2–4 accepted).
- Local end-to-end walkthrough: batch → team → preferences → auto-allocation → guide accepts → marks → upload → Excel/PDF export.
- RLS checks: a student can't read another team, and a faculty member can't edit another guide's marks.
- `next build`, then a Vercel preview smoke test.
