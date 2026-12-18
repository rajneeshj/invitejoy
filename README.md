# InviteJoy — Christmas Edition MVP

A Next.js starter for a mobile-first interactive invitation studio. It includes:

- 10 Christmas design themes
- Personalisation form, date/time/venue/map/dress code/RSVP/music fields
- Up to six photo uploads with live preview
- ₹99 downloadable standalone HTML invitation
- ₹199 hosted invitation flow
- Razorpay order creation and server-side signature verification
- Supabase persistence and public photo storage
- Public invitation route at `/i/[slug]`
- InviteJoy referral footer on hosted invitations and downloaded HTML

## Important status

This is a deployable MVP codebase, not a live deployed service. It becomes operational after you create the Supabase project, run the SQL, add Razorpay keys, set environment variables and deploy it. No payment credentials or domain were supplied, so payments and hosting cannot be activated from this workspace.

The current downloadable option creates a self-contained HTML file with photos embedded. The buyer must host it themselves to obtain a shareable URL. The hosted option publishes to your InviteJoy domain for 30 days after successful payment.

## 1. Requirements

- Node.js 20.9+
- A Supabase project
- Razorpay account (start with Test Mode)
- Vercel account or another Node-compatible host

## 2. Supabase setup

1. Create a Supabase project.
2. Open **SQL Editor** and run `supabase/schema.sql`.
3. In Project Settings → API, copy the Project URL, anon key and service-role key.
4. Keep the service-role key private. It must only exist as a server environment variable.

The SQL creates the `invitations` table and a public `invite-photos` bucket. Public photo URLs are required so invitation recipients can view photos without signing in. The database table itself has RLS enabled and no public policies.

## 3. Razorpay setup

1. Open Razorpay Dashboard and enable Test Mode.
2. Generate a Test Key ID and Key Secret.
3. Add them to the environment variables below.
4. Before launch, configure a Razorpay webhook for `payment.captured` and `order.paid`, and implement webhook reconciliation. The current browser callback verifies the payment signature server-side; webhook reconciliation is a production hardening task.

## 4. Environment variables

Copy `.env.example` to `.env.local` and fill in:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxx
RAZORPAY_KEY_SECRET=YOUR_RAZORPAY_SECRET
NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxx
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

`NEXT_PUBLIC_RAZORPAY_KEY_ID` is reserved for client-side integrations; the current checkout endpoint returns the key ID from the server. Never prefix the Razorpay secret or Supabase service-role key with `NEXT_PUBLIC_`.

## 5. Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000. Test the editor and preview first. For payment testing, use Razorpay Test Mode credentials and test payment methods from Razorpay's documentation.

## 6. Deploy to Vercel

1. Push this folder to a private GitHub repository.
2. Import the repository into Vercel.
3. Add all `.env.local` values in Vercel → Project → Settings → Environment Variables.
4. Set `NEXT_PUBLIC_SITE_URL` to the production URL, e.g. `https://invitejoy.in`.
5. Deploy.
6. Add your custom domain in Vercel and update DNS as instructed.
7. Test a complete hosted payment and a downloadable payment in Razorpay Test Mode before switching to Live Mode.

## 7. Launch checklist before accepting real money

- [ ] Add a privacy policy and terms, including photo handling and deletion/retention.
- [ ] Add a refund/cancellation policy and customer support contact.
- [ ] Add Razorpay webhook signature validation and payment reconciliation.
- [ ] Add rate limiting, bot protection and upload abuse controls to checkout endpoints.
- [ ] Add automated cleanup for unpaid invitations and expired hosted invitations/photos.
- [ ] Add image resizing/compression and enforce file-size limits on the client and server.
- [ ] Test on current Android Chrome and iOS Safari, including WhatsApp in-app browser.
- [ ] Test Google Maps links, RSVP links, music permissions and screen-reader labels.
- [ ] Add per-invitation Open Graph metadata and a generated share thumbnail for rich WhatsApp previews.
- [ ] Add monitoring, error logging, backups and an admin view for support/refunds.
- [ ] Confirm the 30-day hosting expiry policy and extension process.

## 8. Product decisions in this MVP

- Hosted plan: ₹199, unique `/i/{slug}` URL, 30-day hosting.
- Download plan: ₹99, self-contained HTML download, customer arranges hosting.
- Preview is free. Payment is requested only when the customer unlocks a finished invitation.
- Every final invitation contains a subtle InviteJoy referral footer.
- Music uses a user-supplied direct audio URL. Browser autoplay is not assumed; hosted pages show native audio controls.

## Known MVP limitations

- No customer login/dashboard yet. The invitation URL is the customer's retrieval handle; an account and edit/manage screen should be the next release.
- No built-in licensed music library yet.
- No generated social preview image yet; add this for stronger WhatsApp link cards.
- Downloadable HTML embeds uploaded photos as data URLs, but an externally hosted music URL still needs to remain available.
- The browser-based checkout callback is verified server-side, but webhook reconciliation, fraud/rate controls and operational policies must be completed before live production launch.
