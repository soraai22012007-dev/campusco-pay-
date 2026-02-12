# CampusCoin

## Overview

CampusCoin is a campus payment mobile app built with React Native (Expo) and an Express.js backend. It simulates a blockchain-based payment system where students and vendors can exchange "VIT-Coins." Students start with 100 VIT tokens and can send payments to vendors (via QR code scanning), split bills with other students, and view transaction history. Vendors display a QR code for receiving payments and track incoming transactions. The app mimics Algorand wallet addresses and mnemonics locally but does not connect to a real blockchain — all data is stored locally via AsyncStorage and optionally synced with a PostgreSQL backend.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend (React Native / Expo)
- **Framework**: Expo SDK 54 with expo-router for file-based navigation
- **Screens**: Onboarding (`index.tsx`), Student dashboard (`student.tsx`), Vendor dashboard (`vendor.tsx`), QR scanner (`scan.tsx`), Payment flow (`payment.tsx`), Bill splitting (`split.tsx`)
- **Navigation**: Stack-based via expo-router with modal presentations for scan, payment, and split screens
- **UI**: Dark theme with custom color system (`constants/colors.ts`), DM Sans font family, linear gradients, haptic feedback
- **State Management**: React Context (`lib/auth-context.tsx`) for auth/user state, TanStack React Query for server data fetching
- **Local Storage**: AsyncStorage for user data, transactions, contacts, and a local user registry (`lib/storage.ts`)
- **Wallet Simulation**: Fake Algorand-style addresses and mnemonics generated locally (`lib/wallet.ts`) — no real blockchain integration despite the spec mentioning Algorand

### Backend (Express.js)
- **Server**: Express 5 running on Node.js (`server/index.ts`)
- **Routes**: Minimal — `server/routes.ts` creates an HTTP server but has no application routes defined yet
- **Storage**: In-memory storage class (`server/storage.ts`) with a `MemStorage` implementation for users; designed to be swapped with database-backed storage
- **CORS**: Dynamic CORS setup supporting Replit domains and localhost for development
- **Static Serving**: Serves a landing page template and static build assets in production

### Database Schema (Drizzle ORM + PostgreSQL)
- **Schema** (`shared/schema.ts`): Single `users` table with `id` (UUID), `username`, and `password` fields
- **ORM**: Drizzle ORM with PostgreSQL dialect, Drizzle-Zod for validation schemas
- **Config**: `drizzle.config.ts` reads `DATABASE_URL` env var, migrations output to `./migrations`
- **Note**: The schema is minimal and doesn't yet reflect the full app data model (transactions, contacts, wallets). Most app data currently lives in AsyncStorage on the client side.

### Key Design Decisions
1. **Client-side first approach**: All payment logic, transaction history, and wallet management happen on the device via AsyncStorage. The server/database is scaffolded but largely unused, making the app work as a self-contained demo.
2. **Simulated blockchain**: Wallet addresses and transaction IDs mimic Algorand format but are randomly generated. No real blockchain SDK is integrated.
3. **Role-based UI**: Students and vendors get completely different dashboard screens with role-specific features (students: pay/split, vendors: receive/QR display).
4. **Expo Router file-based routing**: Each screen is a file in the `app/` directory, with the layout defined in `_layout.tsx`.

### Build & Development
- **Dev**: `expo:dev` for mobile, `server:dev` for backend (uses tsx for TypeScript)
- **Build**: Custom build script (`scripts/build.js`) for static web export, `server:build` uses esbuild
- **DB**: `db:push` uses drizzle-kit to push schema to PostgreSQL
- **Patches**: `patch-package` runs on postinstall

## External Dependencies

### Core Services
- **PostgreSQL**: Database via `DATABASE_URL` environment variable (required by drizzle config, used for server-side user storage)
- **AsyncStorage**: Client-side persistent storage for all app data (primary data store currently)

### Key NPM Packages
- **expo** (~54.0): Core framework for cross-platform React Native development
- **expo-router** (~6.0): File-based routing
- **expo-camera** (~17.0): QR code scanning for payments
- **expo-secure-store** (~15.0): Available for secure mnemonic storage (referenced in design)
- **express** (^5.0): Backend HTTP server
- **drizzle-orm** (^0.39): SQL ORM for PostgreSQL
- **pg** (^8.16): PostgreSQL client driver
- **@tanstack/react-query** (^5.83): Server state management
- **react-native-qrcode-svg** (^6.3): QR code generation for vendor payment addresses
- **expo-haptics**: Tactile feedback on interactions
- **expo-linear-gradient**: UI gradient effects

### Environment Variables
- `DATABASE_URL`: PostgreSQL connection string (required for server)
- `EXPO_PUBLIC_DOMAIN`: Public domain for API requests from the client
- `REPLIT_DEV_DOMAIN`: Replit development domain (auto-set by Replit)
- `REPLIT_DOMAINS`: Comma-separated list of Replit domains for CORS