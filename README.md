# Lab 15 - Style Store (Clothing E-commerce)

A clothing e-commerce website built from Lab 14 (course platform), featuring:

- **Product catalog** – Browse clothes with search, category, and gender filters
- **Product detail** – View product info, sizes, colors, add to cart, wishlist
- **AI RAG Chatbot** – StyleBot helps users find products and get styling advice
- **Recommendation system** – Popular products + personalized FP-Growth recommendations

## Tech Stack

- **Backend**: Node.js, Express, TypeScript, MongoDB (Mongoose)
- **Frontend**: React 19, Vite, TailwindCSS, TanStack Query
- **AI**: Gemini API (embeddings + chat), Hybrid RAG (vector + full-text search)
- **Recsys**: Python FastAPI, FP-Growth for personalized recommendations

## Setup

### 1. Backend

```bash
cd backend
cp .env.example .env
# Edit .env: MONGO_URI, GEMINI_API_KEY, FPGROWTH_API_URL (optional)
npm install
docker-compose up -d   # MongoDB
npm run dev
```

### 2. Frontend

```bash
cd frontend
cp .env.example .env
# Set VITE_API_URL=http://localhost:3056
npm install
npm run dev
```

### 3. Python Recommendation Service

```bash
cd recsys
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
cp .env.example .env
# Edit .env: MONGO_HOST, MONGO_PORT
uvicorn main:app --reload --port 8000
```

### 4. MongoDB Atlas Vector Search (for RAG)

Create a vector index on the `Products` collection:

```json
{
  "name": "vector_index",
  "type": "vectorSearch",
  "definition": {
    "fields": [{
      "type": "vector",
      "path": "embedding",
      "numDimensions": 768,
      "similarity": "cosine"
    }]
  }
}
```

### 5. Generate Product Embeddings

```bash
cd backend
npx ts-node scripts/generate-embeddings.ts
```

### 6. Seed Sample Products

Add products via API (POST /v1/api/products) or a seed script. Products need: name, description, brief_description, category, brand, price, images, sizes, colors, tags, sku, url_slug.

## API Endpoints

- `GET /v1/api/products` – List products (search, category, gender)
- `GET /v1/api/products/:id` – Product detail
- `POST /v1/api/wishlist/:productId` – Add to wishlist
- `POST /v1/api/cart/:productId` – Add to cart
- `GET /v1/api/recommendations/popular` – Popular products
- `GET /v1/api/recommendations/personalized/:userId` – Personalized
- `POST /v1/api/chat` – Chatbot (RAG)
- `GET /v1/api/chat/stream` – Chatbot streaming

## UI Differences from Lab 14

- **Design**: Stone/rose color palette, clean retail layout
- **Product cards**: Image, price, discount badge, category
- **Filters**: Category (shirts, pants, dresses, etc.), Gender
- **Product detail**: Image gallery, size/color selectors, add to cart, wishlist
- **Profile**: Wishlist instead of enrolled/saved courses
