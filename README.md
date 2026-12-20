# 🛍️ ShopEase (`shop-ease`)

A full-stack e-commerce web application built with React 19, Vite 7, TypeScript, Tailwind CSS, Express 4, and PostgreSQL, featuring a product catalog, shopping cart, auth/admin routes, Cloudinary image uploads, and signed HMAC webhook integration with **Nebula AI**.

> **Live Frontend Demo:** https://shop-ease-1.vercel.app/

---

## ⚠️ Important Notes Before Running Locally

1. **Port alignment (`5001`):** `backend/server.js` defaults to `PORT=5001` and `vite.config.js` proxies `/api` to `http://localhost:5001`. `env.example` is now aligned to `PORT=5001` and includes `VITE_API_URL=http://localhost:5001/api` — be sure to set `VITE_API_URL` in `.env`, because `src/utils/api.ts` still falls back to `http://localhost:5000/api` when `VITE_API_URL` is unset.
2. **Implemented vs. placeholder APIs:** `backend/server.js` currently implements auth, products, image upload, admin dashboard stats, `/api/v1/nebula/*`, and `/api/integration/*`. Frontend references to `/api/orders`, `/api/cart`, `/api/products/:id/reviews`, `/api/wishlist`, and `/api/admin/{products,orders,users,analytics}` are not implemented yet. `Home.tsx` falls back to mock products/categories when API calls fail, `admin/Dashboard.tsx` shows mock stats, and `Checkout.tsx` simulates submission with `setTimeout`.
3. **Extra repo files:**
   - `index.html` loads `src/main.jsx` → `src/App.jsx` (so `src/App.tsx` is currently unused, though both define the same routes).
   - `shopease/` is an unmodified default `React + Vite` starter template unrelated to the root app.
   - Root files `l` and `l.pub` appear to be a committed keypair — **do not use them**; the repository owner should rotate and remove them from git history if they are real credentials.
4. **No `LICENSE` file in repo root:** See [License](#-license) below.

---

## 🏗️ System Architecture

![ShopEase System Architecture](docs/architecture.svg)

### Request & Data Flow Walkthrough

| Step | Flow | Current Status | Details |
| :--- | :--- | :--- | :--- |
| **1** | User / Browser → Vite 7 + Proxy → React 19 SPA | Active | Vite serves the frontend on `:3000` and proxies `/api` requests to `http://localhost:5001`. The SPA defines 15 routes with Zustand state and React Query. |
| **2** | Browser UI → `src/utils/api.ts` (Axios) | Active | Attaches `Authorization: Bearer <token>` from `localStorage` (`auth-storage`). Uses `VITE_API_URL` (falls back to `http://localhost:5000/api` if unset). |
| **3** | Client → Security & Auth Middleware | Active | Incoming API requests pass through `helmet()`, `cors()` (single `FRONTEND_URL` origin), and `express-rate-limit` (`100` requests / `15` min). `/api/v1/nebula/*` verifies HMAC-SHA256 signatures with a 300-second replay window. |
| **4** | Middleware → Express 4 Server | Active | `backend/server.js` listens on `PORT` (default `5001`) and exposes `GET /api/health`. |
| **5** | Express Server → Route Handlers | Active | Dispatches to inline routes in `backend/server.js` and `createNebulaRouter(pool)` in `backend/routes/nebulaSync.js`. |
| **6** | Routes ↔ PostgreSQL (`pg` Pool) | Active | Auto-creates 9 tables on startup (`initializeDatabase()`); enables SSL (`rejectUnauthorized: false`) when `NODE_ENV=production`. |
| **7** | `POST /api/upload/image` → Cloudinary | Active | Multer validates image MIME types (`5 MB` max) in memory and streams uploads to the `shopease` Cloudinary folder. |
| **8** | Nebula AI Platform ↔ `/api/v1/nebula/*` | Active | Header links out to `VITE_NEBULA_URL` (`http://localhost:8080/`). Inbound webhooks use `X-Nebula-Signature` + `X-Nebula-Timestamp` and log `tx_id` for idempotency. |
| **9** | Backend → Optional / Planned Services | Template only | `env.example` includes placeholders for Stripe, SMTP/Nodemailer, Redis, and AWS S3; none are currently imported in app code. |

---

## ✨ Features & Implementation Status

### Implemented
- **Frontend SPA (`src/App.jsx`):** Home carousel, product listing & filters, product detail view, cart (`cartStore.ts`), checkout UI, orders/order detail views, login/register (`authStore.ts`), profile, and admin pages (`/admin`, `/admin/products`, `/admin/orders`, `/admin/users`), plus a **Nebula AI** link in the header (`VITE_NEBULA_URL`).
- **Backend Core (`backend/server.js`):** JWT registration/login/profile (`bcryptjs`, `10` salt rounds, `7d` token expiry), role-based admin dashboard stats, product catalog listing/featured/detail queries, Multer + Cloudinary image upload stream, rate limiting, Helmet, and CORS.
- **PostgreSQL Auto-Init:** Creates 9 tables automatically on boot (`users`, `categories`, `products`, `orders`, `order_items`, `reviews`, `wishlist`, `wallet_rewards`, `transaction_logs`).
- **Nebula Rewards & Search Integration:**
  - HMAC-verified idempotent webhook router (`/api/v1/nebula/sync-rewards`, `/api/v1/nebula/search`).
  - Wallet linking, reward sync, and transactional points redemption (`/api/integration/*`).

### Planned / Not Yet Wired
- Backend endpoints for `/api/orders`, `/api/cart`, `/api/products/:id/reviews`, `/api/wishlist`, and `/api/admin/{products,orders,users,analytics}`.
- **Stripe** payments (`stripe`, `@stripe/stripe-js` installed, not yet imported).
- **Email notifications** (`nodemailer` installed, not yet imported).
- **Redis** caching and **AWS S3** uploads (placeholders in `env.example` only).

---

## 🛠️ Tech Stack

### Frontend
- **React 19** (`^19.1.1`) & **TypeScript** (`^5.7.2`)
- **Vite 7** (`^7.1.2`) with `@` path aliases and `/api` dev proxy to `:5001`
- **Tailwind CSS** (`^3.4.7`), **PostCSS**, **Autoprefixer**, `clsx`, `tailwind-merge`
- **State & Data:** **Zustand** (`^4.5.0`), **React Query** (`^3.39.3`), **Axios** (`^1.11.0`)
- **Routing & UI:** **React Router DOM** (`^6.28.0`), **Lucide React** (`^0.460.0`), **React Hot Toast** (`^2.4.1`), **React Hook Form** (`^7.53.2`), **React Dropzone** (`^14.2.3`)

### Backend
- **Node.js** (ES Modules — `"type": "module"` in root `package.json`) & **Express 4** (`^4.21.2`)
- **PostgreSQL** via `pg` (`^8.13.1`)
- **Auth & Security:** `jsonwebtoken` (`^9.0.2`), `bcryptjs` (`^2.4.3`), `helmet` (`^8.0.0`), `cors` (`^2.8.5`), `express-rate-limit` (`^7.3.1`), Node `crypto` (HMAC-SHA256 + `timingSafeEqual`)
- **Uploads:** `multer` (`^1.4.5-lts.1`) + `cloudinary` (`^2.0.1`)

### Installed Packages Not Currently Imported
- `stripe`, `@stripe/stripe-js`, `nodemailer`, `recharts`, `styled-components`, `express-validator`

---

## 📦 Local Setup

### Prerequisites
- **Node.js** v18+ recommended (Vite 7 prefers `^20.19.0 || >=22.12.0`)
- **PostgreSQL** v12+ (local or managed provider such as Supabase, Neon, or Railway)
- **npm** (or yarn)

### 1. Clone the Repository
```bash
git clone https://github.com/Kushack07/shop-ease.git
cd shop-ease
```

### 2. Install Dependencies
Both frontend and backend share the root `package.json`:
```bash
npm install
```

### 3. Configure Environment Variables
```bash
cp env.example .env
```

Update `.env` with your local PostgreSQL connection string, JWT secret, Nebula webhook secret, and (if testing image uploads) Cloudinary credentials:
```env
PORT=5001
NODE_ENV=development
DATABASE_URL=postgresql://localhost:5432/shopease
JWT_SECRET=replace-with-a-long-random-secret
FRONTEND_URL=http://localhost:3000
VITE_API_URL=http://localhost:5001/api
VITE_NEBULA_URL=http://localhost:8080/
NEBULA_WEBHOOK_SECRET=replace-with-a-strong-hmac-secret
```

### 4. Create the PostgreSQL Database
```bash
createdb shopease
```
All 9 database tables are created automatically when `backend/server.js` starts.

### 5. Start the App
```bash
# Recommended: start Vite (:3000) and Express (:5001) together
npm run dev:full

# Or run separately in two terminals:
npm run dev       # Frontend -> http://localhost:3000
npm run server    # Backend  -> http://localhost:5001
```

Verify the backend is running:
```bash
curl http://localhost:5001/api/health
```

---

## 🌱 Seeding Sample Data & Creating an Admin User

The repository does not include a seed script yet. After starting the backend once (so tables are auto-created), you can insert starter categories/products and promote an admin user using `psql`:

```sql
-- Sample categories
INSERT INTO categories (name, slug, description, image)
VALUES
  ('Electronics', 'electronics', 'Gadgets and accessories', 'https://images.unsplash.com/photo-1468495244123-6c6c332eeece?w=800'),
  ('Fashion', 'fashion', 'Apparel and everyday wear', 'https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=800')
ON CONFLICT (slug) DO NOTHING;

-- Sample featured product
INSERT INTO products (name, description, price, original_price, images, category_id, brand, stock, sku, is_active, is_featured)
SELECT
  'Wireless Headphones',
  'Over-ear Bluetooth headphones with noise cancellation',
  99.99,
  149.99,
  ARRAY['https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=800'],
  id,
  'ShopEase Audio',
  25,
  'ELEC-WH-001',
  true,
  true
FROM categories WHERE slug = 'electronics'
ON CONFLICT (sku) DO NOTHING;
```

**Creating an admin account:** Register normally via `POST /api/auth/register` (or the `/register` UI), then promote that user in PostgreSQL:
```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';
```

---

## ⚙️ Environment Variables Reference

Variables are sourced from [`env.example`](env.example), `src/`, and `backend/`.

| Variable | Scope | Requirement | Default / Example | Read in Code? | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PORT` | Backend | Optional | `5001` | **Yes** (`backend/server.js`) | Express server port (matches Vite `/api` proxy). |
| `NODE_ENV` | Backend | Optional | `development` | **Yes** (`backend/server.js`) | Enables PostgreSQL SSL (`rejectUnauthorized: false`) when set to `production`. |
| `DATABASE_URL` | Backend | **Required** | `postgresql://localhost:5432/shopease` | **Yes** (`backend/server.js`) | PostgreSQL connection string. |
| `JWT_SECRET` | Backend | **Required (prod)** | `your-super-secret-jwt-key-...` | **Yes** (`backend/server.js`) | JWT signing secret (falls back to `'your-secret-key'` if unset). |
| `FRONTEND_URL` | Backend | Required for CORS | `http://localhost:3000` | **Yes** (`backend/server.js`) | Single allowed CORS origin with `credentials: true`. |
| `NEBULA_WEBHOOK_SECRET` | Backend | **Required (prod)** | `your-nebula-webhook-secret-...` | **Yes** (`middleware/hmacAuth.js`) | HMAC-SHA256 secret for `/api/v1/nebula/*` (falls back to `'super-secret-hmac-key'`). |
| `CLOUDINARY_CLOUD_NAME` | Backend | For uploads | `your-cloud-name` | **Yes** (`backend/server.js`) | Cloudinary cloud name for `/api/upload/image`. |
| `CLOUDINARY_API_KEY` | Backend | For uploads | `your-api-key` | **Yes** (`backend/server.js`) | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Backend | For uploads | `your-api-secret` | **Yes** (`backend/server.js`) | Cloudinary API secret. |
| `VITE_API_URL` | Frontend | **Recommended** | `http://localhost:5001/api` | **Yes** (`src/utils/api.ts`) | API base URL (falls back to `http://localhost:5000/api` if unset). |
| `VITE_NEBULA_URL` | Frontend | Optional | `http://localhost:8080/` | **Yes** (`components/layout/Header.tsx`) | Destination URL for the header **Nebula AI** button. |
| `STRIPE_SECRET_KEY` | Backend | Optional / Planned | `sk_test_...` | No | Placeholder for future Stripe checkout integration. |
| `STRIPE_PUBLISHABLE_KEY` | Frontend/Backend | Optional / Planned | `pk_test_...` | No | Placeholder for future Stripe Elements integration. |
| `SMTP_HOST` | Backend | Optional / Planned | `smtp.gmail.com` | No | Placeholder for future Nodemailer emails. |
| `SMTP_PORT` | Backend | Optional / Planned | `587` | No | Placeholder SMTP port. |
| `SMTP_USER` | Backend | Optional / Planned | `your-email@gmail.com` | No | Placeholder SMTP username. |
| `SMTP_PASS` | Backend | Optional / Planned | `your-app-password` | No | Placeholder SMTP password/app password. |
| `REDIS_URL` | Backend | Optional / Planned | `redis://localhost:6379` | No | Placeholder for future Redis caching/sessions. |
| `AWS_ACCESS_KEY_ID` | Backend | Optional / Planned | `your-aws-access-key` | No | Placeholder for optional S3 upload alternative. |
| `AWS_SECRET_ACCESS_KEY` | Backend | Optional / Planned | `your-aws-secret-key` | No | Placeholder AWS secret key. |
| `AWS_REGION` | Backend | Optional / Planned | `us-east-1` | No | Placeholder AWS region. |
| `AWS_S3_BUCKET` | Backend | Optional / Planned | `your-s3-bucket-name` | No | Placeholder S3 bucket name. |

---

## 📜 Available Scripts (`package.json`)

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite frontend dev server on `http://localhost:3000`. |
| `npm run server` | Start Express backend via `node backend/server.js` (default `:5001`). |
| `npm run dev:full` | Run both frontend and backend concurrently via `concurrently`. |
| `npm run build` | Build production frontend bundle to `dist/`. |
| `npm run lint` | Run ESLint across the repository (`eslint .`). |
| `npm run preview` | Preview the built `dist/` bundle locally. |

*(No automated test scripts such as `npm test`, `npm run test:server`, or `npm run test:all` exist in `package.json` yet.)*

---

## 📊 API Reference

All implemented routes below are verified against [`backend/server.js`](backend/server.js) and [`backend/routes/nebulaSync.js`](backend/routes/nebulaSync.js). Base URL: `http://localhost:5001`.

### Health & Auth
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Health check (`{ success: true, message: 'Server is running' }`). |
| `POST` | `/api/auth/register` | Public | Create user (`email`, `password`, `firstName`, `lastName`) and return JWT. |
| `POST` | `/api/auth/login` | Public | Authenticate user (`email`, `password`) and return JWT. |
| `GET` | `/api/auth/profile` | JWT | Return current user profile. |

### Products & Uploads
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/products` | Public | Paginated active products (`page`, `limit`, `category`, `search`, `sortBy`, `sortOrder`). *(Note: `Products.tsx` sends `sortBy=createdAt`, whereas SQL column is `created_at`.)* |
| `GET` | `/api/products/featured` | Public | Up to 8 active featured products. |
| `GET` | `/api/products/:id` | Public | Active product detail joined with category name. |
| `GET` | `/api/products/categories` | Public | List categories *(known bug: declared after `/api/products/:id`, so Express currently matches `/categories` as `:id = "categories"`)*. |
| `POST` | `/api/upload/image` | None currently | Multipart field `image` (`<= 5 MB`, `image/*`) uploaded to Cloudinary folder `shopease`. |

### Admin
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/dashboard` | JWT + `admin` role | Counts for `users`, `products`, `orders`, and delivered order `sales`. |

### Nebula HMAC Webhook Router (`/api/v1/nebula`)
Secured by [`backend/middleware/hmacAuth.js`](backend/middleware/hmacAuth.js). Clients must send:
- `X-Nebula-Timestamp`: Unix epoch seconds (rejected with `401` if older than `300` seconds).
- `X-Nebula-Signature`: hex-encoded HMAC-SHA256 digest of `` `${timestamp}.${JSON.stringify(req.body)}` `` signed with `NEBULA_WEBHOOK_SECRET` (verified via `crypto.timingSafeEqual`).

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `PATCH` | `/api/v1/nebula/sync-rewards` | HMAC-SHA256 | Idempotently credits `stardust_earned` to `wallet_address` using `transaction_logs.tx_id` (`{ tx_id, wallet_address, stardust_earned, action_type }`). |
| `POST` | `/api/v1/nebula/search` | HMAC-SHA256 | Searches up to 5 products matching `{ query }` by name or description. |

### Nebula Integration Endpoints (`/api/integration`)
*(Note: No auth or HMAC middleware is currently attached to these three endpoints.)*

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/integration/link-wallet` | Links `{ email, wallet_address }` in `wallet_rewards` (upsert on `wallet_address`). |
| `POST` | `/api/integration/sync-rewards` | Increments `stardust_balance` for `{ wallet_address, stardust_earned }`. |
| `POST` | `/api/integration/redeem` | Runs a PostgreSQL transaction (`BEGIN`/`COMMIT`/`ROLLBACK`) to deduct `stardust_cost` and create a paid `stardust_points` order + `order_items` row for `{ wallet_address, product_id, stardust_cost }`. |

> **Not yet implemented:** `src/utils/api.ts` defines endpoint paths for `/orders`, `/cart`, `/products/:id/reviews`, `/wishlist`, `/auth/logout`, `/auth/refresh`, `/products/search`, `/products/:id/related`, and `/admin/{users,products,orders,analytics}`, which are not currently mounted in `backend/server.js`.

---

## 🗄️ Database Schema (Auto-Created in PostgreSQL)

`initializeDatabase()` in [`backend/server.js`](backend/server.js) executes `CREATE TABLE IF NOT EXISTS` for 9 tables on startup:

1. `users` — accounts, bcrypt `password_hash`, `role` (`'user'` / `'admin'`), `avatar`
2. `categories` — hierarchical categories (`slug` unique, self-referencing `parent_id`)
3. `products` — pricing, `images TEXT[]`, `category_id`, `stock`, unique `sku`, `specifications JSONB`, `is_active`, `is_featured`
4. `orders` — order totals, `status`, `payment_status`, `payment_method`, `shipping_address JSONB`, `tracking_number`
5. `order_items` — line items referencing `orders` (`ON DELETE CASCADE`) and `products`
6. `reviews` — ratings (`1–5`), `title`, `comment`, `images TEXT[]`, `is_verified`
7. `wishlist` — unique `(user_id, product_id)` bookmarks
8. `wallet_rewards` — Nebula wallet links (`wallet_address` PK, `user_id`, `stardust_balance`, `last_sync`)
9. `transaction_logs` — idempotency ledger (`tx_id` PK, `wallet_address`, `amount`, `action_type`)

---

## 📁 Project Structure

```text
shop-ease/
├── docs/
│   └── architecture.svg            # AWS-style system architecture diagram
├── backend/
│   ├── middleware/
│   │   └── hmacAuth.js             # HMAC-SHA256 + 300s replay check for Nebula
│   ├── routes/
│   │   └── nebulaSync.js           # /api/v1/nebula webhook & search router
│   └── server.js                   # Express API entry point & DB bootstrap
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── components/
│   │   ├── layout/                 # Header.tsx (VITE_NEBULA_URL), Footer.tsx
│   │   ├── products/               # ProductCard.tsx
│   │   └── ui/                     # Button.tsx, Card.tsx, Input.tsx
│   ├── pages/
│   │   ├── admin/                  # Dashboard, Orders, Products, Users
│   │   ├── auth/                   # Login.tsx, Register.tsx
│   │   ├── Cart.tsx
│   │   ├── Checkout.tsx
│   │   ├── Home.tsx
│   │   ├── NotFound.tsx
│   │   ├── OrderDetail.tsx
│   │   ├── Orders.tsx
│   │   ├── ProductDetail.tsx
│   │   ├── Products.tsx
│   │   └── Profile.tsx
│   ├── store/
│   │   ├── authStore.ts            # Zustand auth store (persisted)
│   │   └── cartStore.ts            # Zustand cart store
│   ├── types/
│   │   └── index.ts
│   ├── utils/
│   │   ├── api.ts                  # Axios instance & endpoint constants
│   │   └── cn.ts
│   ├── App.jsx                     # Active entry imported by src/main.jsx
│   ├── App.tsx                     # Unused duplicate router file
│   ├── index.css
│   └── main.jsx
├── shopease/                       # Unmodified Vite + React starter (cleanup candidate)
├── l, l.pub                        # Root keypair files (do not use; review/remove)
├── env.example                     # Aligned environment variable template
├── eslint.config.js
├── index.html                      # Loads /src/main.jsx
├── package.json                    # Shared frontend + backend dependencies & scripts
├── postcss.config.js
├── tailwind.config.js              # Custom primary/secondary/accent theme palette
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.js                  # Port 3000 + /api -> http://localhost:5001 proxy
```

---

## 🎨 Customization & Reusability Guide

- **Branding & Title:** Update `<title>` in [`index.html`](index.html) (currently `"Vite + React"`), the logo/name in [`src/components/layout/Header.tsx`](src/components/layout/Header.tsx), and footer copy in [`src/components/layout/Footer.tsx`](src/components/layout/Footer.tsx).
- **Color Palette & Fonts:** Edit `theme.extend.colors` (`primary`, `secondary`, `accent`) and `fontFamily` in [`tailwind.config.js`](tailwind.config.js).
- **Hero Banners & Fallback Catalog:** Update `heroBanners`, `getMockProducts()`, and `getMockCategories()` in [`src/pages/Home.tsx`](src/pages/Home.tsx).
- **Currency Formatting:** Change the default `'USD'` / `'en-US'` locale in `apiHelper.formatCurrency` inside [`src/utils/api.ts`](src/utils/api.ts).
- **Nebula AI Integration:** Point `VITE_NEBULA_URL` to your companion app URL (or remove the button in `Header.tsx`) and rotate `NEBULA_WEBHOOK_SECRET` in both services.
- **Image Uploads / Payments:** Swap Cloudinary in `POST /api/upload/image` if using AWS S3, and wire Stripe routes when adding live checkout.

---

## 🚀 Deployment Guide

### Frontend (Vercel / Netlify)
- **Build command:** `npm run build`
- **Output directory:** `dist`
- **Environment variables:**
  - `VITE_API_URL=https://<your-backend-domain>/api`
  - `VITE_NEBULA_URL=https://<your-nebula-app-domain>/` (optional)

### Backend (Render / Railway / Heroku) + Managed PostgreSQL
1. Provision PostgreSQL (e.g., Supabase, Neon, Railway, or Render Postgres).
2. Configure build command `npm install` and start command `node backend/server.js` (or `npm run server`).
3. Set required environment variables:
   - `NODE_ENV=production`
   - `PORT` (typically injected by the host)
   - `DATABASE_URL`
   - `JWT_SECRET` (strong random secret)
   - `NEBULA_WEBHOOK_SECRET` (strong random secret)
   - `FRONTEND_URL=https://shop-ease-1.vercel.app` (exact origin, no trailing slash)
   - `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
4. Verify `GET https://<your-backend-domain>/api/health`.

### Pre-Production Security & Hygiene Checklist
- [ ] Parameterize `sortBy` (allowlist), `sortOrder`, `category`, and `search` in `GET /api/products` (`backend/server.js` lines 364, 376, 379) and align `Products.tsx` `sortBy` (`created_at` vs `createdAt`).
- [ ] Move `GET /api/products/categories` above `GET /api/products/:id` in `backend/server.js`.
- [ ] Add authentication middleware to `POST /api/upload/image` and `/api/integration/*`.
- [ ] Fix default fallback in `src/utils/api.ts` (`:5000/api` → `:5001/api`).
- [ ] Check signature buffer length before `crypto.timingSafeEqual` in `backend/middleware/hmacAuth.js` to avoid `RangeError` on malformed headers.
- [ ] Rotate/remove committed root `l` / `l.pub` files if real keys, remove unused `shopease/` template folder, and consolidate `src/App.jsx` vs `src/App.tsx`.

---

## 🤝 Contributing

1. Fork the repository on GitHub.
2. Create a feature branch (`git checkout -b docs/your-change`).
3. Verify frontend checks (`npm run lint` and `npm run build`).
4. Commit your changes and push the branch to your fork.
5. Open a pull request against `main` referencing the relevant issue.

---

## 📄 License

**No `LICENSE` file currently exists in the repository root.** Please add an explicit license file (for example, MIT) before redistributing or accepting licensed external contributions.

---

## 🆘 Support

For questions, bug reports, or feature requests, open an issue in [Kushack07/shop-ease/issues](https://github.com/Kushack07/shop-ease/issues).
