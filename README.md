# Nova — quiet luxury, made to travel

A full-stack fashion storefront: a considered shopfront on the front, a complete
commerce back office behind it. Built end to end as a learning project — the
whole path from a product grid to a paid order and a stock movement.

**[Visit the live store →](https://novastorelk.vercel.app)**

<br />

<img src="./docs/preview-storefront.jpg" alt="Nova — storefront" width="100%" />
<img src="./docs/preview-shop.jpg" alt="Nova — shop" width="100%" />

<br />

## What's inside

**Storefront**

- Collections, product pages, size and colour variants
- Cart, Stripe checkout, order confirmation
- Customer accounts — profile, orders, favourites, reviews, notifications
- Discounts and gift cards, multi-currency display

**Admin**

- Products, variants and stock (including batch stock edits)
- Orders, customers, reviews and messages
- Collections, discounts, gift cards, team
- Appearance controls — the storefront's look is editable from the panel

**Platform**

- Stripe Checkout sessions with a verification and webhook flow
- PostgreSQL through Drizzle ORM, typed end to end
- Route handlers for the API surface (`/api/checkout`, `/api/orders`,
  `/api/variants`, `/api/reviews`, `/api/stripe/webhook`, …)

## Stack

| Layer | Choice |
| :-- | :-- |
| Framework | Next.js (App Router) |
| Language | TypeScript |
| Database | PostgreSQL + Drizzle ORM |
| Payments | Stripe (checkout sessions + webhooks) |
| Styling | Tailwind CSS |

## Running it locally

```bash
npm install
cp .env.example .env.local     # add your database URL and Stripe keys
# then follow README_SINHALA.md / the setup guide below to create the schema
npm run dev
```

```bash
npm run build      # production build
npm run start      # serve the build
npm run typecheck  # tsc --noEmit
npm run lint       # eslint
```

## Database

The schema and demo data are created from `supabase-setup.sql`, which provisions
every table the store needs. `drizzle.config.json` holds the connection settings;
the complete Supabase walkthrough lives in
**[SETUP.md](./SETUP.md)** — the full Supabase deployment walkthrough (Sinhala +
English), and **[README_SINHALA.md](./README_SINHALA.md)** for the same guide in Sinhala..

## Environment

```bash
DATABASE_URL=postgres://...
STRIPE_SECRET_KEY=sk_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

## Status

A learning build, actively developed. The storefront, checkout and admin panel
are functional; some content and product photography is placeholder.

---

<sub>Built by [Sasika Randunuge](https://github.com/sasikadiv-cyber) · Kandy, Sri Lanka</sub>
