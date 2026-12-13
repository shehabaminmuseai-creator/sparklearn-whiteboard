# SparkLearn Deployment Plan

**Status: preparation only — SparkLearn is NOT deployed externally yet.**
Current live version is the Muse artifact `sparklearn` (demo profiles, no passwords, no payments). This plan turns it into a production web app.

Attribution: Mr. Shehab Amin — Maths Teacher · shehabamin1@gmail.com
Branding: sky blue `#0EA5E9`, bright orange `#F97316`. No school names/logos.

## 1. What exists today

- Muse artifact: Admin / Teacher-Author / Student-Reader dashboards, interactive books, per-page resources (clips, notes, images, voice, GeoGebra, videos), micro-objectives (watch → quiz → upload solution → AI grading → Teacher Shehab voice guidance), AI Training Studio, recorded-class extraction review, interactive whiteboard with SMART `.notebook` / Promethean `.flipchart` / `.iwb` / PowerPoint import.
- This repo: whiteboard HTML, product spec, GitHub tools notes.
- Known limits to fix in production: demo profiles without passwords, no payments, demo upload cap (~5 MB), extraction needs a transcript, voice/avatar needs consent samples + provider.

## 2. Target architecture

```text
Browser (students/teachers/admins)
   │  HTTPS
Next.js app (App Router, TypeScript, Tailwind)
   ├── Auth (email/password + optional Google) with role claims
   ├── API routes / server actions (all AI keys server-side only)
   ├── PostgreSQL (books, pages, objectives, quizzes, attempts, resources, training material, audit log)
   ├── Object storage (book files, clips, voice, GeoGebra, uploads, whiteboard exports)
   ├── Background jobs (transcription, extraction, AI grading, thumbnailing)
   └── AI endpoint (provider chosen by owner; keys in server env only)
```

Recommended stack: Next.js + PostgreSQL + Prisma, Auth.js or Supabase Auth, S3-compatible storage, a job queue (e.g. database-backed queue first; Redis/BullMQ when volume grows).

## 3. Hosting options compared

Costs are indicative ranges only — verify current pricing before committing; free tiers and prices change.

| Option | Shape | Indicative cost | Pros | Cons |
|---|---|---|---|---|
| **A. Vercel + Supabase** (recommended start) | Next.js on Vercel; Postgres/Auth/Storage on Supabase | Free tiers to start; paid roughly $20–50/month as usage grows | Fastest go-live, managed DB/auth/storage, backups included on paid plans, scales without server admin | Vendor coupling, egress/storage costs at scale, long AI jobs need a separate worker |
| **B. VPS + Docker** | One VPS running `docker-compose.yml` (app + Postgres + storage volume, reverse proxy with HTTPS) | Roughly $6–25/month for a small VPS + domain | Cheapest predictable cost, full control, data stays on your server, easy to move | You own updates, backups, security patching, uptime; single point of failure |
| **C. Cloud containers + managed DB** | App on a container platform, managed Postgres, S3 storage | Roughly $30–100+/month | Production-grade scaling and backups | Most setup complexity and cost for a first launch |

Recommendation: start with **A** for a pilot class; keep the Docker templates in this repo so **B** remains a portable fallback. Add a custom domain from day one so links never change.

## 4. Environment variables

Names only — real values go in the hosting provider's secret settings, never in git. See `.env.example`.

- App: `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_APP_NAME`
- Database: `DATABASE_URL`, `DIRECT_URL` (migrations)
- Auth: `AUTH_SECRET`, `AUTH_URL`, optional `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`
- Storage: `STORAGE_ENDPOINT`, `STORAGE_REGION`, `STORAGE_BUCKET`, `STORAGE_ACCESS_KEY_ID`, `STORAGE_SECRET_ACCESS_KEY`, `STORAGE_PUBLIC_BASE_URL`
- AI: `AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL`, `AI_BASE_URL` (if OpenAI-compatible), `TRANSCRIPTION_API_KEY` (if separate)
- Email: `EMAIL_FROM`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` (or provider API key)
- Payments (later, optional): `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
- Limits: `MAX_UPLOAD_MB`, `ALLOWED_UPLOAD_TYPES`

## 5. Database schema outline

- `users` (id, email, password hash via auth provider, display name, role: admin/teacher/student, status, created_at)
- `books` (id, title, subject, level, owner_id, status: draft/published/archived, cover_key)
- `book_pages` (id, book_id, order, title, content, source_file_key)
- `page_resources` (id, page_id, added_by, type: clip/note/image/voice/geogebra/video/document/link, storage_key or url, visibility, moderation_status)
- `micro_objectives` (id, page_id, title, order, video_key/url, voice_guidance_key)
- `quizzes` + `quiz_questions` (objective_id, type, prompt, options, correct answer, marks, feedback)
- `attempts` (student_id, objective_id, quiz score, solution upload key, ai_grade, ai_feedback, teacher_override, mastery, created_at)
- `annotations` (student_id, page_id, body, drawing_key, visibility)
- `training_material` (concept, spec code, tier, explanation, worked examples, misconceptions, traps, rubric, status: draft/approved, approved_by)
- `extraction_jobs` (source recording key/url, transcript, segments, extracted items, review_status, privacy_flags)
- `whiteboard_boards` (owner_id, page_id nullable, board_json_key, export keys)
- `subscriptions` (later: user_id, plan, stripe ids, status, period end)
- `audit_log` (actor_id, action, entity, entity_id, metadata, created_at)

Rules: every table carries `created_at`/`updated_at`; soft-delete user content; row-level checks in the API layer (and RLS if Supabase) so students only see published books and their own attempts.

## 6. Auth, roles and permissions

- Real accounts with email verification and password reset; optional Google sign-in.
- Roles: **Admin** (platform, approvals, moderation, user management), **Teacher/Author** (books, objectives, quizzes, rubrics, training material, extraction review), **Student/Reader** (read published books, annotate, attempt objectives, upload solutions, own resources).
- Server-side authorization on every API route — never trust the browser. Students cannot see drafts, other students' uploads, or answer keys.
- Parent view is not in SparkLearn today; add later as read-only if wanted (XperTutor already has it).
- Session cookies: HttpOnly, Secure, SameSite; rate-limit login and AI endpoints.

## 7. File storage

- Object storage (Supabase Storage or S3-compatible) with private buckets; serve files through short-lived signed URLs.
- Folders by type: `books/`, `pages/`, `clips/`, `voice/`, `geogebra/`, `solutions/`, `whiteboards/`, `recordings/`.
- Validate type/size server-side; raise the demo 5 MB cap deliberately (e.g. 25 MB documents/images, larger for teacher video via resumable upload).
- Virus-scan uploads where the platform allows; strip EXIF from student photos.
- GeoGebra: store `.ggb` files and/or embed links; never collect GeoGebra passwords.

## 8. AI integration

- One server-side AI endpoint abstraction (`AI_PROVIDER`/`AI_MODEL`) so the provider can change without rewriting features. Keys never reach the browser.
- Uses: summaries, adaptive quizzes, solution grading with rubric + teacher override, extraction from transcripts, Socratic hints.
- Guardrails: retrieve only teacher-approved training material; never invent citations, mark allocations or textbook pages; label AI-generated questions; teacher approval before publishing extracted material; log prompts/outputs for review (without student personal data where possible).
- Transcription: background job (e.g. Whisper-class service or local worker); extraction still enters the teacher review queue.
- Voice/avatar: only with explicit consent samples and a commercially suitable provider licence; recorded guidance remains the default.

## 9. Payments (later, optional)

- Free / Teacher $8/month / custom School-District, as in the current pricing page.
- Stripe Checkout + webhooks; entitlements checked server-side; no card data touches the app.
- Keep payments **off** for the pilot until auth, backups and support are proven.

## 10. Backups, security and student privacy

- Automated daily database backups with point-in-time recovery where available; weekly storage backup/export; test a restore before go-live and quarterly.
- HTTPS everywhere, security headers, dependency updates, least-privilege storage keys.
- Student data minimisation: collect only what teaching needs; flag student names/faces/voices in recordings for privacy review before any reuse; delete-on-request process; clear privacy notice for parents/schools.
- Audit log for admin/teacher actions; moderation queue for student-added resources.
- Secrets only in provider secret settings; `.env` is git-ignored; rotate keys if ever exposed.

## 11. Migration path from the Muse artifact

1. Export current SparkLearn data (books, pages, resources, objectives, quizzes, training material) as JSON from the artifact where available; otherwise re-seed the starter maths library from the spec.
2. Build the Next.js app against the schema above; import seed data with a one-off script.
3. Recreate demo users as real teacher/admin accounts; students self-register or are invited by class code.
4. Run pilot in parallel with the Muse version; switch links only after the checklist below passes.
5. Keep the Muse artifact as the demo/sandbox; production data lives only in the deployed app.

## 12. Go-live checklist

- [ ] Domain chosen and DNS pointed; HTTPS verified
- [ ] Hosting option chosen (A/B/C) and account created by owner
- [ ] Database created; migrations run; seed/import verified
- [ ] Auth: sign-up, verification, reset, role gating tested for all three roles
- [ ] Storage buckets private; signed URLs; upload limits/types enforced
- [ ] AI endpoint connected server-side; grading/hints tested; approval queue works
- [ ] Whiteboard opens, saves, exports; SMART/Promethean sample import tested
- [ ] Backups on; one restore tested
- [ ] Privacy notice + terms published; student-data deletion process documented
- [ ] Error monitoring and uptime check on
- [ ] Pilot class invited; feedback channel open
- [ ] Payments only if decided: Stripe live keys, webhook test, refund policy

## 13. Decisions needed from the owner

1. **Domain** — what address should SparkLearn live at?
2. **Hosting** — Vercel + Supabase (recommended start), VPS + Docker, or cloud containers?
3. **Auth provider** — Supabase Auth, Auth.js with own database, or Google-only sign-in?
4. **Payments** — off for pilot (recommended), or Stripe from day one?
5. **AI provider/model** — which endpoint and budget cap for grading/hints/transcription?
6. **Pilot scope** — which class/books first, and who approves extracted material?
