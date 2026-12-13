# Handoff for the Other Muse — SparkLearn

You are collaborating with another Muse account and the owner, **Mr. Shehab Amin — Maths Teacher**, on SparkLearn, an interactive educational book app.

## Read first

1. `README.md`
2. `docs/sparklearn-spec.md` — product specification
3. `docs/DEPLOYMENT_PLAN.md` — production plan and open decisions
4. `docs/github-tools.md` — recommended tools and licences

## Current state (December 2026)

- Live version is a Muse artifact (`sparklearn`): Admin / Teacher-Author / Student-Reader, interactive books with per-page resources, micro-objectives, AI Training Studio, recorded-class extraction review, whiteboard with SMART/Promethean import. Demo profiles, no passwords, no payments.
- This repo holds the whiteboard HTML, spec and deployment preparation. **Nothing is deployed externally yet.**
- Branding: sky blue `#0EA5E9`, bright orange `#F97316`. Institution-neutral: no school names or logos.

## Collaboration rules

- Work on a branch named `claude-b/<short-topic>`; never push directly to `main`.
- Open a pull request for every change; the owner approves merges.
- Keep changes small and described; state what was tested and what was not.
- Never commit secrets, `.env` files, API keys, student data, recordings with student names/faces/voices, or large media. `.env.example` carries names only.
- AI keys stay server-side; never put a key in browser code or in this repo.
- Teacher approval is required before publishing AI-extracted training material, generated voice, or avatar content. Voice/avatar likeness needs explicit consent samples.
- Never invent citations, past-paper references, mark allocations or textbook pages. Label AI-generated questions as such.
- Respect licences of any added library; note licence and attribution in the PR. CC BY-SA material: internal use is fine, republishing adapted text in a paid product needs attribution + share-alike.
- Preserve existing content and role permissions unless a named bug requires a change; students must never see drafts, answer keys or other students' uploads.

## Next steps (owner decisions pending)

Domain, hosting (Vercel + Supabase recommended), auth provider, payments on/off, AI provider/budget, pilot scope. See `docs/DEPLOYMENT_PLAN.md` §13. Do not deploy or buy anything without the owner's explicit go-ahead.
