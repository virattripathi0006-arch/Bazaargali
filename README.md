# ShopVerse Marketplace — Live Starter (Android-friendly)

## Included
- `index.html`: responsive marketplace storefront and seller product form
- `supabase_schema.sql`: starter database tables, signup profile trigger and row-level security policies

## Make it online for free (free tiers may have limits)
1. Create a Supabase project at https://supabase.com
2. Open its SQL Editor and run all of `supabase_schema.sql`.
3. In Project Settings → API, copy the Project URL and the **public anon key**.
4. Open `index.html` in a code editor and replace:
   - `PASTE_YOUR_SUPABASE_PROJECT_URL`
   - `PASTE_YOUR_SUPABASE_ANON_KEY`
   with your project values.
5. Put `index.html` in a GitHub repository. Create a Vercel account at https://vercel.com, import that repository and deploy. A plain HTML site can also be hosted with GitHub Pages.
6. Open the Vercel site URL on your phone.

## Important limits / safety
- This is a starter, not a production-ready Amazon clone.
- Supabase Auth and shared product listing are wired in the page. Seller role approval needs a trusted admin workflow; the signup dropdown alone does NOT grant seller permissions in the database.
- Product creation currently inserts rows; the schema requires a valid profile and seller permissions. Add an admin-approved seller table/role and policies before allowing public seller onboarding.
- Cart is currently browser-local. Order creation, stock reservation, seller-specific order management, refunds, shipping, and payment gateway are not implemented yet.
- Do not collect real card details in this page. For real payments, use a provider checkout (e.g. Razorpay/Stripe where available) and server-side order validation/webhooks.
- Never put Supabase `service_role` secret key in client code. Only the public anon key belongs in the browser, with RLS enabled.
- Add privacy policy, terms, returns policy, seller verification, customer support and security testing before real launch.
