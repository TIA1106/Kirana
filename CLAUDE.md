      # CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is Kirana?

Kirana is an agentic hyperlocal commerce platform that digitises India's kirana (corner store / neighbourhood grocery) ecosystem — the operating system for India's kirana stores. Five actors interact on this platform:

- **Shopkeeper** — the core actor; manages inventory, accepts orders, assigns workers, talks to an AI agent
- **Buyer** — orders from nearby shops, pays online, tracks delivery
- **Delivery Rider** — fulfils orders assigned by the platform
- **Worker** — shop staff who clock in via GPS and handle assigned tasks
- **Supplier** — wholesalers who receive restock requests from shops

The platform also includes an AI agent for shopkeepers (Hindi/English, tool-calling), demand forecasting (Prophet), semantic product search (Elasticsearch + vector embeddings), and personalised recommendations (LightFM).

## Repository Structure

```
Website/
  website-customer/    # Customer-facing buyer portal (Next.js 16)
  website-shopkeeper/  # Shopkeeper web dashboard (Next.js 16)
server/
  admin-server/        # NestJS backend for admin/internal operations
agent/                 # AI agent / LangChain tooling (planned)
app/                   # Shared app utilities (planned)
services/              # Python FastAPI ML service (planned)
```

`Website/` and `server/admin-server/` contain real code. Other directories are reserved.

## Development Commands

### Customer Website
```bash
cd Website/website-customer
npm run dev     # Start development server (localhost:3000)
npm run build   # Production build
npm run lint    # Run ESLint
```

### Shopkeeper Website
```bash
cd Website/website-shopkeeper
npm run dev     # Start development server (localhost:3000)
npm run build   # Production build
npm run lint    # Run ESLint
```

### Admin Server (NestJS)
```bash
cd server/admin-server
npm run start:dev   # Watch mode with hot reload
npm run start        # Production start
npm run lint         # Run ESLint + Prettier
npm run test         # Unit tests
npm run test:e2e     # E2E tests
npm run test:cov     # Test coverage
```

## Technology Stack

### Frontend (Web)
- **Framework**: Next.js 16.2.9 (App Router)
- **React**: 19.2.4
- **Styling**: Tailwind CSS v4 with `@tailwindcss/postcss`
- **Language**: TypeScript 5
- **Linting**: ESLint 9

### Planned Backend
- **Runtime**: Node.js + Express + TypeScript
- **ORM**: Prisma with PostgreSQL
- **Cache/Sessions**: Redis
- **Search**: Elasticsearch with vector embeddings for semantic search
- **ML Service**: Python FastAPI (Prophet, LightFM, sentence-transformers, LangChain)
- **Payments**: Razorpay (UPI, cards, wallets)
- **Maps**: Google Maps Platform
- **SMS/OTP**: MSG91 or Twilio
- **Push Notifications**: Firebase FCM

### Mobile App (Planned)
- **Framework**: Flutter — single app with role-based routing post-login

## Architecture Notes

### Code Organisation
The backend follows a feature-first folder structure: each feature (`auth`, `shop`, `order`, `delivery`, `worker`, `supplier`) has its own folder with routes, controllers, services, and Zod schemas. Shared utilities (SMS, JWT, OTP, email) live in a global services directory.

### Layer Contract
- **Routes** define URLs and HTTP semantics
- **Controllers** handle request/response
- **Services** contain all business logic
- **Schemas** validate input with Zod

### Current State
Authentication is complete — phone + OTP registration, JWT issuance, role-based access for all five roles. The next priority is the Shop Service (shop profile creation, inventory management, low-stock thresholds, automatic supplier restock requests).

### AI Agent
The shopkeeper AI agent runs in the ML service (Python FastAPI), uses LangChain for tool-calling, and supports Hindi and English. Tools include inventory queries, supplier communication, analytics summaries, and restock triggers.

### Important Constraints
- **Next.js 16 has breaking changes** — read `node_modules/next/dist/docs/` before writing any code; heed deprecation notices
- Never commit API keys, tokens, or secrets
- All five actor experiences must be treated as first-class — no actor is an afterthought

## North Star

Every line of code in this repo should serve at least one of these:

1. Make the shopkeeper feel like they have a full operations team
2. Make the buyer feel like ordering from their local shop is as easy as Amazon
3. Make the rider feel like a professional with a fair, transparent earning system
4. Make the worker feel organised and valued
5. Make the supplier feel connected to real demand signals