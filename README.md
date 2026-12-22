# Multi-vendor e-commerce frontend

A Next.js 16 marketplace storefront with separate dashboards for admins, sellers, and customers. It supports English and Persian (RTL) and talks to the [nodejs-ecommerce-api](https://github.com/alijamshidy/nodejs-ecommerce-api) backend.

![Login page with customer, seller, and admin tabs](docs/screenshots/login.png)

> [!IMPORTANT]
> This repository contains the frontend only. Every page that reads or writes data needs the Marketplace API running on `http://localhost:5000`.

## Features

- Storefront: categories, collections, product pages with reviews and ratings, cart, wishlist, and a two-step checkout (shipping, payment)
- Customer area: dashboard, orders and order details, profile, password change, and chat
- Seller area: product create, edit, and list, orders, sales, payments, discounted products, and chat. Sellers with a `pending` or `deactive` account status see a restricted set of pages
- Admin area: dashboard, categories, products, seller approval, sales, content management, payment requests, and chat
- Authentication: password login, OTP login, registration, password reset, and optional Google sign-in through NextAuth
- Internationalization: `en` (default) and `fa` with RTL layout, using `next-intl` and locale-prefixed URLs such as `/en/products` and `/fa/products`
- Real-time chat between customers, sellers, and admins over Socket.IO
- Light and dark themes

## Tech stack

- [Next.js 16](https://nextjs.org/) (App Router), [React 18](https://react.dev/), and [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS 4](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), and shadcn-style components
- [Zustand](https://zustand.docs.pmnd.rs/) for state, [Axios](https://axios-http.com/) for HTTP, and [Zod](https://zod.dev/) for validation
- [next-intl](https://next-intl.dev/) for translations in `messages/en.json` and `messages/fa.json`
- [Socket.IO client](https://socket.io/) for chat

## Getting started

### Prerequisites

- Node.js 20.9 or later
- [pnpm](https://pnpm.io/) 9 (`corepack enable` activates it)
- The [Marketplace API](https://github.com/alijamshidy/nodejs-ecommerce-api) running on port 5000

### Run locally

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/alijamshidy/multi-vendor-ecommerce.git
   cd multi-vendor-ecommerce
   pnpm install
   ```

2. Create the environment file and adjust the values:

   ```bash
   cp .env.example .env.local
   ```

3. Start the development server:

   ```bash
   pnpm dev
   ```

The app runs at `http://localhost:3000` and redirects to `/en`. The Persian storefront is at `/fa`.

The API has no registered users on a fresh database. Seed it with `npm run seed` in the API repository, or register an account through the UI.

### Run with Docker

```bash
docker compose up --build
```

The `web` service builds a standalone Next.js image and serves it on `http://localhost:3002`. Inside the container, `MARKETPLACE_API_URL` points to `http://host.docker.internal:5000` so the container reaches the API on your host.

## Environment variables

[`.env.example`](.env.example) lists every variable.

| Variable | Description | Default |
| --- | --- | --- |
| `MARKETPLACE_API_URL` | API origin used by server-side code and the `/api` proxy | `http://localhost:5000` |
| `NEXT_PUBLIC_MARKETPLACE_API_URL` | API origin used for media URLs and the chat socket | `http://localhost:5000` |
| `NEXT_PUBLIC_WEBSITE_URL` | Public site URL used in share links | `http://localhost:3000` |
| `NEXTAUTH_SECRET` | Secret for the optional Google sign-in route | empty |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID. Google sign-in stays off until both Google values are set | empty |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret | empty |

## How requests and access control work

Browser code calls Axios with the base URL `/api`. The route handler in `app/api/[...path]/route.ts` forwards each request to `${MARKETPLACE_API_URL}/api/...`, so the browser never calls port 5000 directly. Server-side code calls the API origin directly.

`proxy.ts` is the Next.js 16 replacement for `middleware.ts`. It applies locale routing, then checks the `accessToken` or `customerToken` cookie and the `authRole` cookie:

- Public pages are the home page, auth pages, products, categories, collections, and the content pages (about, blog, contact, reviews)
- `/admin/*` requires the `admin` role and `/seller/*` requires the `seller` role. Other roles go to `/unauthorized`
- Cart, checkout, orders, wishlist, profile, and dashboard pages require a signed-in user

## Scripts

| Script | Description |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm build` | Create a production build (standalone output) |
| `pnpm start` | Run the production build |
| `pnpm lint` | Run ESLint |

## Project structure

```text
app/[locale]/(auth)/      login, register, reset password
app/[locale]/(default)/   storefront, customer, seller, and admin pages
app/api/                  API proxy and NextAuth routes
components/               feature components, ui primitives, page content
store/                    Zustand stores, one per domain
lib/                      Axios client, API endpoints, auth helpers, mappers
i18n/ and messages/       next-intl routing and translations
proxy.ts                  locale routing and role-based access control
```

[`AGENTS.md`](AGENTS.md) documents conventions for contributors and AI coding agents.