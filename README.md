# Multi-Vendor E-Commerce Platform

A **Multi-Vendor E-Commerce Frontend** built with **Next.js 16, React 18, TypeScript, and Tailwind CSS** — a unified marketplace storefront with role-based dashboards for **admins, sellers (vendors), and customers**, full **i18n (English / فارسی RTL)**, and real-time chat.

> ⚠️ **This repository is frontend-only.** It requires the companion **Marketplace API** (Django REST, running on `http://localhost:5000` by default) for all data, authentication, and orders. Without it, only static pages render.

---

## 📸 Screenshots

| Login — customer / seller / admin tabs | Persian storefront (RTL, `/fa`) |
|----------------------------------------|---------------------------------|
| ![Login page](docs/screenshots/login.png) | ![Persian RTL storefront](docs/screenshots/home-fa.png) |

---

## ✨ Features

### 🛒 **Core E-Commerce**
- Multi-vendor marketplace with vendor stores
- Product catalog with categories and collections
- Shopping cart, wishlist, and secure checkout (shipping + payment steps)
- Order history and order details
- Product reviews and ratings

### 🏪 **Role Dashboards**
- **Customer:** dashboard, orders, chat with sellers
- **Seller:** dashboard, product management (CRUD), orders, sales reports, payments, chat — plus account-pending/deactivated states
- **Admin:** dashboard, product & category management, seller approvals, sales reports, content management (CMS), payment requests, chat

### 🌍 **Internationalization**
- Locales: **`en`** (default) and **`fa`** (RTL support)
- Powered by [next-intl](https://next-intl-docs.vercel.app/) with locale-prefixed, SEO-friendly URLs (`/en/...`, `/fa/...`)
- Translations in `messages/en.json` and `messages/fa.json`

### 🔐 **Authentication & Authorization**
- Custom JWT auth against the Marketplace API (access token stored in localStorage + cookie, role stored in an `authRole` cookie)
- Route protection via [`proxy.ts`](proxy.ts) — Next.js 16's renamed middleware (there is deliberately no `middleware.ts`)
- Optional **Google SSO** via NextAuth (enabled only when `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` are set)

### 💬 **Real-time**
- In-app messaging (customer ↔ seller ↔ admin) via **Socket.IO**

### 🎨 **UI/UX**
- Responsive design (mobile, tablet, desktop)
- Dark/light mode ([next-themes](https://github.com/pacocoursey/next-themes))
- Radix UI primitives + shadcn-style components

---

## 🛠 Tech Stack

- [Next.js 16](https://nextjs.org/) (App Router) + [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/) + [Radix UI](https://www.radix-ui.com/) + [@base-ui/react](https://base-ui.com/)
- [Zustand](https://github.com/pmndrs/zustand) — state management
- [next-intl](https://next-intl-docs.vercel.app/) — i18n
- [Axios](https://axios-http.com/) — API client (proxied through Next.js API routes)
- [Socket.IO client](https://socket.io/) — real-time chat
- [NextAuth.js](https://next-auth.js.org/) — optional Google SSO
- **Package manager: [pnpm](https://pnpm.io/) 9** (pinned in the Dockerfiles; npm/yarn are not supported — `package-lock.json` is gitignored)

---

## 💻 Installation

### Prerequisites
- **Node.js 20.9+** (required by Next.js 16)
- **pnpm 9** (`corepack enable` if needed)
- Git
- The **Marketplace API** (Django REST) running at `http://localhost:5000` — see the note above

### Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/alijamshidy/multi-vendor-ecommerce.git
   cd multi-vendor-ecommerce
   ```

2. **Install dependencies:**
   ```bash
   pnpm install
   ```

3. **Set up environment variables:**
   ```bash
   cp .env.example .env.local
   ```
   Edit `.env.local` (see [Environment Variables](#-environment-variables)).

4. **Run the development server:**
   ```bash
   pnpm dev
   ```

5. **Build for production:**
   ```bash
   pnpm build
   pnpm start
   ```

The application starts at `http://localhost:3000`.

### Docker

```bash
docker compose up --build
```

- Single `web` service (Node 20 Alpine, multi-stage pnpm build, Next.js standalone output)
- Host port **`3002`** → container port 3000 (override with `PORT`)
- Inside Docker, set `MARKETPLACE_API_URL=http://host.docker.internal:5000` so the container can reach the API on your host

---

## ⚙ Environment Variables

All variables are in [`.env.example`](.env.example):

| Variable | Description | Default |
|----------|-------------|---------|
| `MARKETPLACE_API_URL` | Django API origin used **server-side** (API proxy) | `http://localhost:5000` |
| `NEXT_PUBLIC_MARKETPLACE_API_URL` | Public API origin (media URLs), docker build arg | `http://localhost:5000` |
| `NEXT_PUBLIC_WEBSITE_URL` | Public site URL (share links), docker build arg | `http://localhost:3000` |
| `NEXTAUTH_SECRET` | Secret for the optional Google SSO route | — |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID (optional) | — |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret (optional) | — |

**Architecture note:** browser code calls axios with baseURL `/api`, which is proxied by `app/api/[...path]/route.ts` to `${MARKETPLACE_API_URL}/api/...`. Server-side code calls the Django API directly. Never call port 5000 from browser code.

---

## 📁 Folder Structure

```
multi-vendor-ecommerce/
├── app/
│   ├── [locale]/            # i18n locale routing (en, fa)
│   │   ├── (auth)/          # login, register, reset_password
│   │   ├── admin/           # Admin dashboard (products, categories, sellers, sales, chat, content, payment-request)
│   │   ├── seller/          # Seller dashboard (products CRUD, orders, sales, payments, chat)
│   │   ├── customer/        # Customer dashboard, chat, categories, collections
│   │   ├── products/        # Catalog + [id]
│   │   ├── categories/      # + [slug]
│   │   ├── collections/     # + [slug]
│   │   ├── cart/            # Cart
│   │   ├── checkout/        # Checkout (+ payment, shipping)
│   │   ├── orders/          # Orders + [orderId]
│   │   ├── wishlist/        # Wishlist
│   │   ├── profile/         # Profile (+ change-password)
│   │   ├── dashboard/       # Role dashboard entry
│   │   └── ...              # about, blog, contact, reviews, unauthorized
│   ├── api/
│   │   ├── [...path]/       # Proxy to the Django Marketplace API
│   │   └── auth/            # NextAuth (Google SSO)
│   └── layout.tsx           # Root layout + providers
├── components/              # admin/, auth/, catalog/, commerce/, filter/, form/,
│   │                        # global/, home/, layout/, navbar/, orders/, pages/,
│   │                        # products/, reviews/, seo/, sidebar/, single-product/, ui/
├── context/                 # React Context providers
├── hooks/                   # Custom React hooks
├── i18n/                    # next-intl (routing, navigation, request)
├── lib/                     # API proxy, API types, mappers
├── messages/                # en.json, fa.json
├── store/                   # Zustand stores
├── types/                   # TypeScript types
├── utils/                   # Utility functions
├── proxy.ts                 # Next.js 16 middleware — route & role protection
├── docker-compose.yml
├── Dockerfile / Dockerfile.dev
├── .env.example
└── AGENTS.md                # AI-agent / contributor guide (architecture, endpoints, conventions)
```

---

## 🚀 Demo

### Access the application (after `pnpm dev` and a running API):
- **Homepage:** `http://localhost:3000` (redirects to `/en`)
- **Admin dashboard:** `http://localhost:3000/en/admin/dashboard`
- **Seller dashboard:** `http://localhost:3000/en/seller/dashboard`
- **Customer dashboard:** `http://localhost:3000/en/customer/dashboard`
- **Persian (RTL):** `http://localhost:3000/fa`

> ℹ️ There are no demo accounts in this repo — users come from the Marketplace API's database (create them there, then log in through the UI).

---

## 📦 Available Scripts

| Script | Description |
|--------|-------------|
| `pnpm dev` | Start development server |
| `pnpm build` | Build for production |
| `pnpm start` | Start production server |
| `pnpm lint` | Run ESLint |

---

## 🎯 Project Roadmap

- [x] Core e-commerce functionality
- [x] Multi-vendor role dashboards (admin / seller / customer)
- [x] Internationalization (en + fa RTL)
- [x] Real-time chat
- [ ] Advanced analytics
- [ ] AI-powered recommendations

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

> See [AGENTS.md](AGENTS.md) for the architecture overview, API conventions, and coding guidelines.

---

## 📜 License

This project is **private** and all rights are reserved.

---

## 🆘 Support

For support, please open an issue or contact the maintainer.

---

## 🏷 Topics

`nextjs`, `react`, `typescript`, `ecommerce`, `multi-vendor`, `marketplace`, `tailwindcss`, `zustand`, `i18n`, `rtl`, `dashboard`, `socket-io`, `frontend`
