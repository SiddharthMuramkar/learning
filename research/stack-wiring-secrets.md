# How Vercel, Neon, Clerk and secrets connect across local, preview and production

Research for issue #5 (part of map #1). Researched 2026-12-02 against official Vercel, Neon, Clerk, Drizzle, Prisma, Next.js and GitHub docs. Every claim has a numbered source at the end. Where a doc is silent and I am inferring, the text says **(inferred)**.

## TL;DR

- **Vercel's Environment Variables page is the one place secrets live.** Each variable is scoped to Production, Preview and/or Development. Changing a value only reaches *new* deployments, so redeploy after a change [1][2].
- **You hardly type any keys yourself.** The Neon integration writes `DATABASE_URL` / `DATABASE_URL_UNPOOLED` [5][6]. The Clerk integration writes `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` / `CLERK_SECRET_KEY`: development-instance keys go to Development + Preview, production-instance keys go to Production [9]. AI Gateway needs **no key** on Vercel, because the AI SDK uses the project's OIDC token automatically [12][13].
- **Local work:** `vercel link` once, then `vercel env pull` writes `.env.local` (gitignored), then run plain `next dev`. Vercel itself says not to use `vercel dev` for Next.js [3][4]. Re-pull when keys change, and at least every 12 h if you use AI Gateway locally (the OIDC token expires) [13].
- **Previews get their own database.** Each Git branch pushed to Vercel gets a Neon branch `preview/<git-branch>`, a cheap copy-on-write clone. Its credentials are injected into that deployment only [5][6].
- **DB library: Drizzle ORM** on `node-postgres` with Vercel's `attachDatabasePool`. This is the setup Neon recommends for Vercel Fluid compute (the default) [7][8]. Migrations: `drizzle-kit generate` writes a SQL file you commit, and `drizzle-kit migrate` applies it. Locally you run it by hand. On Vercel it runs inside the build command, so every preview branch and production get migrated on deploy [6][10][11].
- **Deploys:** push a non-`main` branch and you get a Preview deployment. Merge to `main` and you get a Production deployment. Vercel does all building and hosting [14].
- **GitHub Actions** only *checks* code: typecheck, lint, unit tests on every PR. That needs no secrets, which suits a public repo, because fork PRs don't receive secrets [17]. Optionally, make production wait for those checks with Vercel Deployment Checks [15].

## The whole system, in one picture

```
 +------------------------- YOUR LAPTOP --------------------------+
 |  code you write --git push--> GitHub (public repo: CODE ONLY)  |
 |                                                                |
 |  .env.local  <-- `vercel env pull` -- Vercel "Development" vars|
 |  (gitignored)    (DB url for your dev branch, Clerk DEV keys,  |
 |                   short-lived AI Gateway OIDC token)           |
 |  `next dev` --> Neon branch "vercel-dev"  +  Clerk DEV users   |
 +----------------------------------------------------------------+
                               | every push / pull request
              +----------------+-----------------+
              v                                  v
   GitHub Actions (free: public repo)    VERCEL (builds + hosts the app)
   typecheck - lint - unit tests         +-----------------------------------+
   no secrets needed                     | ENV VARS = the only key vault     |
   pass/fail shown on the PR --(opt.)--> |  Production | Preview | Development|
                                         | (filled in by the Neon + Clerk    |
                                         |  integrations; AI needs no key)   |
                                         +-----------------------------------+
                                           build = migrate DB, then build app
              +----------------------------------+---------------------+
              v                                                        v
  PREVIEW deployment (any branch != main)            PRODUCTION deployment (main)
  private URL, only you can open it                  your own domain, Learners use it
    |- Neon branch  preview/<git-branch>               |- Neon "production" branch
    |   (instant copy of the parent branch)            |   (the real data)
    |- Clerk DEVELOPMENT instance (test users)         |- Clerk PRODUCTION instance
    '- AI Gateway (OIDC, no key) --> OpenAI            '- AI Gateway (OIDC) --> OpenAI
```

How to read it: **GitHub holds code, Vercel holds keys and runs the app, Neon holds data, Clerk holds login accounts.** Each of the three places the app runs (laptop, preview, production) reads its own set of keys, so it gets its own copy of the database and its own Clerk instance.

## Recommendation

1. **Create the Neon database through the *Neon-Managed* integration** ("Link Existing Neon Account" in the Vercel Marketplace, after signing up at Neon). Turn on **"Create a branch for your development environment"** and **"Automatically delete obsolete Neon branches"** [6]. Region `aws-us-east-1`, to sit next to Vercel's default function region `iad1` [5b].
   - Why this one over the *Vercel-Managed* integration: it gives your laptop its own `vercel-dev` database branch, so local experiments never touch real Learner data [6]. It also deletes preview branches when the Git branch is deleted [6][16]. The Vercel-Managed integration only cleans up when Vercel deletes the deployment, which by default can take ~6 months, and Neon's docs suggest a GitHub Action holding a `NEON_API_KEY` secret to fix that [16]. The Vercel-Managed docs also don't say which branch its Development variables point at **(inferred: probably the production branch)** [5].
   - Cost of this choice: Neon is billed separately from Vercel (the Vercel-Managed path would put it on the Vercel invoice) [5b].
2. **Add Clerk from the Vercel Marketplace** and connect it to the project. Keys sync automatically: the development instance goes to Development + Preview, the production instance to Production [9]. Plan a custom domain before launch, because a Clerk production instance can't run on `*.vercel.app` [10b][10c].
3. **Call GPT-6.2 through the AI SDK + Vercel AI Gateway**, with no `AI_GATEWAY_API_KEY` set. Deployments then authenticate with OIDC automatically [12][13]. If you want your own OpenAI account billed, add the OpenAI key under AI Gateway → BYOK (stored at team level, not as an env var) [12b]. (Model choice and SDK details belong to issue #3.)
4. **Database access: Drizzle ORM + `pg` Pool + `attachDatabasePool`**, migrations with `drizzle-kit generate` / `drizzle-kit migrate`. Set the Vercel build command to `drizzle-kit migrate && next build` (details below).
5. **GitHub Actions: one `ci.yml`** that runs typecheck, lint and unit tests on every PR and on pushes to `main`, with no secrets. Make those checks required before merging, and optionally add them as Vercel Deployment Checks.
6. **Local loop:** `vercel link` → `vercel env pull` → `npm run dev` (`next dev`). Add `.vercel/` to `.gitignore`. The existing `.env*` rule already covers `.env.local`.

---

## Detail

### 1. Vercel environment variables: one vault, three environments

- Env vars are key/value pairs kept outside the code and **encrypted at rest**. Each one targets one or more environments: **Production** (deployments from the production branch, usually `main`), **Preview** (every other branch), **Development** (local, downloaded with `vercel env pull`), plus optional custom environments [1].
- A Preview variable can be **scoped to one Git branch**, and a branch-specific value overrides the general Preview value [1].
- **Config vs Secret:** Secret values are write-only after saving. Use Secret for API keys, Config for non-sensitive values. Secrets are now allowed in Development too. Variables starting with `NEXT_PUBLIC_` are always stored as Config [1][2b][3].
- **Changes don't apply to running deployments.** "Changes to environment variables are not applied to previous deployments, they only apply to new deployments. You must redeploy" [2].
- Limit: 64 KB of env vars per deployment in total [1].
- Next.js inlines `NEXT_PUBLIC_*` values into the browser bundle **at build time**. Every other variable stays server-only [18]. So the Clerk *publishable* key is public by design, and `CLERK_SECRET_KEY` / database URLs must never get a `NEXT_PUBLIC_` prefix.
- Useful built-ins: `VERCEL_ENV` is `production`, `preview` or `development`, and `VERCEL_GIT_COMMIT_REF` is the branch name [19].

**Which keys does each integration write?**

| Service | How it gets in | Variables | Production | Preview | Development |
|---|---|---|---|---|---|
| Neon (Neon-Managed integration) | Marketplace, automatic | `DATABASE_URL` (pooled), `DATABASE_URL_UNPOOLED` (direct); optional `PGHOST`, `PGUSER`, … | production branch you pick | `preview/<git-branch>`, injected per deployment and not visible in settings | `vercel-dev` branch (if enabled) |
| Neon (Vercel-Managed alternative) | Marketplace, automatic | same, plus `NEON_PROJECT_ID`, legacy `POSTGRES_*` | production branch | `preview/<git-branch>` (if preview branching on) | if Development is ticked; branch not documented |
| Clerk | Marketplace, automatic | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | production instance (`pk_live_` / `sk_live_`) | development instance (`pk_test_` / `sk_test_`) | development instance |
| AI Gateway | built into Vercel, no integration | none on Vercel (OIDC `x-vercel-oidc-token` header per request); `VERCEL_OIDC_TOKEN` locally | OIDC | OIDC | `VERCEL_OIDC_TOKEN` from `vercel env pull`, valid 12 h |
| OpenAI direct (only if you skip AI Gateway) | you add it by hand | `OPENAI_API_KEY` (Secret) | manual | manual | manual |

Sources: Neon [5][6], Clerk [9][10b], AI Gateway [12][13][19].

Gotchas found in the docs:
- An integration connection that includes **Development cannot be marked Sensitive/Secret**, so the Development DB values are readable Config [2b]. Make sure they point at a dev branch, never at production (another reason for the `vercel-dev` branch).
- With the Vercel-Managed Neon integration, "Sensitive" is on by default. Sensitive values can't be read back or pulled; turn it off if you need to pull them [5].
- An existing `DATABASE_URL` in Vercel blocks the Neon-Managed integration from writing its own. Remove it first [6].
- A **non-empty `AI_GATEWAY_API_KEY` always wins over OIDC, even if it's invalid.** Leave it unset on Vercel if you want OIDC [13].

### 2. Local development: `vercel env pull` vs `vercel dev`

- `vercel link` connects the folder to the Vercel project and creates `.vercel/`. `vercel pull` also caches env vars under `.vercel/.env.$target.local`, so **gitignore `.vercel/`** [20][3c].
- `vercel env pull` writes the **Development** variables to `.env.local`. Run it again after changing variables on Vercel. If the file already exists, pulled values are merged in and local-only entries are kept. `VERCEL_OIDC_TOKEN` is always refreshed. For Secret variables that can't be read, the CLI keeps your local value or writes a placeholder [3].
- `vercel env pull --environment=preview --git-branch=<b>` pulls a preview branch's variables instead [3].
- `vercel env run -- next dev` runs the dev server with the variables fetched from Vercel **without writing a file** [3].
- `vercel dev` replicates Vercel's environment locally and loads Development variables into memory. But Vercel says: "If you're using a framework and your framework's Development Command already provides all the features you need, we do not recommend using `vercel dev`. For example, Next.js's Development Command (`next dev`) provides native support for Functions, redirects, rewrites, headers and more" [4][1]. **So use `next dev`.**
- Next.js loads `.env.local` automatically, but **not when `NODE_ENV=test`**. The load order is `process.env` → `.env.$(NODE_ENV).local` → `.env.local` → `.env.$(NODE_ENV)` → `.env` [18]. Tools outside Next.js (Drizzle Kit, test runners) need `@next/env`'s `loadEnvConfig` or `dotenv` to read `.env.local` [18][7].
- AI Gateway locally: the OIDC token from `vercel env pull` "is only valid for 12 hours … refresh by running `vercel env pull` again" [13].
- Neon's own CLI can do the same for the database alone: `neon checkout dev --create` makes a `dev` branch and writes its URLs into `.env.local` [7]. It isn't needed if the Neon-Managed integration's `vercel-dev` branch is on.

**Beginner workflow:**

```bash
npm i -g vercel        # once
vercel login           # once
vercel link            # once per clone
vercel env pull        # writes .env.local (re-run when keys change / every 12h for AI)
npm run dev            # = next dev
```

### 3. Neon branching per preview deployment

- Both Neon integrations create a Postgres branch `preview/<git-branch>` from the project's **default** branch when a preview deployment starts. Later deployments of the same Git branch reuse it [5][6].
- Branches are **copy-on-write**: they start with the parent's schema and data instantly, and only changes are stored [7].
- The branch's connection strings are injected into that one deployment via webhook. They override the Preview env vars and **don't appear in the Vercel env-var settings** [5][6].
- **Production can use a different branch from the default branch** (for example a protected `production` branch), chosen at connect time. Previews always branch from the *default* branch [5][6]. That choice decides what previews contain: a copy of production data, or a copy of a seeded dev branch.
- Every preview branch has its own compute, which counts toward the concurrently-active-compute limit. Computes scale to zero when idle [5][6].
- Cleanup: Neon-Managed deletes a branch when its Git branch is gone (checked on the next preview deployment). Vercel-Managed deletes it when the Vercel deployment is deleted, which takes 180 days by default on Pro and sometimes never because of retention exceptions. Neon's fix for that is a `neondatabase/delete-branch-action` workflow on PR close [6][16].
- Schema-only branches (no data copied) exist in beta, for when copying real data isn't acceptable [21].

**Watch out (inferred, from combining [5][6][9]):** if previews copy production data, the Learner rows in them hold *production* Clerk user IDs, but previews sign in against the Clerk *development* instance. You won't be able to log in as a real Learner on a preview. You can still create test users, and their rows land in the preview branch. If that matters later, make the Neon default branch a seeded non-production branch and point Production at a separate `production` branch [5][6].

### 4. How Next.js talks to Neon: driver vs Drizzle vs Prisma

**Connection method on Vercel.** Vercel's Fluid compute has been the default for new projects since 23 April 2025 [22][23]. With Fluid, Neon recommends "a standard Postgres TCP connection (for example, with the node-postgres package) and a connection pool", with `attachDatabasePool` from `@vercel/functions` so idle connections close before an instance suspends. Neon notes warm HTTP, WebSocket and TCP queries landed "within about 70 ms of each other", so either works [8][23]. Neon's recommended snippet:

```ts
// src/db/client.ts  (from Neon's "Connecting to Neon from Vercel" guide [8])
import { attachDatabasePool } from '@vercel/functions';
import { drizzle } from 'drizzle-orm/node-postgres';
import { Pool } from 'pg';
import * as schema from './schema';

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
attachDatabasePool(pool);
export const db = drizzle({ client: pool, schema });
```

**Pooled vs direct URL.** The app uses pooled `DATABASE_URL` (PgBouncer, transaction mode). Migrations use direct `DATABASE_URL_UNPOOLED`. Prisma Migrate even leaves an advisory lock stuck if run through the pooler [7][24].

| Option | What it is | Good for a beginner | Downsides |
|---|---|---|---|
| **Neon serverless driver** (`@neondatabase/serverless`) | Raw SQL over HTTP (`neon()`) or WebSockets (`Pool`) [25] | Tiny. Tagged-template SQL is injection-safe [25] | No schema, no types, **no migration tool**, so you write SQL and build migration tooling yourself. HTTP mode has no interactive transactions [25] |
| **Drizzle ORM + Drizzle Kit** | Schema written in TypeScript, SQL-like query builder; can run on `pg`, `neon-http` or `neon-serverless` [26] | Schema is plain TS, so editor autocomplete works. Generated migrations are readable `.sql` files you commit. Neon's Vercel guide and Next.js quickstart both use it [7][8][27] | Pre-1.0 (Neon pins 0.45 / Kit 0.31; 1.0 is in RC) [7]. You see more SQL concepts |
| **Prisma 7** | Own schema language (`schema.prisma`), generated client, `@prisma/adapter-neon` [24] | Very guided migrations (`migrate dev` / `migrate deploy`) | Extra steps: `prisma generate` after every schema change, separate `prisma.config.ts`, adapter setup. Must pin `@7` because `latest` points at a Prisma 8 prerelease [24] |

**Pick: Drizzle.** It's the default in Neon's Vercel docs [8], uses only TypeScript (no second schema language), and its migrations are plain SQL files that are easy to read in a PR. It also runs on `node-postgres`, which supports interactive transactions. Those are useful when a Check widget result and progress update must save together **(inferred)**.

### 5. How schema migrations run

Drizzle offers several flows: `push` (diff schema to DB, no files; "the best approach for rapid prototyping"), `generate` + `migrate` (versioned SQL files), runtime migrate, and others [10][11]. Recommended loop:

1. Edit `src/db/schema.ts`.
2. `npx drizzle-kit generate` writes `drizzle/0001_*.sql` without touching any database. **Commit it** [7][10].
3. `npx drizzle-kit migrate` applies pending files to the database in `drizzle.config.ts` (your `vercel-dev` branch locally) and records them in `drizzle.__drizzle_migrations` [7][11]. `drizzle.config.ts` must load `.env.local` itself, because Drizzle Kit only reads `.env` [7].
4. Push the branch. In the Vercel build, `drizzle-kit migrate` runs against **that preview's Neon branch**. Neon's integration docs recommend putting migrations in the build command ("This ensures schema changes in your commits are applied to each preview deployment's database branch") [5][6].
5. Merge to `main`. The production build runs the same migration against the production branch, once per deploy, which matches Neon's "run migrate once per deploy, not from each instance" [7].

Set it with **Settings → Build and Deployment → Build Command (Override)**, or a `buildCommand` in `vercel.json`. By default Vercel runs the `build` script from `package.json` [28]:

```json
// vercel.json (or the same string in the dashboard override)
{ "buildCommand": "drizzle-kit migrate && next build" }
```

Keeping it in `vercel.json` rather than `package.json`'s `build` script means a local `npm run build` won't migrate a database **(inferred)**.

Caveats **(inferred, not from a single source)**: the migration runs *before* the new deployment goes live, while the old code is still serving. So make changes additive first (add a column, deploy, then remove the old one later). If a migration fails, the build fails and production stays on the previous deployment. Don't use `drizzle-kit push` against preview or production branches. Keep it for throwaway local experiments.

### 6. GitHub → Vercel deploy flow

1. Connect the GitHub repo to the Vercel project (Vercel for GitHub) [14].
2. Push to any branch other than `main` and Vercel builds a **Preview deployment** with its own URL. Vercel comments on the PR [14].
3. Merge the PR into `main` and Vercel builds a **Production deployment**, then points the production domain at it [14].
4. Previews can be locked to logged-in Vercel team members with Deployment Protection (Standard Protection protects everything except production domains) [29]. Make sure it's on, since previews hold a copy of the database.
5. Public repo specifics: PRs from **forks** need your approval before Vercel deploys them [14], and GitHub doesn't pass secrets to workflows triggered from forks [17].
6. Rollback: promote an earlier deployment (`vercel promote <url>`) [30].

### 7. What GitHub Actions should still do

Vercel already builds, deploys and migrates. GitHub Actions is the **quality gate before merge**:

- **On every PR and push to `main`:** `npm ci`, `tsc --noEmit`, lint, unit tests (e.g. Vitest). None of these need secrets, so they are safe on a public repo where fork PRs get no secrets [17]. Mark them as required checks on `main`.
- **Optional: gate production on them.** Vercel Deployment Checks can import GitHub Action results and hold a production deployment until they pass ("Vercel will hold each production deployment until all required checks pass before assigning it to your custom production domains") [15]. Vercel can also run lint and typecheck itself as Native Deployment Checks (from `lint` / `typecheck` scripts), but that gates promotion, not merging [15].
- **Later: end-to-end tests against the preview URL.** Trigger on Vercel's `repository_dispatch` event `vercel.deployment.success` and use the URL in `client_payload.url` [31]. Previews are protected, so that needs the Protection Bypass for Automation secret [29].
- **Not needed:** building or deploying from Actions (Vercel's Git integration does it), or a Neon cleanup workflow (Neon-Managed auto-delete covers it [6]). Only the Vercel-Managed path would need a `NEON_API_KEY` GitHub secret for cleanup [16].

### 8. "Repo holds code only": checklist

- `.env*` is already gitignored (keep `!.env.example` for a file listing variable *names* only). Add `.vercel/`.
- No `vercel.json` `env` blocks. Vercel marks them legacy and says to move them into project env vars [2].
- Secrets live in Vercel env vars (DB, Clerk), in the AI Gateway BYOK settings (an OpenAI key, if used), and in Neon and Clerk themselves. The only copy on disk is the gitignored `.env.local` from `vercel env pull`.
- Rotation: rotate in the provider. Neon-Managed resyncs a rotated role password into Vercel automatically [6]. Then redeploy [2].

## Open questions / uncertainty

- **Vercel-Managed Neon, Development variables:** the docs don't say which branch they point at [5]. Not an issue if you take the Neon-Managed path.
- **`vercel env run` and OIDC freshness:** docs say it fetches variables from Vercel each time [3], so it probably supplies a fresh OIDC token, but this isn't stated outright.
- **Previews copying production data:** fine while only the dev can open previews. Revisit (seeded default branch or schema-only branches [21]) once real Learners exist.
- **Clerk production instance needs a custom domain** [10b][10c]. Buying one belongs to issue #12 (final stack).

## Sources

1. Vercel, *Environment variables*: https://vercel.com/docs/environment-variables
2. Vercel, *Managing environment variables*: https://vercel.com/docs/environment-variables/managing-environment-variables
   2b. Vercel, *Config and Secret environment variables*: https://vercel.com/docs/environment-variables/sensitive-environment-variables
3. Vercel CLI, *vercel env*: https://vercel.com/docs/cli/env
   3c. Vercel search excerpt for *vercel pull* (`.vercel/.env.$target.local` cache): https://vercel.com/docs/cli/pull
4. Vercel CLI, *vercel dev*: https://vercel.com/docs/cli/dev
5. Neon, *Connecting with the Vercel-Managed Integration*: https://neon.com/docs/guides/vercel-managed-integration
   5b. Neon, *Integrating Neon with Vercel* (comparison, region tip): https://neon.com/docs/guides/vercel-overview
6. Neon, *Connecting with the Neon-Managed Integration*: https://neon.com/docs/guides/neon-managed-vercel-integration
7. Neon, *Connect from Drizzle to Neon*: https://neon.com/docs/guides/drizzle
8. Neon, *Connecting to Neon from Vercel* (Fluid compute, TCP + `attachDatabasePool`): https://neon.com/docs/guides/vercel-connection-methods
9. Clerk, *Vercel Marketplace integration*: https://clerk.com/docs/guides/development/integrations/platforms/vercel-marketplace
10. Drizzle, *Migrations*: https://orm.drizzle.team/docs/migrations
    10b. Clerk, *Deploy your Clerk app to production*: https://clerk.com/docs/guides/development/deployment/production
    10c. Clerk, *Managing environments* ("not possible to use Clerk production API keys with your host's provided preview domain"): https://clerk.com/docs/guides/development/managing-environments
11. Drizzle, *drizzle-kit migrate*: https://orm.drizzle.team/docs/drizzle-kit-migrate (and *drizzle-kit push*: https://orm.drizzle.team/docs/drizzle-kit-push)
12. Vercel, *AI Gateway Authentication and BYOK*: https://vercel.com/docs/ai-gateway/authentication-and-byok
    12b. Vercel, *Bring Your Own Key*: https://vercel.com/docs/ai-gateway/authentication-and-byok/byok
13. Vercel, *AI Gateway OIDC Authentication*: https://vercel.com/docs/ai-gateway/authentication-and-byok/oidc
14. Vercel, *Deploying Git Repositories with Vercel*: https://vercel.com/docs/git
15. Vercel, *Deployment Checks*: https://vercel.com/docs/deployment-checks
16. Neon, *Managing Vercel preview branch cleanup*: https://neon.com/docs/guides/vercel-branch-cleanup
17. GitHub, *Using secrets in GitHub Actions*: https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions
18. Next.js, *How to use environment variables in Next.js*: https://nextjs.org/docs/app/guides/environment-variables
19. Vercel, *System environment variables*: https://vercel.com/docs/environment-variables/system-environment-variables
20. Vercel CLI, *Linking projects*: https://vercel.com/docs/cli/project-linking
21. Neon, *Schema-only branches* (beta): https://neon.com/docs/guides/branching-schema-only
22. Vercel, *Fluid compute* ("As of April 23, 2025, fluid compute is enabled by default for new projects"): https://vercel.com/docs/fluid-compute
23. Vercel, *Connection pooling with Vercel Functions*: https://vercel.com/guides/connection-pooling-with-functions
24. Neon, *Connect from Prisma to Neon*: https://neon.com/docs/guides/prisma
25. Neon, *Neon serverless driver*: https://neon.com/docs/serverless/serverless-driver
26. Drizzle, *Drizzle with Neon*: https://orm.drizzle.team/docs/connect-neon
27. Neon, *Build a full backend with Next.js and Neon* (Drizzle + serverless driver): https://neon.com/docs/get-started/full-backend-quickstart
28. Vercel, *Configuring a Build*: https://vercel.com/docs/builds/configure-a-build
29. Vercel, *Deployment Protection*: https://vercel.com/docs/deployment-protection
30. Vercel, *Promote a preview to production / vercel promote*: https://vercel.com/docs/cli/promote
31. Vercel, *Vercel for GitHub* (`repository_dispatch` events): https://vercel.com/docs/git/vercel-for-github
