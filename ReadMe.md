# Clients & Favorite Products API

Asynchronous REST API built with **FastAPI** and **PostgreSQL** for managing customers and their favorite product lists, integrating with [FakeStoreAPI](https://fakestoreapi.com/) with in-memory TTL caching and JWT authentication.

<p align="center">
  <img src="docs/architecture.gif" alt="clientsAPI async request flow: JWT auth, PostgreSQL lookup, and 1-hour TTLCache HIT/MISS with FakeStoreAPI" width="860" />
</p>

## Tech Stack

- **API & HTTP:** FastAPI, Uvicorn, HTTPX
- **Database:** PostgreSQL, SQLAlchemy (asyncio), AsyncPG
- **Auth & Validation:** JWT (`python-jose`), bcrypt (`passlib`), Pydantic v2
- **Caching:** `cachetools` (1-hour `TTLCache` for external product lookups)

## Architecture & Design Decisions

- **Normalized Schema:** Three tables—`clients` (UUID PK, unique email), `products_ref` (product ID reference table to avoid duplicating external product payloads), and `client_favorite_products` (composite PK + cascading foreign keys).
- **Indexing:** Indexed UUIDs, foreign keys, `clients.email` (fast duplicate checks), and `clients.name`.
- **External API Caching:** Product details fetched from FakeStoreAPI are cached in memory for 1 hour (`TTLCache`) to reduce latency and external requests.
- **Async End-to-End:** Non-blocking request handling with FastAPI + async database queries via SQLAlchemy asyncio and AsyncPG.
- **Collection Hygiene:** Listing all clients intentionally omits each client's favorite product list to avoid over-fetching.

## Quick Start

### Requirements
- Python 3.8+
- PostgreSQL

### 1. Install Dependencies

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### 2. Set Up PostgreSQL

Create the role, database, and schema in `psql`:

```sql
CREATE ROLE favorite_products_admin WITH LOGIN PASSWORD 'favorite_products_password';

CREATE DATABASE fav_prd_db
    OWNER = favorite_products_admin
    ENCODING = 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    TEMPLATE = template0;
```

Connect to `fav_prd_db` (`\c fav_prd_db favorite_products_admin`) and create the tables:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE IF NOT EXISTS products_ref (
    id INTEGER PRIMARY KEY
);

CREATE TABLE IF NOT EXISTS clients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR NOT NULL,
    email VARCHAR UNIQUE NOT NULL
);

CREATE INDEX IF NOT EXISTS ix_clients_name ON clients (name);

CREATE TABLE IF NOT EXISTS client_favorite_products (
    client_id UUID NOT NULL,
    product_ref_id INTEGER NOT NULL,
    PRIMARY KEY (client_id, product_ref_id),
    CONSTRAINT fk_client FOREIGN KEY (client_id) REFERENCES clients (id) ON DELETE CASCADE,
    CONSTRAINT fk_product_ref FOREIGN KEY (product_ref_id) REFERENCES products_ref (id) ON DELETE CASCADE
);
```

### 3. Run the API

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Interactive Swagger UI is available at `http://127.0.0.1:8000/docs`.

## Authentication

Request a JWT token from `POST /api/v1/auth/master-token` using the demo credentials (password is verified against a bcrypt hash):

```json
{
  "username": "favorite_products_admin",
  "password": "favorite_products_password"
}
```

Use the returned bearer token in Swagger UI's **Authorize** dialog to access customer and favorite-product endpoints. *(Note: `.env` is committed intentionally for local demo setup.)*
