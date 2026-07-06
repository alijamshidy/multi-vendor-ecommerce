# Multi-Vendor E-Commerce Platform

A **Multi-Vendor E-Commerce Frontend** built with **Next.js 14, React, TypeScript, and Tailwind CSS**. This platform enables multiple vendors to sell their products with a unified storefront, featuring internationalization (i18n), advanced filtering, and a comprehensive admin dashboard.

---

## 📸 Screenshot
*(Add your application screenshots here - homepage, product page, dashboard, etc.)*

---

## ✨ Features

### 🛒 **Core E-Commerce Features**
- Multi-vendor marketplace with individual vendor stores
- Product catalog with categories, collections, and tags
- Advanced product filtering and search
- Shopping cart and wishlist functionality
- Secure checkout process
- Order history and tracking

### 🌍 **Internationalization (i18n)**
- Full support for multiple languages
- Localized content and translations
- Language switcher component
- SEO-friendly multi-language URLs

### 👤 **User Management**
- User registration and authentication
- Profile management
- Address book
- Password recovery

### 🏪 **Vendor Features**
- Vendor registration and verification
- Vendor dashboard for product management
- Sales analytics and reports
- Order management for vendors

### 📊 **Admin Dashboard**
- User management (CRUD operations)
- Category and collection management
- Product moderation
- Sales and revenue reports
- System settings and configuration

### 🎨 **UI/UX Features**
- Responsive design (mobile, tablet, desktop)
- Dark/light mode toggle
- Customizable theme
- Smooth animations and transitions
- Accessibility compliant

### 💬 **Social Features**
- Product reviews and ratings
- Customer questions and answers
- Vendor messaging system

---

## 🛠 Tech Stack

**Frontend Framework:**
- [Next.js 14](https://nextjs.org/) - React framework with App Router
- [React 18](https://react.dev/) - UI library
- [TypeScript](https://www.typescriptlang.org/) - Type-safe JavaScript

**Styling:**
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Radix UI](https://www.radix-ui.com/) - Unstyled, accessible UI primitives
  - `@radix-ui/react-checkbox`
  - `@radix-ui/react-dropdown-menu`
  - `@radix-ui/react-icons`
  - `@radix-ui/react-label`
- [Base UI](https://baseui.io/) - React component library

**State Management:**
- [Zustand](https://github.com/pmndrs/zustand) or [Redux Toolkit](https://redux-toolkit.js.org/)

**Internationalization:**
- [next-intl](https://next-intl-docs.vercel.app/) or custom i18n solution

**Form Handling:**
- [React Hook Form](https://react-hook-form.com/) (if used)
- [Zod](https://zod.dev/) - Type-safe schema validation (if used)

**API Integration:**
- [Axios](https://axios-http.com/) or [fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

**Authentication:**
- [NextAuth.js](https://next-auth.js.org/) - Authentication library

**Build Tools:**
- [ESLint](https://eslint.org/) - Code linting
- [Prettier](https://prettier.io/) - Code formatting

---

## 💻 Installation

### Prerequisites
- Node.js (v18 or later)
- npm or yarn
- Git

### Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/alijamshidy/multi-vendor-ecommerce.git
   cd multi-vendor-ecommerce
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables:**
   ```bash
   cp .env.example .env.local
   ```
   Edit `.env.local` file with your configuration (see [Environment Variables](#-environment-variables))

4. **Run the development server:**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Build for production:**
   ```bash
   npm run build
   npm run start
   ```

The application will start at `http://localhost:3000`

---

## ⚙ Environment Variables

Create a `.env.local` file in the root directory and add the following variables:

```env
# Next.js Configuration
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:5000/api

# Authentication (NextAuth.js)
NEXTAUTH_SECRET=your_nextauth_secret_here
NEXTAUTH_URL=http://localhost:3000

# Database (if applicable)
DATABASE_URL=your_database_connection_string

# API Keys
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=your_ga_id
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key

# Cloud Storage
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name

# i18n Configuration
NEXT_PUBLIC_DEFAULT_LOCALE=en
NEXT_PUBLIC_LOCALES=en,fa,ar
```

---

## 📁 Folder Structure

```
multi-vendor-ecommerce/
├── app/                      # Next.js App Router
│   ├── [locale]/            # i18n locale routing
│   │   ├── (auth)/          # Authentication pages
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── reset_password/
│   │   ├── (default)/       # Public pages
│   │   │   ├── about/
│   │   │   ├── admin/       # Admin dashboard
│   │   │   │   ├── categories/
│   │   │   │   ├── products/
│   │   │   │   └── ...
│   │   │   ├── cart/
│   │   │   ├── checkout/
│   │   │   ├── products/
│   │   │   └── ...
│   │   └── layout.tsx       # Root layout
│   ├── api/                 # API routes
│   │   ├── auth/
│   │   └── [...path]/
│   ├── layout.tsx           # Main layout
│   ├── not-found.tsx        # 404 page
│   ├── providers.tsx        # Context providers
│   ├── robots.ts            # SEO robots
│   └── sitemap.ts           # SEO sitemap
├── components/              # React components
│   ├── admin/               # Admin-specific components
│   ├── auth/                # Authentication components
│   ├── catalog/             # Product catalog components
│   ├── commerce/            # E-commerce components
│   ├── filter/              # Filter components
│   ├── form/                # Form components
│   ├── global/              # Global/Shared components
│   ├── home/                # Home page components
│   ├── layout/              # Layout components
│   ├── navbar/              # Navigation components
│   ├── orders/              # Order components
│   ├── pages/               # Page-specific components
│   ├── products/            # Product components
│   ├── reviews/             # Review components
│   ├── seo/                 # SEO components
│   ├── sidebar/             # Sidebar components
│   ├── single-product/      # Single product page components
│   └── ui/                  # UI primitives (Radix, Base UI)
├── context/                 # React Context providers
├── hooks/                   # Custom React hooks
├── i18n/                    # Internationalization
│   ├── navigation.ts
│   ├── request.ts
│   └── routing.ts
├── lib/                     # Utility libraries
├── messages/                # Translation messages
├── public/                  # Static assets
│   └── images/
├── store/                   # State management (Zustand/Redux)
├── types/                   # TypeScript types
├── utils/                   # Utility functions
├── .env.example
├── .npmrc
├── AGENTS.md
└── README.md
```

---

## 🚀 Demo

### Run the application locally:
```bash
npm run dev
```

### Access the application:
- **Homepage:** `http://localhost:3000`
- **Admin Dashboard:** `http://localhost:3000/en/admin`
- **Vendor Dashboard:** `http://localhost:3000/en/vendor`

### Test Accounts (if available):
- **Admin:** admin@demo.com / password123
- **Vendor:** vendor@demo.com / password123
- **Customer:** customer@demo.com / password123

---

## 📦 Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Fix ESLint issues |
| `npm run type-check` | Run TypeScript type checking |

---

## 🎯 Project Roadmap

- [x] Core e-commerce functionality
- [x] Multi-vendor support
- [x] Internationalization (i18n)
- [x] Admin dashboard
- [ ] Mobile app integration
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

---

## 📜 License

This project is **private** and all rights are reserved.

---

## 🆘 Support

For support, please open an issue or contact the maintainer.

---

## 🏷 Topics

`nextjs`, `react`, `typescript`, `ecommerce`, `multi-vendor`, `tailwindcss`, `radix-ui`, `i18n`, `nextauth`, `frontend`, `marketplace`, `responsive-design`, `dashboard`