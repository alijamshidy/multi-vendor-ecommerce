# Multi-Vendor E-Commerce

A multi-vendor e-commerce frontend built with Next.js, TypeScript, Tailwind CSS, Zustand, and a marketplace API backend. The app supports public storefront browsing, customer workflows, seller dashboards, admin management, authentication, multilingual routing, and RTL-friendly UI.

## Screenshot

Add screenshots to `docs/screenshots/` and update the links below:

```md
![Storefront](docs/screenshots/storefront.png)
![Seller dashboard](docs/screenshots/seller-dashboard.png)
![Admin dashboard](docs/screenshots/admin-dashboard.png)
```

## Features

- Public storefront with categories, collections, product pages, cart, wishlist, and checkout
- Customer dashboard with orders, profile, reviews, and chat
- Seller dashboard with products, orders, payments, sales, and account status pages
- Admin dashboard for categories, products, sellers, sales, content, chat, and payment requests
- Authentication with password and OTP-based flows
- API proxy layer for backend communication
- Multilingual routing with English/Persian support and RTL-ready layout
- Zustand stores for auth, cart, products, orders, sellers, reviews, wishlist, chat, and payments
- Dockerfile and Docker Compose support

## Tech Stack

- Next.js 16
- React 18
- TypeScript
- Tailwind CSS 4
- Zustand
- Axios
- NextAuth
- Radix UI
- Framer Motion
- Socket.IO Client
- Docker

## Installation

Clone the repository:

```bash
git clone https://github.com/alijamshidy/multi-vendor-ecommerce.git
cd multi-vendor-ecommerce
```

Install dependencies:

```bash
pnpm install
```

Create `.env.local`:

```bash
cp .env.example .env.local
```

Start the development server:

```bash
pnpm dev
```

Open `http://localhost:3000`.

### Docker

```bash
docker compose up --build
```

The compose file maps the app to `http://localhost:3002` by default.

## Environment Variables

Create `.env.local` with these values:

```env
MARKETPLACE_API_URL=http://localhost:5000
NEXT_PUBLIC_MARKETPLACE_API_URL=http://localhost:5000
NEXT_PUBLIC_WEBSITE_URL=http://localhost:3000

NEXTAUTH_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

## Folder Structure

```text
.
├── app/
│   ├── api/
│   └── [locale]/
│       ├── (auth)/
│       └── (default)/
├── components/
│   ├── admin/
│   ├── auth/
│   ├── catalog/
│   ├── commerce/
│   ├── layout/
│   ├── pages/
│   └── ui/
├── context/
├── hooks/
├── i18n/
├── lib/
├── messages/
├── public/
├── store/
├── types/
└── utils/
```

## Demo

No public demo URL is configured for this repository yet.

When deployed, add the URL here:

```md
Live demo: https://your-demo-url.com
```

## Repository Metadata

Suggested description:

```text
Multi-vendor e-commerce frontend with Next.js, TypeScript, seller/admin dashboards, multilingual routing, chat, cart, checkout, and marketplace API integration.
```

Suggested topics:

```text
nextjs, typescript, ecommerce, marketplace, multi-vendor, seller-dashboard, admin-dashboard, zustand, tailwindcss, docker
```
