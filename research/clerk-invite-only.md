# Can Clerk's waitlist cover invite-only signup with Admin approval?

Research for [#4](https://github.com/SiddharthMuramkar/learning/issues/4). Researched 2026-12-02 against current primary sources: clerk.com docs (markdown versions), the Clerk Backend API OpenAPI spec (version `2026-08-20`), the Clerk changelog, Vercel docs, Next.js docs, and the published npm packages `@clerk/nextjs@7.10.11`, `@clerk/backend@3.34.0` and `next@16.4.6`. Nothing was created or changed in any Clerk or Vercel account.

## TL;DR

**Yes.** Clerk's **Waitlist** access mode covers the Applicant → Admin approves → Learner flow out of the box. Clerk provides the join form, the "we got your request" email, the approve/deny screen in the Clerk Dashboard, the invitation email, and a sign-up/sign-in that refuses anyone not approved. ([Restricting access › Waitlist](https://clerk.com/docs/guides/secure/restricting-access.md#waitlist))

There is **one real gap**: a Clerk waitlist entry stores **only an email address**. Any extra application questions (why you want to join, background, and so on) have to live in our own Neon table. ([WaitlistEntry object](https://clerk.com/docs/reference/backend/types/backend-waitlist-entry.md); `POST /waitlist_entries` accepts only `email_address` and `notify` in the [Backend API spec](https://clerk.com/openapi.json))

**Cost at MVP scale: $0.** The free Hobby plan includes 50,000 monthly retained users per app and includes Waitlist mode. Pro ($25/mo, or $20/mo billed annually) is needed only to edit the email templates, remove the "Secured by Clerk" badge, set session length, or turn on MFA or passkeys. ([Pricing](https://clerk.com/pricing.md))

### Recommendation

Use **Waitlist mode**. Let Clerk own access state and every auth email. We build only a small application form, a Neon `applications` table, and an `/admin` page that calls Clerk's waitlist API. The Clerk Dashboard can stand in for the admin page on day one.

| Clerk gives us (out of the box) | We build |
|---|---|
| Waitlist mode: sign-up and sign-in blocked unless the person is approved or already has an account | `/apply` page: our own form with email plus extra questions. A Server Action writes the answers to Neon and calls `waitlistEntries.create()` |
| "Waitlist confirmation" email when someone joins; "Waitlist invitation" email with an Accept button when approved | Neon tables: `applications` (keyed by email, stores Clerk's waitlist entry ID) and `learners` (keyed by Clerk user ID) |
| Approve, deny and re-invite buttons in the Clerk Dashboard **Waitlist** page | Optional `/admin` page that lists applications and calls `waitlistEntries.invite()` / `.reject()` (Day 1: use the Dashboard instead) |
| Backend API + SDK for waitlist entries: `list`, `create`, `invite`, `reject`, `delete` | Admin check: set `publicMetadata.role = "admin"` on your own user once, add it to the session token, check it on every admin page and action |
| Prebuilt `<SignIn/>`, `<SignUp/>`, `<Waitlist/>` components plus a hosted Account Portal | A `getOrCreateLearner()` helper that upserts the Learner row on first authenticated request |
| Session handling, 60-second auto-refreshing tokens, `auth()` / `auth.protect()` helpers | `await auth.protect()` at the top of every protected page, Route Handler and Server Action |
| Vercel Marketplace integration that auto-syncs `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` into Vercel env vars | (Later, optional) webhook route for `user.deleted` cleanup, with `CLERK_WEBHOOK_SIGNING_SECRET` added by hand |

**What people experience:**

1. The Applicant fills `/apply`.
2. Clerk emails them a waitlist confirmation.
3. The Admin opens the Clerk Dashboard (or `/admin`), reads the answers stored in Neon, and clicks **Invite** (approve) or **Revoke/Reject** (deny).
4. If approved, Clerk emails an invitation. The Applicant clicks **Accept invitation**, which opens Clerk's sign-up page, and their account is created.
5. They are now a Learner. On their first page load our code creates their `learners` row in Neon, keyed by their Clerk user ID.

---

## 1. Clerk's access modes

An app is in exactly one of three access modes. You pick it on the Dashboard's **Access mode** page. ([Restricting access](https://clerk.com/docs/guides/secure/restricting-access.md#access-mode))

| Dashboard label | API value | Behaviour |
|---|---|---|
| **Open** (default) | `public` | Anyone can sign up. |
| **Invite-only** | `restricted` | Only people with a valid invitation link (or users you create by hand) can sign up. `<SignIn/>` hides the sign-up prompt. |
| **Waitlist** | `waitlist` | New people join a waitlist. Only approved or existing users can sign in. `<SignUp/>` works only with a valid invitation link, and everyone else is told to join the waitlist. |

- The allowlist feature (allow only certain emails or domains) applies only in Open mode and needs a paid plan in production. It is irrelevant here. ([Restricting access › Allowlist](https://clerk.com/docs/guides/secure/restricting-access.md#allowlist))
- Waitlist mode launched in Nov 2024. ([changelog 2024-11-20](https://clerk.com/changelog/2024-11-20-waitlist-sign-up-mode.md))
- The Dashboard gained a waitlist overview with counts in Mar 2026. ([changelog 2026-03-27](https://clerk.com/changelog/2026-03-27-waitlist-overview.md))
- The `useWaitlist()` hook arrived with Core 3 in Mar 2026. ([changelog 2026-03-03](https://clerk.com/changelog/2026-03-03-core-3.md))

**Waitlist is the better fit.** It is the only mode where Clerk itself collects requests and emails the Applicant twice (on joining and on approval). Invite-only assumes you already know who to invite.

## 2. The waitlist flow and the emails Applicants receive

From [Restricting access › Waitlist](https://clerk.com/docs/guides/secure/restricting-access.md#waitlist):

- **On joining**: Clerk sends the **Waitlist confirmation** email.
- **On approval**: Clerk sends the **Waitlist invitation** email. By default its **Accept invitation** button opens the app's Account Portal sign-up page (Clerk-hosted `<SignUp/>`). If only email is required, the account is created and the person signed in immediately. Otherwise `<SignUp/>` first collects the other required fields.
- **On rejection**: the docs list **only those two waitlist emails**. No rejection email is documented, so rejection appears to be silent. If we want to send a "sorry" note, we need our own email.
- **Email must be enabled** as a sign-up method in the Dashboard, or invitation emails can't be sent. Clerk says support for other cases is "actively being worked on".
- Both templates can be edited under Dashboard → **Emails** → **Waitlist**, using Handlebars variables such as `{{app.name}}` and `{{action_url}}`. ([Email and SMS templates](https://clerk.com/docs/guides/customizing-clerk/email-sms-templates.md))
- **Editing templates is a Pro feature in production**: "Custom email templates … Hobby: No". ([Pricing](https://clerk.com/pricing.md)) On Hobby the defaults are sent.
- Clerk-delivered emails come from your domain once production DNS is set up. ([Deploy to production › DNS records](https://clerk.com/docs/guides/development/deployment/production.md#dns-records))

**Where people join:**

- Clerk's `<SignIn/>` and `<SignUp/>` handle the waitlist flow themselves.
- If you use the Account Portal, nothing needs building.
- To host the form in-app, mount `<Waitlist/>` (for example at `app/waitlist/[[...waitlist]]/page.tsx`) and set `waitlistUrl` on `<ClerkProvider>`. ([Build a custom waitlist page](https://clerk.com/docs/nextjs/guides/secure/waitlist.md))
- A fully custom form can use `useWaitlist().waitlist.join({ emailAddress })`, which also takes only an email. ([useWaitlist](https://clerk.com/docs/nextjs/reference/hooks/use-waitlist.md), [Waitlist type](https://clerk.com/docs/nextjs/reference/types/waitlist.md))

## 3. Approve / reject: Dashboard vs Backend API

**Dashboard (zero code).** Users → **Waitlist** → row menu (…) → **Invite**, or **Revoke** to deny. To re-invite someone, revoke first, then choose **Re-invite**. ([Restricting access › Manage users on your waitlist](https://clerk.com/docs/guides/secure/restricting-access.md#manage-users-on-your-waitlist))

**Backend API, for an in-app `/admin` page.** `clerkClient().waitlistEntries` wraps these endpoints:

| SDK method | Endpoint | Notes |
|---|---|---|
| `list({ status, query, limit, offset, orderBy })` | `GET /waitlist_entries` | `status` can be `pending`, `invited`, `completed` or `rejected`; `query` filters by email or ID; `limit` can be at most 500 ([list](https://clerk.com/docs/reference/backend/waitlist-entries/list.md)) |
| `create({ emailAddress, notify })` | `POST /waitlist_entries` | If the email is already listed, returns the existing entry instead of making a new one. `notify` (default `true`) sends the confirmation email ([create](https://clerk.com/docs/reference/backend/waitlist-entries/create.md)) |
| `invite(id, { ignoreExisting })` | `POST /waitlist_entries/{id}/invite` | Sends the invitation email ([invite](https://clerk.com/docs/reference/backend/waitlist-entries/invite.md)) |
| `reject(id)` | `POST /waitlist_entries/{id}/reject` | ([reject](https://clerk.com/docs/reference/backend/waitlist-entries/reject.md)) |
| `delete(id)` | `DELETE /waitlist_entries/{id}` | Pending entries only ([delete](https://clerk.com/docs/reference/backend/waitlist-entries/delete.md)) |

- A `WaitlistEntry` holds `id`, `emailAddress`, `status`, `invitation` (the linked Invitation object), `isLocked`, `createdAt` and `updatedAt`. Nothing else. ([WaitlistEntry](https://clerk.com/docs/reference/backend/types/backend-waitlist-entry.md))
- **`invite` accepts only `ignore_existing`.** You cannot attach metadata or a custom `redirect_url` to a waitlist approval. ([Backend API spec](https://clerk.com/openapi.json), `POST /waitlist_entries/{waitlist_entry_id}/invite`)
- Bulk create also exists (`POST /waitlist_entries/bulk`, up to 50 per call). (same spec)
- The general Backend API rate limit is 1,000 requests per 10 seconds on production instances and 100 per 10 seconds on development instances. That is irrelevant at our scale. ([Rate limits](https://clerk.com/docs/guides/how-clerk-works/system-limits.md#backend-api-requests))
- Webhook events `waitlistEntry.created` and `waitlistEntry.updated` exist (confirmed in `@clerk/backend@3.34.0` type definitions), but our flow does not need them.

Sketch of the approve action. This is not run code; it follows the pattern from Clerk's [basic RBAC guide](https://clerk.com/docs/guides/secure/basic-rbac.md):

```ts
// app/admin/_actions.ts
'use server'
import { auth, clerkClient } from '@clerk/nextjs/server'

export async function approveApplicant(waitlistEntryId: string) {
  const { sessionClaims } = await auth()
  if (sessionClaims?.metadata?.role !== 'admin') throw new Error('Not authorized')

  const client = await clerkClient()
  await client.waitlistEntries.invite(waitlistEntryId) // Clerk sends the invitation email
  // then: UPDATE applications SET status = 'approved' WHERE clerk_waitlist_entry_id = $1
}
```

## 4. Collecting extra application fields

Clerk has **no place to store answers for an Applicant**:

- Waitlist entries are email-only.
- User metadata exists only once a user exists.
- `unsafeMetadata` can be set during sign-up, but only by an approved person at sign-up time, and the browser can tamper with it. ([User metadata](https://clerk.com/docs/guides/users/extending.md#unsafe-metadata))

Recommended pattern (our design, built from documented pieces):

1. Our `/apply` page posts email plus answers to a Server Action.
2. The action calls `clerkClient().waitlistEntries.create({ emailAddress })`. Clerk sends the confirmation email, and the call is safe to repeat because it returns the existing entry.
3. It writes `applications(email, answers…, clerk_waitlist_entry_id, status)` to Neon with an upsert on `email`.
4. Set `waitlistUrl="/apply"` on `<ClerkProvider>` so Clerk's own components send people to our form. ([custom waitlist page](https://clerk.com/docs/nextjs/guides/secure/waitlist.md#provide-the-waitlisturl-prop))
5. The Account Portal's hosted waitlist page can still be reached directly. That can create Clerk entries with no Neon application. The admin page should show these as "no answers on file". (This is an inference from the Account Portal docs; [Account Portal › Waitlist](https://clerk.com/docs/guides/account-portal/overview.md))

Note that `/apply` is a public form that writes to our database. Clerk's own bot protections apply to its components, and it is not documented that they cover our Server Action. Add basic rate limiting or [Vercel BotID](https://vercel.com/docs/botid.md) before launch.

## 5. Marking the Admin

Clerk's documented approach for apps that don't use Organizations is **basic RBAC with `publicMetadata`**. Users can read `publicMetadata` but only the backend can change it, so it is safe for roles. ([Basic RBAC](https://clerk.com/docs/guides/secure/basic-rbac.md))

1. Dashboard → **Users** → your user → **User metadata** → Public → `{ "role": "admin" }`.
2. Dashboard → **Sessions** → **Customize session token** → add the claims below. They put the role (and your email, used in §6) into every session token, so no API call is needed to read them.

   ```json
   { "metadata": "{{user.public_metadata}}", "email": "{{user.primary_email_address}}" }
   ```

   See [Customize session token](https://clerk.com/docs/guides/sessions/customize-session-tokens.md) and the [shortcodes](https://clerk.com/docs/guides/sessions/jwt-templates.md#available-shortcodes).
3. Declare a `CustomJwtSessionClaims` type in `types/globals.d.ts`.
4. Check `sessionClaims?.metadata?.role === 'admin'` at the top of every admin page and Server Action.

Constraints:

- Custom claims must stay **under about 1.2 KB**. The token lives in a 4 KB cookie, and going over breaks auth. ([Customize session token](https://clerk.com/docs/guides/sessions/customize-session-tokens.md))
- Metadata changes appear in the token only after the next refresh (**up to 60 s**), unless you force one with `getToken({ skipCache: true })` or `user.reload()`. ([Force token refresh](https://clerk.com/docs/guides/sessions/force-token-refresh.md); [User metadata](https://clerk.com/docs/guides/users/extending.md))

**Learners need no role flag.** In Waitlist mode only approved people can create accounts, so "signed in" already means "Learner". The Admin must also get in: on each instance, approve your own waitlist entry or create your user in the Dashboard, then set the role. **Production starts with zero users** and nothing is copied over from development. ([Deploy to production](https://clerk.com/docs/guides/development/deployment/production.md#create-your-production-instance))

## 6. Linking a Clerk user to Learner data in Neon

Clerk's guidance:

- Store **only your extra data** in your own database, keyed by an indexed `clerk_id` column.
- Read identity data (name, email, role) from the session token.
- Only sync whole user records via webhooks when you must show *other* users' data, for example social features. ([Sync Clerk data › When to sync](https://clerk.com/docs/guides/development/webhooks/syncing.md#when-to-sync-clerk-data))

**Webhooks are a poor fit for the moment a Learner first arrives:**

- "Not guaranteed to be delivered immediately or at all".
- "At-least-once", with "no ordering guarantee".
- "You can't rely on the webhook delivery as part of that flow" for onboarding. ([Webhooks overview](https://clerk.com/docs/guides/development/webhooks/overview.md#delivery-guarantees))

**Recommendation: read on demand, create lazily.**

- A server helper `getOrCreateLearner()` calls `const { userId, sessionClaims } = await auth.protect()`.
- It then runs `INSERT INTO learners (clerk_user_id, email) … ON CONFLICT (clerk_user_id) DO NOTHING` and selects the row.
- On that first insert it can link the `applications` row by `sessionClaims.email`.
- Invitation links auto-verify the invited email. ([Invite users](https://clerk.com/docs/guides/users/inviting.md)) Whether a *waitlist* invitation behaves identically is implied, since a waitlist entry carries an Invitation object, but it is not spelled out.

Add a webhook later only for cleanup, such as `user.deleted`:

- Verify it with `verifyWebhook(req)` from `@clerk/nextjs/webhooks`, which reads `CLERK_WEBHOOK_SIGNING_SECRET`.
- Keep the route public.
- Make the handler idempotent: upsert, and de-duplicate on the `svix-id` header.

([Sync guide](https://clerk.com/docs/guides/development/webhooks/syncing.md); [Webhooks overview › Handle out-of-order and duplicate events](https://clerk.com/docs/guides/development/webhooks/overview.md#handle-out-of-order-and-duplicate-events))

## 7. Vercel Marketplace integration

Clerk has been a native Vercel Marketplace integration since July 2025. ([changelog 2025-07-14](https://clerk.com/changelog/2025-07-14-vercel-marketplace-integration.md); [Clerk docs](https://clerk.com/docs/guides/development/integrations/platforms/vercel-marketplace.md))

**Keys auto-inject: yes, two of them.**

- Connecting the Clerk resource to a Vercel project syncs `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY`.
- Clerk's **development** instance maps to Vercel **Development and Preview**. The **production** instance maps to **Production**.
- `vercel env pull` brings the dev keys to your laptop.

**Not synced** (our reading of that list): `CLERK_WEBHOOK_SIGNING_SECRET` and the optional `NEXT_PUBLIC_CLERK_SIGN_IN_URL` / `…_FALLBACK_REDIRECT_URL` variables. Add these by hand in Vercel's env-var settings.

**Two install options** on the [Marketplace page](https://vercel.com/marketplace/clerk):

- **"Create New Clerk Account"**: native integration, billed through Vercel.
- **"Link Existing Clerk Account"**: a convenience that only sets env vars. ([Vercel integrations](https://vercel.com/docs/integrations.md))

**Limitations of the native option:**

- Apps can be created and deleted only from Vercel.
- The production domain is changed only in the integration's Vercel settings.
- Billing and plan changes happen in Vercel.
- An existing Clerk app can't be moved under it.
- Prices are the same as buying directly.

**Vercel env-var rules that bite:**

- Changes apply **only to new deployments**, so redeploy after any change.
- `NEXT_PUBLIC_*` values are inlined into the browser code **at build time**. ([Vercel environment variables](https://vercel.com/docs/environment-variables.md))
- Vercel lets you set a custom prefix on integration env vars. Do **not** set one for Clerk: the SDK looks for the exact names above. This is our inference from [Vercel product integrations › custom prefix](https://vercel.com/docs/integrations/install-an-integration/product-integration.md) together with Clerk's [env var reference](https://clerk.com/docs/guides/development/clerk-environment-variables.md).

## 8. Pricing at MVP scale (tens to low hundreds of Learners)

From [clerk.com/pricing](https://clerk.com/pricing.md), current since the [Feb 2026 pricing update](https://clerk.com/changelog/2026-02-05-new-plans-more-value.md):

- **Hobby (free)**: 50,000 **monthly retained users** per app. A user counts only if they come back at least 24 h after signing up. Waitlist mode, user metadata, custom session-token claims and webhooks are all included. **Our cost: $0.**
- **Hobby limits that matter to us:**
  - "Secured by Clerk" badge on the components.
  - **No custom email templates**, so the default waitlist emails are sent.
  - Session lifetime fixed at 7 days.
  - No user bans or blocklist.
  - Application Logs kept for 1 day.
  - Up to 3 social login providers.
  - No MFA or passkeys.
- **Pro: $25/mo ($20/mo billed annually)**. Removes branding and unlocks custom email templates, custom session length, MFA, passkeys and bans. Users beyond 50k cost $0.02 per MRU, which is irrelevant for us.
- **Development instance caps**: 100 users by default ([Managing environments](https://clerk.com/docs/guides/development/managing-environments.md)) and 100 Backend API requests per 10 s ([Rate limits](https://clerk.com/docs/guides/how-clerk-works/system-limits.md)). Fine for building and preview deploys.

## 9. Next.js reliability gotchas

1. **The file is `proxy.ts` on Next.js 16+.**
   - It is `middleware.ts` on 15 and below. The contents are identical.
   - Put it in the project root, or in `src/` if you use one, at the same level as `app/`.
   - Run `export default clerkMiddleware()` and keep Clerk's `config.matcher`, which includes `'/(api|trpc)(.*)'` and `'/__clerk/(.*)'`.
   - Sources: [clerkMiddleware()](https://clerk.com/docs/reference/nextjs/clerk-middleware.md); [Next.js proxy.js](https://nextjs.org/docs/app/api-reference/file-conventions/proxy), which says middleware "is deprecated and has been renamed to proxy" in v16.0.0.
   - If the file is missing, misplaced or not matched, `auth()` throws: *"Clerk: auth() was called but Clerk can't detect usage of clerkMiddleware() … If you are using the src directory, make sure the middleware file is inside of it."* (`@clerk/nextjs` 7.10.11, `src/server/errors.ts`)
2. **Protect each resource, not the proxy.**
   - Put `await auth.protect()` (or the admin check) at the top of every protected page, Route Handler and Server Action.
   - `createRouteMatcher()` still works but is **deprecated** and will be removed in the next major `@clerk/nextjs`.
   - Why: Server Actions are called *by ID, not by path*, so path-based gating misses them, and in 2025 several framework-level middleware bypasses were disclosed. ([Migrate away from Middleware-based auth checks](https://clerk.com/docs/guides/development/upgrading/upgrade-guides/migrate-from-create-route-matcher.md))
   - Clerk ships `@clerk/eslint-plugin` with a `require-auth-protection` rule that flags unprotected resources. (same page)
3. **Cache Components are on by default in new Next.js apps.**
   - Wrap anything that calls `auth()` / `currentUser()` or renders `<Show>` in `<Suspense>`.
   - Add a `loading.tsx` next to pages that gate their whole render.
   - Otherwise `next build` fails with "uncached or runtime data during prerendering". ([Basic RBAC step 5](https://clerk.com/docs/guides/secure/basic-rbac.md); [Next.js quickstart › Critical rules](https://clerk.com/docs/nextjs/getting-started/quickstart.md))
4. **`auth()` is async.** Always write `await auth()`.
5. **`<ClerkProvider>` goes inside `<body>`.**
6. **Never expose `CLERK_SECRET_KEY` to the browser.** ([Next.js quickstart](https://clerk.com/docs/nextjs/getting-started/quickstart.md))
7. **Redirect env vars.**
   - Use `NEXT_PUBLIC_CLERK_SIGN_IN_URL` and `NEXT_PUBLIC_CLERK_SIGN_UP_URL`.
   - Use `NEXT_PUBLIC_CLERK_SIGN_{IN,UP}_FALLBACK_REDIRECT_URL`, or `…_FORCE_REDIRECT_URL` to always land on one page.
   - Define the sign-in *and* sign-up versions.
   - `…AFTER_SIGN_IN_URL` / `…AFTER_SIGN_UP_URL` are **deprecated**. ([Customize redirect URLs](https://clerk.com/docs/guides/development/customize-redirect-urls.md); [Clerk env vars](https://clerk.com/docs/guides/development/clerk-environment-variables.md))
8. **Never put the webhook route behind `auth.protect()`.** Webhooks carry no session. Authenticate them with `verifyWebhook()`. Production needs its own endpoint and a new signing secret. ([Sync guide › Ensure the webhook route is public](https://clerk.com/docs/guides/development/webhooks/syncing.md); [Deploy to production › Webhooks](https://clerk.com/docs/guides/development/deployment/production.md#webhooks))
9. **Production needs a domain you own and DNS records.**
   - `*.vercel.app` can't host a production Clerk instance. DNS can take up to 48 h to propagate.
   - Production also needs its own OAuth credentials for any social login.
   - Preview deploys on `*.vercel.app` must use **development** keys, which is what the Marketplace mapping does.
   - SSO, Integrations and **Paths** settings don't copy from dev to prod.
   - ([Deploying to Vercel](https://clerk.com/docs/guides/development/deployment/vercel.md); [Deploy to production](https://clerk.com/docs/guides/development/deployment/production.md); [Managing environments › Preview environments](https://clerk.com/docs/guides/development/managing-environments.md#preview-environments))
10. **Prefer session claims over `currentUser()` on hot paths.** `currentUser()` makes a Backend API call (`GET /v1/users/me`) that counts against rate limits. ([Rate limits](https://clerk.com/docs/guides/how-clerk-works/system-limits.md))
11. **Debugging.** `clerkMiddleware(handler, { debug: true })` logs Clerk's decisions to the terminal. ([clerkMiddleware › Debug](https://clerk.com/docs/reference/nextjs/clerk-middleware.md#debug-your-middleware))

## 10. Alternative considered: Invite-only + our own invitations

- Run in **Invite-only** mode.
- Keep applications entirely in Neon.
- On approve, call `clerkClient().invitations.createInvitation({ emailAddress, publicMetadata, redirectUrl, expiresInDays })`. ([Invite users](https://clerk.com/docs/guides/users/inviting.md); [`POST /invitations`](https://clerk.com/openapi.json))

**Pros:**

- The invitation can carry `publicMetadata` (for example `applicationId`) that lands on the new user.
- You choose the redirect URL.

**Cons:**

- **No Clerk "request received" email.** We'd need our own email provider or an on-screen message only.
- No Dashboard approval queue.
- A limit of 100 invitation creations per hour, which is irrelevant at our scale.

**Rejected for now.** Waitlist mode lets the vendor do more, which is the stated priority.

## 11. Open questions / uncertain

- **Rejection email.** Docs mention only the confirmation and invitation emails. Assume rejected Applicants hear nothing unless we email them ourselves.
- **Waitlist invite landing page.** The invitation's Accept button goes to the Account Portal sign-up by default, and `invite()` takes no `redirect_url`. Not verified: whether moving sign-up in-app (the Dashboard **Paths** setting) changes where that button lands. The Account Portal lands users back in the app afterwards, so this is cosmetic.
- **`createInvitation` with `template_slug: "waitlist_invitation"`.** The API spec allows it, which hints you could approve with metadata or a redirect via the invitations API. Not documented: whether that updates the matching waitlist entry's status.
- **Hobby and waitlist email templates.** Pricing says custom email templates are Pro-only, while the waitlist docs say you can "enable or disable" the templates with no plan note. Whether Hobby can *disable* (not edit) them is unverified. Check in the Dashboard.
- **Bot protection on our `/apply` Server Action.** Not covered by Clerk docs. Plan our own rate limiting.

## Sources

**Clerk docs:**

- [Restricting access](https://clerk.com/docs/guides/secure/restricting-access.md)
- [Build a custom waitlist page](https://clerk.com/docs/nextjs/guides/secure/waitlist.md)
- [`<Waitlist/>`](https://clerk.com/docs/nextjs/reference/components/authentication/waitlist.md)
- [Custom waitlist form](https://clerk.com/docs/nextjs/guides/development/custom-flows/authentication/waitlist.md)
- [`useWaitlist()`](https://clerk.com/docs/nextjs/reference/hooks/use-waitlist.md)
- [Waitlist type](https://clerk.com/docs/nextjs/reference/types/waitlist.md)
- Waitlist entries: [list](https://clerk.com/docs/reference/backend/waitlist-entries/list.md) · [create](https://clerk.com/docs/reference/backend/waitlist-entries/create.md) · [invite](https://clerk.com/docs/reference/backend/waitlist-entries/invite.md) · [reject](https://clerk.com/docs/reference/backend/waitlist-entries/reject.md) · [delete](https://clerk.com/docs/reference/backend/waitlist-entries/delete.md) · [WaitlistEntry](https://clerk.com/docs/reference/backend/types/backend-waitlist-entry.md)
- [Invite users](https://clerk.com/docs/guides/users/inviting.md)
- [Email and SMS templates](https://clerk.com/docs/guides/customizing-clerk/email-sms-templates.md)
- [Basic RBAC](https://clerk.com/docs/guides/secure/basic-rbac.md)
- [User metadata](https://clerk.com/docs/guides/users/extending.md)
- [Customize session token](https://clerk.com/docs/guides/sessions/customize-session-tokens.md)
- [JWT templates / shortcodes](https://clerk.com/docs/guides/sessions/jwt-templates.md)
- [Force token refresh](https://clerk.com/docs/guides/sessions/force-token-refresh.md)
- [Webhooks overview](https://clerk.com/docs/guides/development/webhooks/overview.md)
- [Sync data with webhooks](https://clerk.com/docs/guides/development/webhooks/syncing.md)
- [Vercel Marketplace](https://clerk.com/docs/guides/development/integrations/platforms/vercel-marketplace.md)
- [Deploying to Vercel](https://clerk.com/docs/guides/development/deployment/vercel.md)
- [Deploy to production](https://clerk.com/docs/guides/development/deployment/production.md)
- [Managing environments](https://clerk.com/docs/guides/development/managing-environments.md)
- [Clerk env vars](https://clerk.com/docs/guides/development/clerk-environment-variables.md)
- [Customize redirect URLs](https://clerk.com/docs/guides/development/customize-redirect-urls.md)
- [clerkMiddleware()](https://clerk.com/docs/reference/nextjs/clerk-middleware.md)
- [Migrate from createRouteMatcher](https://clerk.com/docs/guides/development/upgrading/upgrade-guides/migrate-from-create-route-matcher.md)
- [Next.js quickstart](https://clerk.com/docs/nextjs/getting-started/quickstart.md)
- [Rate limits](https://clerk.com/docs/guides/how-clerk-works/system-limits.md)
- [Account Portal](https://clerk.com/docs/guides/account-portal/overview.md)

**Clerk API spec, pricing and changelog:**

- [Backend API OpenAPI spec](https://clerk.com/openapi.json) (v2026-08-20)
- [Pricing](https://clerk.com/pricing.md)
- Changelog: [2024-11-20 Waitlist mode](https://clerk.com/changelog/2024-11-20-waitlist-sign-up-mode.md) · [2025-07-14 Vercel Marketplace](https://clerk.com/changelog/2025-07-14-vercel-marketplace-integration.md) · [2026-02-05 pricing](https://clerk.com/changelog/2026-02-05-new-plans-more-value.md) · [2026-03-03 Core 3](https://clerk.com/changelog/2026-03-03-core-3.md) · [2026-03-27 waitlist overview](https://clerk.com/changelog/2026-03-27-waitlist-overview.md)

**Vercel:**

- [Clerk on Vercel Marketplace](https://vercel.com/marketplace/clerk)
- [Integrations](https://vercel.com/docs/integrations.md)
- [Product integrations](https://vercel.com/docs/integrations/install-an-integration/product-integration.md)
- [Environment variables](https://vercel.com/docs/environment-variables.md)

**Next.js:**

- [proxy.js file convention](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)

**Packages inspected:**

- `@clerk/nextjs@7.10.11` (`src/server/errors.ts`)
- `@clerk/backend@3.34.0` (webhook event type names)
