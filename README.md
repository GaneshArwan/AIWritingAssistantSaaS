# SYS.WRITER

A multi-tenant writing SaaS with database-enforced usage quotas, abuse prevention, and per-tenant data isolation. Billing uses one-time Midtrans payments (QRIS and bank transfer) instead of recurring subscriptions, which suits the Indonesian market.

This document covers the backend systems, the security measures, and how a user's access changes over time.

## Live demo

Live deployment: [ai-writing-assistant-saas-three.vercel.app](https://ai-writing-assistant-saas-three.vercel.app/)

![Walkthrough of the landing page and the sign-in flow](docs/media/demo.gif)

[Watch the MP4 walkthrough](docs/media/demo.mp4)

## Screenshots

| Landing page | Sign-in form with Cloudflare Turnstile |
| :---: | :---: |
| ![Landing page header and hero headline](docs/media/screenshot-desktop.png) | ![Sign-in form with a Cloudflare Turnstile check](docs/media/screenshot-interactive.png) |

---

## 1. Engine and output

- The AI engine is Google Gemini 3 Flash.
- Responses stream directly to the client and render incrementally in a minimal, terminal-style interface.
- After a stream ends, the output is written asynchronously to the `generations` table, so logging never blocks the user.

---

## 2. Quotas and usage limits

Quota tracking and enforcement run in PostgreSQL. Checking and updating the counter in one atomic database operation avoids the time-of-check to time-of-use (TOCTOU) bypasses that application middleware can allow.

### Tier limits

- **Free tier:** a one-time trial with 1 generation for the lifetime of the account. There is no monthly refill. Once the generation is used, the account cannot generate again.
- **Pro tier:** 30 generations per month, with a hard cap of 5 per day.
- **Rollover:** unused Pro quota carries forward for up to 2 past months. The system computes rollover from a chronological FIFO ledger. If a user leaves 20 generations unused in month 1, those 20 are still available in months 2 and 3 before they expire.
- **Downgrade:** on every render and generation call, the system checks `subscription_expires_at`. When a Pro subscription expires, the dashboard and API limits fall back to the Free tier immediately.

### Atomic database operations

Concurrent requests cannot be used to bypass the limits:

1. Before generating, the backend calls the Supabase RPC `increment_generation_count`.
2. The RPC updates the table atomically inside a database transaction.
3. If the quota is exceeded, the database rejects the transaction, so no AI credits are spent.

### Refunds on failure

If Gemini times out or fails after the quota was deducted, the backend calls the `decrement_generation_count` RPC to refund the user's daily and monthly quota. Users are not charged for system outages.

---

## 3. Timezone-aware quota resets

Quotas reset on the user's local time instead of server UTC.

1. The frontend reads the browser's timezone and sends it in the `x-user-timezone` header on every generation request.
2. The Next.js API parses the header and formats the daily (`YYYY-MM-DD`) and monthly (`YYYY-MM`) boundary strings for that timezone.
3. Those strings are passed to the Supabase RPC functions.

A user in Jakarta (UTC+7) gets a daily reset at 00:00 WIB. A user in Tokyo gets one at 00:00 JST.

---

## 4. Abuse prevention

Network-level and database-level checks limit free-tier abuse, account farming, and resource exhaustion.

### Server-side authentication

- Protected routes such as `/dashboard/*` are guarded in the server component layout (`layout.tsx`).
- Unauthenticated requests are redirected to `/login` on the server, before any client bundle is sent. This removes layout flashes and client-side API probing.

### Six-month deletion penalty

This stops users from getting around the one-generation free tier by deleting and recreating their account.

- A PostgreSQL `AFTER DELETE` trigger on the Supabase `auth.users` table writes an anonymized hash of the deleted user's email and a timestamp to the `deleted_users_cooloff` table.
- A `BEFORE INSERT` trigger on the same table checks each new registration against the cool-off table. If the email matches and less than 6 months have passed, the trigger raises an exception and the registration fails.

### Disposable email and plus-address filter

- Plus addressing is blocked. The API rejects aliases such as `user+spam@gmail.com`, so users must register with the base address.
- Email domains are checked against a hard-coded list of disposable providers (for example TempMail and 10MinuteMail) and blocked.

### IP rate limiting

- The real client IP is read from cloud headers such as `x-vercel-forwarded-for`.
- The system counts distinct free-tier accounts per IP network.
- At most 3 accounts per IP address are allowed. Further accounts from the same IP are recorded in the `abuse_logs` table and blocked.

### Bot protection (Cloudflare Turnstile)

- Registration and sign-in are protected by Cloudflare Turnstile.
- Supabase Auth verifies the token on the server (`captchaToken`), so automated registrations are dropped before they reach the database.

### Payload size limit

- Text inputs to the generative AI API are capped at 3,000 characters.
- The cap limits prompt stuffing and protects the input token budget.

### Generic error messages

Client-facing authentication errors, such as a failed login or a registration blocked by the 6-month penalty, are returned as generic strings like "Registration failed. You may have violated our Terms." This prevents email enumeration and keeps the abuse rules from being reverse-engineered.

### Content Security Policy

- The policy is set in `next.config.ts` through HTTP response headers.
- `script-src` and `style-src` are restricted. Production builds forbid `'unsafe-inline'` scripts except where a nonce or framework internals allow them.
- `connect-src` allows only trusted domains (`*.supabase.co`, `api.midtrans.com`). Calls to Google Gemini go through the backend, so the Google API key and inference endpoints never reach the browser.
- `X-Frame-Options: SAMEORIGIN` blocks embedding the app in other sites' iframes.

---

## 5. Tenant data isolation

### Row Level Security

- User content, usage metrics, and telemetry are protected by PostgreSQL Row Level Security.
- An authenticated session can run `SELECT`, `INSERT`, or `UPDATE` only on rows where `user_id == auth.uid()`.

### Account deletion

- Users can delete their account from Dashboard Settings.
- The system calls the Supabase Admin API to delete the authentication identity. `ON DELETE CASCADE` then removes payment logs, generations, and usage statistics in the same operation. The only record left is the anonymized email hash in the cool-off table.

### Content safety

- The Gemini pipeline is configured to block harmful generations.
- `HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE` applies to all categories: harassment, hate speech, sexually explicit content, and dangerous content.

---

## 6. Payments (Midtrans)

Billing is built around one-time payments, which are more common than recurring card subscriptions in Indonesia.

- **Access blocks:** Pro is sold as 28-day (monthly) or 365-day (yearly) access, paid by QRIS or bank transfer through Midtrans.
- **Renewal:** there are no recurring mandates, so users renew manually. Buying a new plan while a subscription is active resets the period from today, and the remaining days of the old plan are forfeited.
- **Order ID length:** Midtrans limits `order_id` to 50 characters. Supabase UUIDs are 36 characters, so adding a timestamp can overflow the limit. The checkout API builds a truncated `order_id` from the first 8 characters of the UUID and stores the full user UUID in Midtrans `custom_field1`. The webhook uses `custom_field1` to match the transaction in the database.
- **Replay protection:** the webhook verifies the signature with `timingSafeEqual`. The database stores `latest_order_id` on the `users` table, and the webhook rejects any payload whose `order_id` was already processed, so an old successful payload cannot be resent to gain free months.

---

## Local development

### Prerequisites

- Node.js 18 or later
- Supabase CLI or a remote Supabase project
- PostgreSQL

### Environment setup

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

NEXT_PUBLIC_TURNSTILE_SITE_KEY=your_turnstile_key
TURNSTILE_SECRET_KEY=your_turnstile_secret

GEMINI_API_KEY=your_google_gemini_key

MIDTRANS_SERVER_KEY=your_midtrans_server_key
NEXT_PUBLIC_MIDTRANS_CLIENT_KEY=your_midtrans_client_key
```

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Run the SQL scripts in the Supabase SQL Editor to create the schema.

3. Start the server:
   ```bash
   npm run dev
   ```
   The app runs at `http://localhost:3000`.

### Developer tools

In development mode (`NODE_ENV=development`), you can simulate a Pro purchase without calling Midtrans. A `SIMULATE_PRO` button appears on `/dashboard/billing` and calls `/api/dev/simulate-pro`, which rejects requests in production.

## License

Proprietary. All rights reserved. Do not distribute.
