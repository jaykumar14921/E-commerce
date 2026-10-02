# 🛒 GroceryBucket — E-commerce

A full-stack **grocery e-commerce web app** with **Google sign-in** and **Razorpay** payment integration. Browse a live grocery catalog, filter by category, manage a cart, and check out with India's most popular payment gateway — all behind Google OAuth authentication.

![Express](https://img.shields.io/badge/Express-5-black?logo=express&logoColor=white)
![Passport](https://img.shields.io/badge/Passport-Google%20OAuth2-34a853?logo=google&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-Payments-3395ff?logo=razorpay&logoColor=white)
![MongoDB](https://img.shields.io/badge/Sessions-MongoDB-47a248?logo=mongodb&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952b3?logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-blue)

---

## ✨ Features

- 🏪 **Live grocery storefront** — product catalog fetched from a REST API, with category & sub-category filters (Fruits & Vegetables, Atta & Rice, Dairy & Breakfast, Beverages, Personal Care, Instant Food, Oil & Masala)
- 📄 **Client-side pagination** — 28 products per page, filter-aware (switching pages keeps your category selection)
- 🔍 **Product detail modal** — image, unit, type, price, description, FSSAI license, country of origin, and shelf life
- 🛒 **Shopping cart** — add items, increment/decrement quantities, remove items, live total (₹) and item-count badge, toast notifications
- 🔐 **Google OAuth 2.0 login** — one-click sign-in via `passport-google-oauth20`; sessions persisted in MongoDB
- 👤 **Profile page** — avatar, name, and email after login
- 💳 **Razorpay checkout** — server-side order creation, standard checkout popup, and **HMAC-SHA256 signature verification** on payment success
- 📱 **Responsive UI** — mobile-adaptive cards, sticky header & category bar (Bootstrap 5 + vanilla JS + jQuery)
- 🛡️ **Production-hardened server** — startup env validation, `trust proxy` for platforms like Render, secure `SameSite=None` cookies in production, hidden stack traces, graceful shutdown on `SIGTERM`/`SIGINT`

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│  Frontend — static pages (public/, served by Express)│
│  ├─ index.html    → storefront, catalog, cart        │
│  ├─ login.html    → login card (Google OAuth wired)  │
│  ├─ signup.html   → signup card (Google OAuth wired) │
│  └─ index2.html   → secondary page                   │
│        │  fetches catalog from                       │
│        ▼  https://imposterapi-5.onrender.com/data    │
│  External grocery catalog REST API                   │
└──────────────────────┬──────────────────────────────┘
                       │  /auth/*  ·  /api/razorpay/*
                       ▼
┌─────────────────────────────────────────────────────┐
│  Backend — Express 5 (index.js)                      │
│  ├─ Passport Google OAuth 2.0  → /auth/google        │
│  ├─ express-session + connect-mongo (24h cookies)    │
│  ├─ Razorpay SDK               → create & verify     │
│  │                                orders (HMAC-SHA256)│
│  └─ express.static → serves public/                  │
└─────────────────────────────────────────────────────┘
```

**Payment flow:**

1. Cart "Check Out" → `POST /api/razorpay/create-order` (amount converted to paise, `payment_capture: 1`)
2. Frontend opens Razorpay Checkout with the order ID + public key from `GET /api/razorpay/key`
3. On success, `POST /api/razorpay/verify-payment` recomputes `HMAC-SHA256(order_id|payment_id, key_secret)` and compares signatures
4. Match → order confirmed, cart cleared; mismatch → rejected

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) 18+
- A [Google Cloud OAuth 2.0 Client](https://console.cloud.google.com/apis/credentials) (Web application)
- A [Razorpay](https://dashboard.razorpay.com) account (Test mode keys work fine)
- A MongoDB instance (optional in development, **required in production**)

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/jaykumar14921/E-commerce.git
cd E-commerce

# 2. Install dependencies
npm install

# 3. Create your .env
cp .env.example .env   # (or create it manually — see below)
```

### Environment variables

| Variable | Required | Description |
|----------|:--------:|-------------|
| `GOOGLE_CLIENT_ID` | ✅ | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | ✅ | Google OAuth client secret |
| `GOOGLE_CALLBACK_URL` | ✅ | e.g. `http://localhost:3000/auth/google/callback` |
| `SESSION_SECRET` | ✅ | Random string for signing session cookies |
| `RAZOR_PAY_KEY_ID` | ✅ | Razorpay Key ID (`rzp_test_...` / `rzp_live_...`) |
| `RAZOR_PAY_KEY_SECRET` | ✅ | Razorpay Key Secret |
| `MONGO_URI` | ⚠️ prod | MongoDB connection string for session store |
| `PORT` | ➖ | Defaults to `3000` |
| `NODE_ENV` | ➖ | `production` enables secure cookies & strict error handling |

The server **refuses to start** if any required variable is missing, and exits in production if MongoDB can't be initialized (no silent memory-store fallbacks).

### Run

```bash
npm start        # → http://localhost:3000
```

> **Google OAuth setup:** add `http://localhost:3000/auth/google/callback` to the *Authorized redirect URIs* in your Google Cloud Console OAuth client.

---

## 🌐 API Reference

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/` | Storefront (`public/index.html`) |
| `GET` | `/auth/google` | Start Google OAuth flow |
| `GET` | `/auth/google/callback` | OAuth callback → redirects to `/profile` |
| `GET` | `/profile` | Profile page (requires login) |
| `GET` | `/logout` | Destroy session, redirect home |
| `GET` | `/api/razorpay/key` | Public Razorpay key ID for the checkout popup |
| `POST` | `/api/razorpay/create-order` | Body: `{ amount, currency, receipt }` → Razorpay order |
| `POST` | `/api/razorpay/verify-payment` | Body: `{ razorpay_order_id, razorpay_payment_id, razorpay_signature }` → `{ success }` |

### Create order — request/response

```bash
curl -X POST http://localhost:3000/api/razorpay/create-order \
  -H "Content-Type: application/json" \
  -d '{"amount": 499, "currency": "INR"}'
```

```json
{ "success": true, "order": { "id": "order_Nxx...", "amount": 49900, "currency": "INR", ... } }
```

### Verify payment

```json
{ "success": true, "message": "Payment verified successfully",
  "payment_id": "pay_Nxx...", "order_id": "order_Nxx..." }
```

---

## 🐳 Docker

A `dockerfile` is included that serves the **static frontend** with nginx:

```bash
docker build -t grocerybucket-frontend .
docker run -p 8080:80 grocerybucket-frontend
```

> ⚠️ The container only serves `public/` — Google login and Razorpay need the Express server, so for full functionality run `npm start` (the Express app serves the same static files *and* the API).

---

## 📂 Project Structure

```
E-commerce/
├── index.js            # Express app: OAuth, sessions, Razorpay, static files
├── package.json        # "start": "node index.js"
├── dockerfile          # nginx static server for public/
├── .gitignore
├── public/
│   ├── index.html      # storefront — catalog, filters, pagination, cart, checkout
│   ├── index2.html     # secondary page
│   ├── login.html      # login (Google OAuth button → /auth/google)
│   ├── signup.html     # signup (Google OAuth button → /auth/google)
│   └── assets/         # images & icons
└── node_modules/       # ⚠️ committed to git (see notes)
```

---

## 🛣️ Roadmap / Known Limitations

- [ ] **Cart is in-memory only** — it lives in browser JS and is lost on refresh; no order/payment persistence yet (`verify-payment` has a `TODO` to save orders to a database).
- [ ] **Email/password login & signup are UI stubs** — the forms submit to a `TODO`; only the Google OAuth buttons are functional.
- [ ] **No user database** — the OAuth profile is stored directly in the session; there's no accounts/orders model.
- [ ] **Frontend hits a hard-coded external catalog API** (`imposterapi-5.onrender.com`) — make it configurable via env.
- [ ] **Don't commit `node_modules/`** — remove it from tracking and keep only `package-lock.json`.
- [ ] The npm `crypto` package is deprecated — Node's built-in `crypto` module is used instead and the dependency can be dropped.
- [ ] `cors` is listed in `package.json` but not used by the server.

## 🤝 Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feat/amazing-feature`
3. Commit: `git commit -m "feat: add amazing feature"`
4. Push: `git push origin feat/amazing-feature`
5. Open a Pull Request

## 📄 License

ISC (see `package.json`).

---

Built with Express, Passport, Razorpay, MongoDB, Bootstrap & jQuery.
