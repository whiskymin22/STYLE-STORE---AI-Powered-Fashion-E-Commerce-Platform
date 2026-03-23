# STYLE STORE — AI-Powered Fashion E-Commerce Platform

A full-stack clothing e-commerce platform with **AI-powered product recommendations**, **hybrid RAG chatbot**, and **real-time streaming**. Built with React, Node.js/Express, FastAPI, MongoDB, and Google Gemini.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [System Architecture Diagram](#system-architecture-diagram)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Backend API](#backend-api)
  - [Authentication](#authentication)
  - [Products](#products)
  - [Wishlist](#wishlist)
  - [Cart](#cart)
  - [Recommendations](#recommendations)
  - [AI Chatbot](#ai-chatbot)
- [Recommendation System (RecSys)](#recommendation-system-recsys)
  - [How FP-Growth Works](#how-fp-growth-works)
  - [Popularity Scoring](#popularity-scoring)
  - [Personalized Recommendations Flow](#personalized-recommendations-flow)
- [AI Chatbot Deep Dive](#ai-chatbot-deep-dive)
  - [Hybrid RAG Pipeline](#hybrid-rag-pipeline)
  - [Streaming Architecture](#streaming-architecture)
- [Frontend](#frontend)
- [Data Models](#data-models)
- [Deployment](#deployment)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)

---

## Architecture Overview

The platform is composed of **three independently deployable services**:

| Service | Technology | Purpose |
|---------|-----------|---------|
| **Backend** | Node.js, Express, TypeScript | REST API, auth, CRUD, chatbot, embeddings |
| **Frontend** | React 19, Vite, TailwindCSS | User interface, SSE streaming |
| **RecSys** | Python, FastAPI, mlxtend | FP-Growth recommendations, popularity engine |

All services connect to a shared **MongoDB Atlas** database. The Backend communicates with the RecSys service via internal HTTP calls, and with Google Gemini API for embeddings and chat generation.

---

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND (React + Vite)                 │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │   Shop   │  │  Detail  │  │   Cart   │  │  AI Chatbot   │  │
│  │   Page   │  │   Page   │  │   Page   │  │  (SSE Stream) │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬────────┘  │
│       │              │             │               │            │
│       └──────────────┴─────────────┴───────────────┘            │
│                          │ Axios + SSE                          │
└──────────────────────────┼──────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                     BACKEND (Node.js + Express)                  │
│                                                                  │
│  ┌────────────┐  ┌────────────────┐  ┌────────────────────────┐ │
│  │ Auth       │  │ Product        │  │ Chatbot Service        │ │
│  │ Service    │  │ Service        │  │                        │ │
│  │            │  │                │  │ ┌────────────────────┐ │ │
│  │ • JWT+RSA  │  │ • CRUD         │  │ │ Hybrid RAG Search  │ │ │
│  │ • bcrypt   │  │ • Wishlist     │  │ │                    │ │ │
│  │ • Refresh  │  │ • Cart         │  │ │ Vector + FullText  │ │ │
│  │   Tokens   │  │ • Views        │  │ │ → RRF Fusion       │ │ │
│  └────────────┘  └────────────────┘  │ └────────────────────┘ │ │
│                                      │                        │ │
│  ┌────────────────────────────────┐  │ ┌────────────────────┐ │ │
│  │ Recommendation Service        │  │ │ Google Gemini API  │ │ │
│  │                               │  │ │ (Chat Generation)  │ │ │
│  │ • Popularity (weighted score) │  │ └────────────────────┘ │ │
│  │ • Personalized (via RecSys)   │  └────────────────────────┘ │
│  │ • In-memory TTL cache (1hr)   │                              │
│  └───────────────┬───────────────┘                              │
│                  │ HTTP                                          │
└──────────────────┼──────────────────────────────────────────────┘
                   │                          │
                   ▼                          ▼
┌──────────────────────────┐    ┌──────────────────────────────┐
│  RECSYS (FastAPI+Python) │    │    Google Gemini API         │
│                          │    │                              │
│  ┌────────────────────┐  │    │  • gemini-embedding-001      │
│  │ FP-Growth Engine   │  │    │    (product embeddings)      │
│  │                    │  │    │                              │
│  │ mlxtend library    │  │    │  • gemini-2.0-flash          │
│  │ Association Rules  │  │    │    (chat generation)         │
│  │ → Item-Item Recs   │  │    │                              │
│  └────────────────────┘  │    └──────────────────────────────┘
│                          │
│  ┌────────────────────┐  │
│  │ Popularity Engine  │  │
│  │                    │  │
│  │ Weighted MongoDB   │  │
│  │ Aggregations       │  │
│  └────────────────────┘  │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│     MongoDB Atlas         │
│                           │
│  Collections:             │
│  • Users, KeyTokens       │
│  • Products (+ embeddings)│
│  • Purchases, Wishlists   │
│  • ProductViews, Carts    │
│  • ChatSessions           │
│  • ChatMessages           │
└───────────────────────────┘
```

---

## Tech Stack

### Backend
- **Runtime:** Node.js + Express + TypeScript
- **Database:** MongoDB (Mongoose ODM)
- **Auth:** JWT with RSA key pairs, bcrypt, refresh token rotation
- **AI:** Google Generative AI SDK (`@google/generative-ai`)
- **Validation:** `class-validator` + `class-transformer`
- **Security:** Helmet, CORS, rate limiting (sliding window)

### Frontend
- **Framework:** React 19 + TypeScript
- **Build:** Vite
- **Styling:** TailwindCSS v4, Inter + Playfair Display fonts
- **State:** TanStack React Query (server state), React Context (auth)
- **Routing:** React Router v6
- **UI:** Radix UI primitives, Lucide icons, Sonner toasts

### Recommendation System
- **Framework:** FastAPI + Uvicorn
- **Algorithm:** FP-Growth (mlxtend) + Weighted Popularity
- **Data:** PyMongo, Pandas, scikit-learn
- **Serialization:** Pickle (trained models)

---

## Project Structure

```
lab15/
├── backend/                    # Node.js Express API
│   ├── src/
│   │   ├── controllers/        # Request handlers
│   │   ├── services/           # Business logic
│   │   ├── models/             # Mongoose schemas
│   │   ├── routers/            # Route definitions
│   │   ├── middlewares/        # Auth, validation, rate limiting
│   │   ├── utils/              # Embedding utilities
│   │   ├── db/                 # MongoDB connection
│   │   ├── app.ts              # Express app setup
│   │   └── server.ts           # Server entry point
│   └── scripts/
│       ├── seed-fake-data.ts   # Database seeding
│       └── generate-embeddings.ts
│
├── frontend/                   # React SPA
│   ├── src/
│   │   ├── pages/              # Route-level components
│   │   ├── components/         # Shared UI components
│   │   │   ├── chatbot/        # AI chatbot module
│   │   │   ├── sections/       # Homepage sections
│   │   │   ├── ui/             # Radix-based primitives
│   │   │   └── recommendation-products/
│   │   ├── services/           # API client layer
│   │   ├── hooks/              # Custom React hooks
│   │   ├── context/            # Auth context provider
│   │   ├── types/              # TypeScript interfaces
│   │   └── styles/             # TailwindCSS theme
│   └── index.html
│
└── recsys/                     # Python recommendation engine
    ├── src/
    │   ├── api/                # FastAPI endpoints + DTOs
    │   ├── application/        # Business logic (training, inference)
    │   ├── recommendation/     # ML engines (FP-Growth, Popular)
    │   ├── entities/           # Dataset + Recommendation models
    │   ├── base.py             # Abstract base classes
    │   ├── loaders.py          # MongoDB data loaders
    │   └── constants.py        # Configuration
    ├── data/models/            # Pickled trained models
    └── requirements.txt
```

---

## Backend API

Base URL: `/v1/api`

### Authentication

The backend uses **JWT with RSA key pairs**. On login, a unique RSA key pair is generated per user session. The access token is signed with the private key and verified with the public key. Refresh tokens support rotation — used tokens are tracked to detect reuse attacks.

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/signup` | — | Register with username, email, password |
| `POST` | `/login` | — | Returns access token + refresh token |
| `POST` | `/refresh-token` | — | Rotate refresh token, get new access token |
| `POST` | `/logout` | JWT | Invalidate session |

**Auth Flow:**
```
Client                    Backend                    MongoDB
  │                         │                          │
  │── POST /login ─────────►│                          │
  │                         │── Verify password ──────►│
  │                         │◄── User found ──────────│
  │                         │── Generate RSA keypair   │
  │                         │── Sign JWT (private key) │
  │                         │── Store keys + refresh ─►│
  │◄── { accessToken,      │                          │
  │      refreshToken } ───│                          │
  │                         │                          │
  │── GET /products ───────►│                          │
  │   Authorization: Bearer │── Verify JWT (public key)│
  │                         │── Load KeyToken ────────►│
  │◄── 200 Products ───────│                          │
```

### Products

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/products` | — | List products (search, category, gender, pagination) |
| `GET` | `/products/:id` | Optional | Get product detail (records view if authenticated) |
| `POST` | `/` | Admin | Create product |
| `PUT` | `/:id` | Admin | Update product |
| `POST` | `/recompute-embeddings` | Admin | Regenerate all product embeddings |

**Query parameters for listing:**
- `search` — Full-text search across name, description, tags
- `category` — Filter by category (shirts, pants, dresses, etc.)
- `gender` — Filter by gender (men, women, unisex)
- `page`, `limit` — Pagination
- `sort` — Sort field

### Wishlist

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/wishlist` | JWT | Get user's wishlist (paginated) |
| `GET` | `/wishlist/:productId/status` | JWT | Check if product is wishlisted |
| `POST` | `/wishlist/:productId` | JWT | Add to wishlist |
| `DELETE` | `/wishlist/:productId` | JWT | Remove from wishlist |

### Cart

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/cart` | JWT | Get cart with populated product details |
| `POST` | `/cart/:productId` | JWT | Add item (size, color, quantity) |
| `PATCH` | `/cart/:productId` | JWT | Update item quantity |
| `DELETE` | `/cart/:productId` | JWT | Remove item from cart |

### Recommendations

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/recommendations/popular` | — | Get trending products (weighted score) |
| `GET` | `/recommendations/personalized/:userId` | — | Get AI-personalized recommendations |
| `POST` | `/recommendations/popular/refresh` | — | Force refresh popularity cache |

### AI Chatbot

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/chat` | Optional | Send message, get AI response |
| `GET` | `/chat/stream` | Optional | SSE stream for real-time AI response |
| `GET` | `/chat/sessions` | JWT | List user's chat sessions |
| `GET` | `/chat/:sessionId` | Optional | Get chat history for a session |

Rate limited: **20 requests/minute** per IP.

---

## Recommendation System (RecSys)

The recommendation engine runs as an independent FastAPI service with two recommendation strategies.

### RecSys API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/popular` | Popular products (cached, TTL 1hr) |
| `POST` | `/popular/compute` | Recompute popularity scores |
| `GET` | `/fpgrowth/{user_id}` | Personalized recommendations |
| `POST` | `/fpgrowth/compute` | Retrain FP-Growth model |

### How FP-Growth Works

FP-Growth is a **frequent pattern mining algorithm** that discovers which products are commonly purchased/viewed together — without generating explicit candidate itemsets like Apriori.

```
Step 1: Build Transaction Dataset
─────────────────────────────────
User interactions are collected from MongoDB:
  • Carts   → items bought together in one session
  • Purchases → items purchased together
  • ProductViews → items viewed by the same user

Each user's items form a "transaction":
  User A: [Shirt_1, Pants_3, Jacket_2]
  User B: [Shirt_1, Dress_5]
  User C: [Shirt_1, Pants_3, Shoes_7]

If < 10 transactions from user baskets, falls back to
tag-based transactions (products sharing tags).

Step 2: Mine Frequent Itemsets
──────────────────────────────
FP-Growth compresses the transactions into an FP-Tree
and extracts itemsets appearing in ≥ 2% of transactions.

  {Shirt_1, Pants_3} → support: 0.67
  {Shirt_1}          → support: 1.00

Step 3: Generate Association Rules
──────────────────────────────────
From frequent itemsets, rules with confidence ≥ 0.2:

  Shirt_1 → Pants_3  (confidence: 0.67)
  Pants_3 → Shirt_1  (confidence: 1.00)
  Shirt_1 → Jacket_2 (confidence: 0.33)

Step 4: Build Item-Item Recommendation Map
──────────────────────────────────────────
For each product, store what it "leads to":

  Shirt_1 → [(Pants_3, 0.67), (Jacket_2, 0.33)]
  Pants_3 → [(Shirt_1, 1.00)]

Step 5: Recommend for a User
────────────────────────────
Given user's recent items (top 5), aggregate confidence
scores for each candidate product. Exclude items user
already owns. Return top-K by total score.

  User D has: [Shirt_1, Pants_3]
  → Candidates: Jacket_2 (0.33), Shoes_7 (...)
  → Recommend: [Jacket_2, Shoes_7, ...]
```

The trained model is **pickled** to disk and loaded on startup for fast inference.

### Popularity Scoring

Popular products are computed using **weighted MongoDB aggregations**:

```
Score = (Purchases × 3) + (Wishlists × 2) + (Views × 1)
```

The aggregation pipeline:
1. Count purchases per product (weight: 3)
2. Count wishlists per product (weight: 2)
3. Count views per product (weight: 1)
4. Sum weighted scores, normalize to [0, 1]
5. Cache top 100 in memory (TTL: 1 hour)

### Personalized Recommendations Flow

```
Frontend                 Backend                    RecSys (FastAPI)
   │                       │                            │
   │── GET /recommendations │                            │
   │   /personalized/:uid──►│                            │
   │                       │── GET /fpgrowth/:uid ─────►│
   │                       │                            │── Load pickled model
   │                       │                            │── Get user's items
   │                       │                            │   from MongoDB
   │                       │                            │── Take top 5 as
   │                       │                            │   context items
   │                       │                            │── Run association
   │                       │                            │   rules inference
   │                       │                            │── Exclude owned items
   │                       │◄── Recommendation IDs ────│
   │                       │                            │
   │                       │── Fetch full product       │
   │                       │   documents from MongoDB   │
   │◄── Product[] ────────│                            │
   │                       │                            │

   Fallback: If FP-Growth fails or returns empty →
   Backend falls back to popular products with
   { fallback: true } flag in response.
```

---

## AI Chatbot Deep Dive

The chatbot uses **Hybrid RAG (Retrieval-Augmented Generation)** to answer questions about products with real data from the catalog.

### Hybrid RAG Pipeline

```
User Question: "What jackets do you have under $100?"
                    │
                    ▼
┌───────────────────────────────────────────────┐
│            1. RETRIEVAL PHASE                  │
│                                                │
│  ┌─────────────────┐  ┌────────────────────┐  │
│  │  Vector Search   │  │  Full-Text Search  │  │
│  │                  │  │                    │  │
│  │  Query → Gemini  │  │  Query → MongoDB   │  │
│  │  embedding-001   │  │  $text index       │  │
│  │       │          │  │       │            │  │
│  │       ▼          │  │       ▼            │  │
│  │  MongoDB Atlas   │  │  MongoDB Atlas     │  │
│  │  $vectorSearch   │  │  $search           │  │
│  │  on product      │  │  on product        │  │
│  │  embeddings[]    │  │  name, description │  │
│  │       │          │  │       │            │  │
│  │       ▼          │  │       ▼            │  │
│  │  Top 5 results   │  │  Top 5 results     │  │
│  └────────┬─────────┘  └────────┬───────────┘  │
│           │                     │               │
│           └─────────┬───────────┘               │
│                     ▼                           │
│         ┌───────────────────┐                   │
│         │   RRF Fusion      │                   │
│         │                   │                   │
│         │  Reciprocal Rank  │                   │
│         │  Fusion merges    │                   │
│         │  both result sets │                   │
│         │  into one ranked  │                   │
│         │  list (k=60)      │                   │
│         └─────────┬─────────┘                   │
│                   ▼                             │
│         Top 5 merged products                   │
└───────────────────┬───────────────────────────┘
                    │
                    ▼
┌───────────────────────────────────────────────┐
│            2. GENERATION PHASE                 │
│                                                │
│  System Prompt:                                │
│  "You are a fashion assistant for Style Store. │
│   Use ONLY the product context below to answer │
│   questions. Include prices and details."      │
│                                                │
│  Context: [Retrieved product details]          │
│  Chat History: [Previous messages]             │
│  User Message: "What jackets under $100?"      │
│                                                │
│           │                                    │
│           ▼                                    │
│   Google Gemini 2.0 Flash                      │
│           │                                    │
│           ▼                                    │
│   Streamed response tokens                     │
│   via Server-Sent Events (SSE)                 │
└───────────────────────────────────────────────┘
```

**How Vector Search works:**
1. Each product has a pre-computed **embedding** (768-dimensional vector) generated by `gemini-embedding-001`
2. The embedding captures semantic meaning of the product's name, description, tags, category, brand, and gender
3. When the user asks a question, the query is also embedded
4. MongoDB Atlas `$vectorSearch` finds products whose embeddings are closest (cosine similarity) to the query embedding

**How Full-Text Search works:**
1. MongoDB text indexes on product name, description, and tags
2. Standard keyword matching with relevance scoring

**RRF Fusion** combines both result sets using Reciprocal Rank Fusion:
```
score(doc) = Σ 1 / (k + rank_in_list)   where k = 60
```
This ensures that documents ranked highly in **either** search method appear at the top.

### Streaming Architecture

The chatbot uses **Server-Sent Events (SSE)** for real-time token streaming:

```
Frontend (EventSource)              Backend (Express SSE)
     │                                    │
     │── GET /chat/stream ───────────────►│
     │   ?message=...&session_id=...      │
     │                                    │── Retrieve product context
     │                                    │── Call Gemini (streaming)
     │                                    │
     │◄── event: token                    │
     │    data: {"token": "Here"}         │
     │◄── event: token                    │
     │    data: {"token": " are"}         │
     │◄── event: token                    │
     │    data: {"token": " some"}        │
     │    ...                             │
     │◄── event: metadata                 │
     │    data: {"session_id": "...",     │
     │           "referenced_products":[]}│
     │◄── event: done                     │
     │    data: [DONE]                    │
     │                                    │
     │  Connection closes                 │
```

The frontend batches incoming tokens and flushes them on an interval for smooth UI rendering.

---

## Frontend

### Pages

| Route | Page | Description |
|-------|------|-------------|
| `/` | Home | Hero, features, trending products, FAQ, contact |
| `/products` | Shop | Searchable, filterable product catalog |
| `/products/:id` | Product Detail | Images, sizes, colors, add-to-cart, wishlist, AI recs |
| `/cart` | Cart | Cart management, order summary |
| `/login` | Login | Email/password authentication |
| `/signup` | Sign Up | Account registration |
| `/profile` | Profile | User info + wishlist |

### Key Frontend Architecture Decisions

- **TanStack React Query** for all server state — automatic caching, background refetching, optimistic updates on wishlist/cart mutations
- **Axios interceptor** handles token refresh transparently — on 401, automatically retries with a new access token
- **Auth context** initializes by attempting a refresh token call on mount, restoring sessions across page reloads
- **URL-synced filters** on the product list page — search, category, gender, page, and perPage all persist in the URL

---

## Data Models

```
┌──────────┐      ┌───────────┐      ┌──────────────┐
│  Users   │──1:N─│ KeyTokens │      │   Products   │
│          │      │           │      │              │
│ username │      │ publicKey │      │ name         │
│ email    │      │ privateKey│      │ description  │
│ password │      │ refresh   │      │ price        │
│ roles[]  │      │ Token     │      │ category     │
└────┬─────┘      └───────────┘      │ brand        │
     │                               │ sizes[]      │
     │                               │ colors[]     │
     ├──1:N── Purchases              │ images[]     │
     │        (items[]{product,      │ embedding[]  │
     │         size, color, qty})    │ gender       │
     │                               │ tags[]       │
     ├──1:N── Wishlists ──N:1────────│ stock        │
     │        (user_id, product_id)  │ views        │
     │                               └──────────────┘
     ├──1:1── Carts                        │
     │        (items[]{product,            │
     │         size, color, qty})          │
     │                                     │
     ├──1:N── ProductViews ──N:1───────────┘
     │        (user_id, product_id,
     │         viewedAt [TTL: 24hr])
     │
     ├──1:N── ChatSessions
     │        (session_id, title,
     │         course_id)
     │              │
     │              └──1:N── ChatMessages
     │                       (role, content,
     │                        metadata)
     └─────────────────────────────────────
```

---

## Deployment

| Service | Platform | URL |
|---------|----------|-----|
| Frontend | Vercel | Auto-deploys from `main` branch |
| Backend | Render | Web Service with `npm run start` |
| RecSys | Render | Web Service with `uvicorn src.api.main:app` |
| Database | MongoDB Atlas | Shared cluster |

### Deployment Architecture

```
    Vercel (Frontend)          Render (Backend)         Render (RecSys)
    ┌──────────────┐          ┌──────────────┐         ┌──────────────┐
    │  Static SPA  │──HTTPS──►│  Express API │──HTTP──►│  FastAPI     │
    │  React Build │          │  Port 3056   │         │  Port 10000  │
    └──────────────┘          └──────┬───────┘         └──────┬───────┘
                                     │                        │
                                     └────────┬───────────────┘
                                              │
                                              ▼
                                     ┌──────────────┐
                                     │ MongoDB Atlas │
                                     │   (Shared)    │
                                     └──────────────┘
```

---

## Environment Variables

### Backend (`backend/.env`)
```
PORT=3056
MONGO_URI=mongodb+srv://...
CLIENT_URL=http://localhost:5173,https://your-frontend.vercel.app
GEMINI_API_KEY=your-gemini-api-key
FPGROWTH_API_URL=http://localhost:8000
```

### Frontend (`frontend/.env`)
```
VITE_API_URL=http://localhost:3056
```

### RecSys (`recsys/.env`)
```
MONGO_HOST=your-mongo-host
MONGO_PORT=27017
MONGO_DB=fsds
```

---

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.10+
- MongoDB Atlas account
- Google Gemini API key

### 1. Backend
```bash
cd backend
npm install
cp .env.example .env   # Fill in your values
npm run dev
```

### 2. Frontend
```bash
cd frontend
npm install
cp .env.example .env   # Set VITE_API_URL
npm run dev
```

### 3. Recommendation System
```bash
cd recsys
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # Set MongoDB connection
uvicorn src.api.main:app --port 8000
```

### 4. Seed Data
```bash
cd backend
npx tsx scripts/seed-fake-data.ts       # Seed products + interactions
npx tsx scripts/generate-embeddings.ts  # Generate product embeddings
```

---

## License

This project was built for educational purposes.
