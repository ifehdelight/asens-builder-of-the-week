# Contributing to ASENS Builder of the Week

Thanks for helping build the official launchpad and showcase of ASENS, FUTA Chapter (Software Engineering). Contributions of code, documentation, design, and testing are all welcome.

This guide covers local setup, the checks to run before opening a pull request, and the project's secrets and privacy rules. For the product overview, architecture, features, and API, see the [README](README.md).

## Ways to contribute

- **Code** — bug fixes, features, refactors, tests
- **Documentation** — README clarity, setup fixes, typos, missing explanations
- **Design/UI** — accessibility, responsive behaviour, visual polish within the existing design system
- **Testing** — reproducing bugs, running the end-to-end smoke test, reporting what breaks

New here? Start small: a documentation fix or a focused bug fix is a perfect first pull request. For anything substantial, open an issue first to agree on the approach with the maintainer — it saves you rework.

## Prerequisites

- **Git**
- **Node.js** (a current LTS release) with `npm`
- **Bun** — required for the database and test scripts: `db:push`, `db:seed`, `db:wipe`, and the e2e script invoke `bun` directly (see `package.json`). Dependencies are installed with `npm install`, as in the README.
- **Python 3 with Pillow** — only for generating the synthetic test ID card: `pip install Pillow`
- Deployment database is **PostgreSQL** (Neon in production, see `prisma/schema.prisma`), so local development needs a Postgres connection string. A free Neon database works well.

> ⚠️ **Next.js 16 note:** this project uses Next.js 16, which has breaking changes from earlier versions. Before changing app code, read the relevant guide in `node_modules/next/dist/docs/` (see also the note in `AGENTS.md`). Do not rely on older Next.js tutorials or memory.

## Local setup

1. Fork the repository on GitHub, then clone your fork and add the original as `upstream`:

   ```bash
   git clone https://github.com/<your-username>/asens-builder-of-the-week.git
   cd asens-builder-of-the-week
   git remote add upstream https://github.com/Resolutefemi/asens-builder-of-the-week.git
   ```

2. Create a branch off `main` (see [Branch and commit conventions](#branch-and-commit-conventions)).

3. Install dependencies:

   ```bash
   npm install
   ```

4. Create a `.env` file in the project root. **Never commit this file** (it is already git-ignored) and never paste real values into issues or pull requests.

   Required for local development:

   ```env
   DATABASE_URL="postgresql://USER:PASSWORD@HOST-pooler/neondb?sslmode=require&pgbouncer=true"
   DIRECT_URL="postgresql://USER:PASSWORD@HOST/neondb?sslmode=require"
   AUTH_SECRET="<generate with: openssl rand -hex 32>"
   ```

   Optional, depending on what you are testing:

   ```env
   CRON_SECRET=""        # only needed to call POST /api/cron/rollover locally
   ADMIN_MATRICS=""      # comma-separated matric numbers bootstrapped as directorate admins
   GEMINI_API_KEY=""     # enables Gemini vision ID verification; without it, the Tesseract OCR fallback is used
   GEMINI_MODEL=""       # optional model override (defaults to gemini-3-flash-preview)
   GITHUB_TOKEN=""       # optional; raises GitHub API rate limits for profile sync features
   CLOUDINARY_CLOUD_NAME=""   # only needed when testing the Cloudinary media path
   CLOUDINARY_API_KEY=""
   CLOUDINARY_API_SECRET=""
   ```

   Two database URLs are needed because Prisma uses the pooled endpoint for queries and the direct endpoint for migrations (see `prisma/schema.prisma`).

5. Push the schema to your development database:

   ```bash
   npm run db:push   # runs scripts/db-push.ts via Bun
   ```

6. Start the dev server and open <http://localhost:3000>:

   ```bash
   npm run dev
   ```

   The database starts empty on purpose: the first page load lazily creates the current week's active cycle, and accounts exist only after a real (or synthetic, see below) FUTA ID card is verified at `/verify`.

## Testing your changes

Run whichever checks apply to your change — and say in your PR which you ran:

| Change type | Checks |
|---|---|
| Documentation only | Proofread; verify every command/file path you mention exists |
| Any code change | `npm run lint` |
| App/API changes | `npm run build` |
| Behaviour verification | `bun scripts/e2e-test.ts` (34 checks: pages, verification, votes, comments, cron rollover, winner card, submissions) |

Notes:

- There is no `npm test` script; the e2e smoke test is the project's test suite. It needs the `.env` above and a running dev server. It skips the card-OCR checks when no synthetic card exists (next section).
- `npm run db:seed` loads an optional demo dataset (local exploration only — never seed a production database). `npm run db:wipe` deletes **all** students, projects, votes, comments, and media in the configured database and recreates the active week. Use it only on disposable development databases.

### Testing ID verification without a real card

Generate the canonical synthetic card (note the underscore filename — `scripts/make-test-id.py` with hyphens is a stale duplicate, not the one the README and e2e test use):

```bash
python3 scripts/make_test_id.py   # writes /tmp/test_id_card.png, matric SEN/21/4102
```

Then run the dev server, open `/verify`, and upload that image. The script needs Python 3 and Pillow; on systems without the script's preferred fonts it falls back to a default font. Synthetic cards are for local testing only — never commit generated cards or real student ID photos.

## Branch and commit conventions

- Branch from `main`: `docs/<short-description>`, `feat/<short-description>`, or `fix/<short-description>` (e.g. `docs/contributing-guide`).
- Use [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<optional scope>): <imperative summary>`

  ```
  docs: add contributor guide
  fix(verify): handle low-confidence OCR matric numbers
  feat(cycles): show week countdown on the launchpad
  ```

- Keep each pull request focused on one concern. Small, easy-to-review PRs get merged faster than large ones.
- Sync with upstream before opening a PR: `git fetch upstream && git rebase upstream/main` (or merge `upstream/main`).

## Opening a pull request

1. Push your branch to **your fork** and open the PR against `Resolutefemi/asens-builder-of-the-week:main`.
2. Fill in the description:
   - **What** changed and **why**
   - **How you tested it** (commands run, screenshots for UI changes)
   - Link the related issue, if any (e.g. `Closes #12`)
3. Expect review feedback — being asked for changes is normal and not a rejection. Update your branch and push again; the PR updates automatically.
4. A maintainer merges when the change is verified. Opening a PR does not guarantee it will be merged as-is; substantial changes should be discussed in an issue first.

## Code and design conventions

- Follow the patterns already used in nearby files (TypeScript, App Router, Prisma, Tailwind CSS 4, shadcn/Radix components, Phosphor icons). Consistency with the existing codebase beats introducing a new pattern in a small PR.
- The visual system is intentionally strict: true monochrome (`#000000` background) with the Liquid Glass materials defined in `src/app/globals.css`. Read the design-system section of the README before UI changes, and keep `prefers-reduced-motion` behaviour in mind.
- Prefer fixing the root cause over adding special cases, and avoid unrelated refactors in the same PR.
- New API routes should follow the existing conventions in `src/app/api/` (auth checks, validation, error responses).

## Secrets and privacy — non-negotiable

This repository is **public** and must stay key-free, including in git history:

- Never commit `.env`, generated ID cards, or any credential. If you accidentally commit a secret, do not push — rewrite the local commit and tell the maintainer immediately.
- Canonical production secrets live outside this repo (see the README's secrets policy). Never paste real keys into issues, PR descriptions, screenshots, or code comments.
- Student ID photos are processed in memory during verification and discarded; only the extracted name and matric number are stored. Keep it that way: never add code that persists card images, and never use a real student's card for testing — use the synthetic generator above.

## Getting help

- Open an issue with what you expected, what happened, your OS/Node/Bun versions, and the exact command/output. Small, well-described issues get fast answers.
- For anything substantial, ask before building — a five-line issue saves a wasted weekend.

Thanks again for contributing to a student-built platform for students.
