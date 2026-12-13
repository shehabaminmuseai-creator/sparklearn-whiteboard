# SparkLearn + Maths Whiteboard

Interactive educational book app and local maths teaching whiteboard by **Mr. Shehab Amin — Maths Teacher**.

## Included now

- `whiteboard/index.html` — local teaching whiteboard: full-screen board, floating panels, pens/erasers, dotted/dashed lines, thickness control, shapes and nets, layers, gallery, GeoGebra access, PowerPoint import/export, recording controls and AI support.
- `docs/sparklearn-spec.md` — SparkLearn product specification: Admin, Teacher/Author and Student/Reader roles; resources on every book page; micro-learning objectives; video, quiz, uploaded solution, AI grading and Teacher Shehab voice guidance; AI Training Studio and recorded-class extraction.
- `docs/github-tools.md` — recommended open-source tools and licences.

## Deployment preparation

SparkLearn is **not deployed externally yet** — the live version runs inside Muse with demo profiles and no payments. This repo now contains the deployment-ready preparation package:

- `docs/DEPLOYMENT_PLAN.md` — target architecture (Next.js + PostgreSQL + auth + object storage), hosting options compared (Vercel + Supabase recommended to start, VPS/Docker fallback), environment variables, database schema outline, roles/permissions, file storage, AI integration, Stripe-later payments, backups, student privacy, migration path from the Muse artifact, go-live checklist and open owner decisions.
- `.env.example` — environment variable names only, no secrets.
- `Dockerfile` + `docker-compose.yml` — **templates** for the future Next.js app (app + Postgres + optional MinIO storage); not a tested running system yet.
- `docs/HANDOFF_FOR_OTHER_MUSE.md` — collaboration rules for a second Muse account (branch + pull request workflow, approval gates).
- `.gitignore` — keeps secrets, student data and recordings out of git.

Nothing here has been pushed or deployed as part of this preparation; go-live waits for the owner's domain, hosting, auth and payments decisions.

## Safety

Run AI processing on a secure server/cloud. Keep API keys server-side, never in the browser or repository. Teachers and students can use any normal PC/browser. Require teacher approval before publishing AI-extracted training material.
