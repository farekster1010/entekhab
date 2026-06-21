# مرکز انتخاب | Entekhab Store

فروشگاه اینترنتی لوازم الکترونیک — ساخته‌شده با Next.js 16 (App Router) + TypeScript + Tailwind CSS 4 + Prisma + Zustand.

A complete Persian (RTL) e-commerce storefront built with Next.js 16 App Router, fully matching the original `entekhab-store.html` design (Vazirmatn font, red primary color, dark mode, hero slider, countdown offers, products grid with filters/sort, mini-cart drawer, product modal, multi-step checkout, wishlist, user dashboard, and admin panel).

---

## ✨ Features

### Frontend
- 🎨 Pixel-faithful reimplementation of the original HTML template (Hero Slider with 3 slides + dots + arrows, Special Offers with live countdown, Categories grid, Products grid, Reviews, Brands, Newsletter, Footer with trust badges).
- 📱 Fully responsive (mobile / tablet / desktop) with hamburger mobile menu.
- 🌗 Dark mode (persisted in localStorage).
- ♿ Accessible (semantic HTML, ARIA labels, keyboard ESC support, focus rings).
- 🎞️ Smooth reveal animations via IntersectionObserver.

### Store
- 🛒 Mini-cart drawer (add / remove / update quantity, persisted in localStorage via Zustand + persist).
- 🧡 Wishlist drawer (persisted).
- 🔍 Products page: filter by category tabs, sort (cheap / expensive / popular / newest), live search.
- 🪟 Product modal with full description, specs, ratings.
- 💳 Multi-step checkout: Address → Shipping → Payment (Zarinpal / NextPay placeholder) → Review → Order confirmation.
- 🎟️ Discount code validation (try `WELCOME10`, `SUMMER500K`, `BIG20`).
- 👤 User panel: orders with status / tracking code, wishlist, addresses, profile editing.
- 🛠️ Admin panel: dashboard (sales stats + category breakdown), product CRUD, order status management, user list, discount codes.

### Backend (Architecture-Ready)
- 🗄️ Prisma schema (`prisma/schema.prisma`) for full e-commerce domain: User, Account, Address, Category, Brand, Product, CartItem, WishlistItem, Order, OrderItem, Review, Discount, Banner, NewsletterSubscriber.
- 🔐 NextAuth.js v4 available (provider stubs for email, Google, SMS).
- 🧠 Zustand for cart / wishlist / UI / auth state (works with the in-memory demo; swap to Prisma queries for production).
- 📝 TypeScript throughout, strict typing.

---

## 🚀 Getting Started

### Prerequisites
- Node.js 20+ (or Bun)
- PostgreSQL (production) / SQLite (development — already configured)

### Install
```bash
bun install        # or npm install
```

### Set up the database
The dev environment uses SQLite at `db/custom.db` (configured in `.env`).

```bash
bun run db:push    # push schema
bun run db:generate
```

To switch to PostgreSQL:
1. Edit `prisma/schema.prisma` → change `provider = "sqlite"` to `"postgresql"`.
2. Update `DATABASE_URL` in `.env` to your Postgres connection string.
3. `bun run db:push`.

### Run dev server
```bash
bun run dev        # http://localhost:3000
```

### Lint
```bash
bun run lint
```

### Build for production
```bash
bun run build
bun run start
```

---

## 📂 Project Structure

```
.
├── prisma/
│   └── schema.prisma              # Full e-commerce data model
├── public/
│   ├── logo.svg
│   └── robots.txt
├── src/
│   ├── app/
│   │   ├── layout.tsx             # RTL + Vazirmatn + ThemeProvider + SEO metadata
│   │   ├── page.tsx               # Single-page composition of all sections + overlays
│   │   └── globals.css            # Design system (CSS vars + component classes)
│   ├── components/
│   │   ├── theme/
│   │   │   └── theme-provider.tsx # useSyncExternalStore-based theme store
│   │   ├── layout/
│   │   │   ├── Topbar.tsx
│   │   │   ├── Header.tsx         # Logo, search, dark mode, account, wishlist, cart, hamburger
│   │   │   ├── Navbar.tsx         # Category nav bar
│   │   │   ├── MobileMenu.tsx     # Slide-in mobile nav drawer
│   │   │   ├── Footer.tsx
│   │   │   ├── ScrollToTop.tsx
│   │   │   ├── ToastContainer.tsx
│   │   │   └── Reveal.tsx         # IntersectionObserver wrapper
│   │   ├── home/
│   │   │   ├── HeroSection.tsx + HeroSlider.tsx
│   │   │   ├── Services.tsx
│   │   │   ├── TrustBar.tsx       # Animated counters
│   │   │   ├── SpecialOffers.tsx  # Live countdown + special products
│   │   │   ├── Categories.tsx
│   │   │   ├── ProductsSection.tsx # Filter + sort + search
│   │   │   ├── ProductCard.tsx
│   │   │   ├── Reviews.tsx
│   │   │   ├── Brands.tsx
│   │   │   └── Newsletter.tsx
│   │   ├── cart/MiniCart.tsx
│   │   ├── product/ProductModal.tsx
│   │   ├── auth/AuthModal.tsx     # Login + signup tabs + social buttons
│   │   ├── checkout/CheckoutModal.tsx  # 4-step wizard + discount + confirmation
│   │   ├── wishlist/WishlistDrawer.tsx
│   │   ├── account/UserPanel.tsx  # Orders / wishlist / addresses / profile
│   │   └── admin/AdminPanel.tsx   # Dashboard / products / orders / users / discounts
│   ├── data/
│   │   └── store-data.ts          # 20 demo products, categories, brands, reviews, orders
│   ├── store/
│   │   ├── cart-store.ts          # Zustand + persist
│   │   ├── wishlist-store.ts      # Zustand + persist
│   │   ├── ui-store.ts            # Overlays / tabs / toasts
│   │   └── auth-store.ts          # Demo auth (replace with NextAuth for prod)
│   ├── lib/
│   │   ├── db.ts                  # Prisma client
│   │   ├── utils.ts               # cn() etc
│   │   └── format.ts              # Persian digit + currency helpers
│   └── types/index.ts             # Domain types
├── Caddyfile                      # Gateway config (port routing)
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 🎯 Try it out

1. Open the home page — browse hero, services, special offers, categories, products.
2. Click any product → modal opens with details, click "افزودن به سبد خرید" → mini-cart slides in.
3. Adjust quantity / remove items in the cart.
4. Click the heart icon on any product card → wishlist drawer.
5. Click "حساب" in the header → Auth modal. Use the **🔐 ورود نمایشی به پنل مدیریت** button to instantly log in as admin and jump into the admin panel.
6. From the cart, click "تکمیل خرید" → walk through the 4-step checkout (use discount code `WELCOME10`).
7. Toggle dark mode via the 🌙 button (top right of header).
8. Resize the window to mobile to see the hamburger menu, mobile search, and stacked layout.

---

## 🔌 Going to Production

This demo uses in-memory state for cart / wishlist / auth / admin. To make it production-ready:

1. **Auth**: Replace `src/store/auth-store.ts` with NextAuth.js. Add Google OAuth credentials in `.env`:
   ```
   GOOGLE_CLIENT_ID=...
   GOOGLE_CLIENT_SECRET=...
   NEXTAUTH_SECRET=...
   NEXTAUTH_URL=https://yourdomain.com
   ```
   Wire the NextAuth session into the AuthModal and UserPanel.

2. **Database**: Switch Prisma to PostgreSQL and seed real products. The schema is already designed.

3. **API routes**: Add Next.js Route Handlers under `src/app/api/` for:
   - `GET/POST /api/products`
   - `GET/PUT/DELETE /api/products/[id]`
   - `GET/POST /api/orders`
   - `PATCH /api/orders/[id]/status`
   - `POST /api/auth/[...nextauth]`
   - `POST /api/checkout` (server-side Zarinpal/NextPay integration)
   - `POST /api/newsletter`

4. **Payment**: Replace the simulated payment with the real Zarinpal/NextPay REST API. Create a transaction, redirect to the gateway, verify on callback.

5. **Rate limiting**: Add `next-rate-limiter` or a middleware-based limiter on auth + checkout endpoints.

6. **Validation**: Use Zod (already a dependency) for all input validation.

7. **SEO**: Add `app/sitemap.ts`, `app/robots.ts`, per-product metadata via `generateMetadata`.

8. **Images**: Replace the placeholder SVG icons with real product images and use `next/image` with proper width/height.

---

## 🐳 Docker (Optional)

```dockerfile
FROM oven/bun:1 AS deps
WORKDIR /app
COPY package.json bun.lock ./
RUN bun install --frozen-lockfile

FROM oven/bun:1 AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN bun run build

FROM oven/bun:1 AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["bun", "server.js"]
```

---

## 📝 Environment Variables

```env
# Database (dev uses SQLite)
DATABASE_URL="file:/home/z/my-project/db/custom.db"

# Production Postgres example:
# DATABASE_URL="postgresql://user:pass@localhost:5432/entekhab?schema=public"

# NextAuth (when enabling real auth)
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="change-me"

# OAuth providers
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""

# Payment gateways
ZARINPAL_MERCHANT_ID=""
NEXTPAY_API_KEY=""
```

---

## 🚢 Deployment

The project is **Vercel-ready** out of the box:
1. Push to GitHub.
2. Import the repo on [vercel.com](https://vercel.com).
3. Add env vars in Vercel dashboard.
4. Deploy.

Also works on Railway / Render / Hetzner with a Dockerfile or `bun install && bun run build && bun run start`.

---

## 📜 License

© ۱۴۰۳ مرکز انتخاب. All rights reserved.
