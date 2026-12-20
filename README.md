# NOVAMART

Everything You Love. One Destination.

NOVAMART is a full-stack storefront and admin dashboard for the SHIVONIX portfolio. Products, categories, inventory, carts, orders, reviews, coupons, and dashboard figures come from Supabase Postgres. The interface does not keep a permanent product catalog in the frontend.

Designed & Developed by SHIVONIX.

## Stack

- Next.js App Router, React, TypeScript, Tailwind CSS, shadcn-style UI, Framer Motion, Lucide
- Route Handlers, Zod, React Hook Form patterns on the account and checkout forms
- Supabase Postgres, Auth, Storage, and Realtime on the free tier
- Zustand for the guest cart and recently viewed products
- TanStack Query is available for client data; cart and checkout call the Route Handlers directly
- Recharts for admin sales charts
- Vitest and Playwright

There is no MongoDB and no paid API. Cash on delivery is a real collection method in this demo. The other method is explicitly a **simulated** payment: no card is charged.

## Setup

1. Create a free project at [supabase.com](https://supabase.com).
2. In the SQL editor, run these files in order:
   - `supabase/migrations/20261127120000_schema.sql`
   - `supabase/migrations/20261127120100_functions.sql`
   - `supabase/migrations/20261127120200_admin_functions.sql`
   - `supabase/migrations/20261127120300_rls.sql`
3. In Authentication → Providers → Email, turn off “Confirm email” if you want customers to sign in immediately. Password reset still works with confirmations enabled.
4. Copy `.env.example` to `.env.local` and fill in the project URL, anon key, and service role key.
5. Install and run:

```bash
npm install
npm run bootstrap-admin
npm run seed
npm run dev
```

`bootstrap-admin` reads `ADMIN_EMAIL` and `ADMIN_PASSWORD`. It is the only way to create an admin. Registration always creates a customer, and customers cannot write their own role.

`seed` upserts categories, brands, products, variants, coupons, and banners. It uploads product photos to the public `product-images` bucket when the network and storage policies allow it. Sample orders are real rows. Re-running the seed does not duplicate them.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Local storefront at http://localhost:3000 |
| `npm run typecheck` | TypeScript |
| `npm run lint` | ESLint |
| `npm test` | Unit tests for pricing, coupons, order transitions, and secret boundaries |
| `npm run test:e2e` | Playwright smoke tests |
| `npm run bootstrap-admin` | Grant the admin role with the service key |
| `npm run seed` | Idempotent catalog and sample orders |

## What the server decides

Checkout calls `place_order`. That Postgres function locks inventory, reloads prices, checks stock, validates the coupon, calculates shipping, writes the order, payment, and status history, and deducts stock in one transaction. Repeating the same idempotency key returns the original order. Stock cannot go below zero. Cancelling a pending, confirmed, or processing order restores stock.

Admin statistics and reports aggregate `orders`, `order_items`, `profiles`, and `inventory`. Months with no sales are zeros, not estimates. Revenue excludes cancelled and refunded orders.

## Deployment

For a personal, non-commercial portfolio, Vercel Hobby can host the Next.js app and the Supabase free project can host the database, auth, and images. Do not put the service role key in `NEXT_PUBLIC_` variables. Set the same env vars from `.env.example` in the host, and set `NEXT_PUBLIC_SITE_URL` to the public URL so password reset links return to the site.

## Roles

- Customer: own cart, wishlist, addresses, orders, and reviews for delivered purchases.
- Admin: catalog, inventory, orders, customers, coupons, reviews, reports, and settings.

Row Level Security is enabled on every application table. The service role is used only by `scripts/bootstrap-admin.ts` and `scripts/seed.ts`.
