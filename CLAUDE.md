# CLAUDE.md — Unlockd Vaults

## What this project is

Unlockd Vaults is a creator monetisation platform. Creators sell access to
gated content ("vaults"); buyers pay to unlock. The platform takes a **15%
fee** on transactions.

**Positioning: strictly non-NSFW.** This is a hard product constraint, not a
preference — it exists to stay compatible with Stripe's acceptable use policy.
Never suggest, scaffold, or add features that would push the product toward
adult content. If a requested feature has NSFW implications, flag it instead of
implementing it.

## Tech stack

- **Frontend:** <!-- TODO: confirm — e.g. React + Vite, or plain HTML/CSS/JS -->
- **Backend / data:** Firebase (Auth + Firestore + Storage)
- **Payments:** Stripe (Checkout + Connect for creator payouts)
- **Hosting:** <!-- TODO: confirm — e.g. Firebase Hosting, Vercel, Netlify -->
- **Landing page:** currently a single self-contained HTML file, acts as the
  marketing front door. Keep it dependency-free and fast unless there's a
  strong reason to change that.

Previously prototyped in Lovable; the project has since moved to being built
directly with Claude Code. Don't reintroduce Lovable-specific patterns or
generated scaffolding.

## Repo structure

<!-- TODO: fill in once the structure settles. Example:
/                 landing page (index.html)
/app              application code
/functions        Firebase cloud functions
/docs             product notes
-->

## Commands

<!-- TODO: fill in as they exist. Example:
npm run dev       start local dev server
npm run build     production build
npm run lint      lint
npm test          run tests
-->

## How I want you to work

- **Small, reviewable changes.** One feature or fix per branch/PR. Do not
  refactor unrelated files in the same change.
- **Explain as you go.** I'm building my technical skills — when you make a
  non-obvious choice (data model, auth flow, error handling), add a short note
  in the PR description explaining *why*, in plain language.
- **Ask before big architectural decisions.** Don't silently pick a new
  library, database pattern, or auth approach. Propose it first.
- **No secrets in the repo.** All keys go in environment variables. Never
  commit `.env`, Firebase service account JSON, or Stripe keys.
- **Money logic gets extra care.** Anything touching the 15% fee, payouts, or
  Stripe webhooks: be explicit about rounding, currency (GBP minor units), and
  idempotency. Never guess — ask.

## Conventions

- <!-- TODO: e.g. TypeScript preferred, functional React components, 2-space indent -->
- Prefer clear, boring code over clever code.
- Descriptive names over short ones.
- Comments explain *why*, not *what*.

## Security & compliance notes

- Firestore security rules must be written for every new collection — never
  leave a collection world-readable or world-writable.
- Stripe webhook endpoints must verify signatures.
- Creator payouts must go through Stripe Connect, not manual transfers.
- Content uploads need type/size validation and should not be publicly
  accessible without a valid unlock record.

## Out of scope / do not do

- NSFW features or anything that weakens content policy enforcement.
- Adding analytics or third-party scripts to the landing page without asking.
- Changing the fee model (15%) without an explicit instruction.
