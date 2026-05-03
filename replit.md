# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Authentication — Clerk Auth

NexaShop uses **Clerk Auth** for all authentication (migrated from custom JWT).

- **Sign-in**: `/sign-in/*?` → `SignInPage.tsx` (Clerk `<SignIn>` component)
- **Sign-up**: `/sign-up/*?` → `SignUpPage.tsx` (Clerk `<SignUp>` component)
- **Social providers**: Google (+ GitHub, Apple, X can be enabled from Auth pane)
- **Appearance**: Branded NexaShop theme via `@clerk/themes` (shadcn base, `#e94560` primary)
- **DB sync**: After sign-in, frontend calls `POST /api/users/sync` to find/create a DB user from Clerk session
- **AuthProvider**: `src/lib/auth.ts` wraps Clerk hooks + sync into `useAuth()` context
- **`useAuth()` interface**: `{ user: AppUser | null, isAuthenticated, logout, isLoading }`
- **Old `/login` and `/register` routes**: redirect to `/sign-in` and `/sign-up`
- **DB change**: `users.clerk_id` (nullable varchar 255 unique) added; `password_hash` made nullable
- **Env vars**: `VITE_CLERK_PUBLISHABLE_KEY` (shared), `CLERK_SECRET_KEY`, `CLERK_PUBLISHABLE_KEY` (secrets)
- **API server**: `clerkMiddleware` from `@clerk/express` + proxy middleware in `app.ts`; `/api/users/sync` uses `getAuth(req)` to verify sessions; `/me` routes support both Clerk sessions and legacy Bearer tokens

## Frontend — NexaShop Store (`artifacts/store`)

**Theme**: Professional e-commerce (Amazon/Flipkart/Myntra style), fully light theme.

- **Background**: `#f1f3f6` (light gray)
- **Navbar**: Dark navy `#1a1a2e` — two rows: top bar (logo, search, auth) + category bar
- **Accent / CTA**: Red `#e94560`
- **Cards**: White `#ffffff` with `border-gray-100 shadow-sm`
- **Prices**: INR via `formatINR()` in `src/lib/currency.ts` (rate: 1 USD = 84 INR)
- **Navbar height**: ~112px total → all pages use `pt-[112px]`
- **Images**: `getProductImage()` in `src/lib/productImages.ts` (override map keyed by product name)

### Key files
| File | Purpose |
|------|---------|
| `src/App.tsx` | Router — no Scene3D, Navbar shown on all pages |
| `src/components/Navbar.tsx` | Two-row navbar |
| `src/components/ProductCard.tsx` | White card, green rating badge, discount label |
| `src/pages/HomePage.tsx` | Hero banner, category grid, featured sections |
| `src/pages/ProductsPage.tsx` | Sidebar filters, grid/list toggle |
| `src/pages/CartPage.tsx` | Cart with INR delivery threshold (₹4,200) |
| `src/pages/ProductDetailPage.tsx` | Product info, 3D viewer, reviews |
| `src/pages/CheckoutPage.tsx` | Shipping form, order summary |
| `src/pages/LoginPage.tsx` | White card login form |
| `src/pages/RegisterPage.tsx` | White card register form |
| `src/index.css` | `body { background: #f1f3f6 }`, light scrollbar |

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
