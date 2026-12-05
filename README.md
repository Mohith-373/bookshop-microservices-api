# 📚 Bookshop Microservices API

A small online bookshop split into **three Flask microservices** behind an **API gateway**, each with its own SQLite database and Docker image. Built to practise backend engineering, service-to-service communication and handling failures between services.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white)

## Architecture

```
            client
              │  :5000
        ┌─────▼─────┐
        │  gateway  │  routes /api/books → catalogue, /api/orders → orders
        └──┬─────┬──┘
           │     │
  ┌────────▼─┐ ┌─▼────────┐
  │catalogue │◄┤  orders  │  orders checks and reduces stock in catalogue
  │  :5001   │ │  :5002   │
  └────┬─────┘ └────┬─────┘
   catalogue.db  orders.db
```

| Service | Owns | Notes |
|---|---|---|
| **gateway** | Nothing (stateless) | Single public entry point. Forwards requests, returns `502` if a service is down, and reports overall health. |
| **catalogue** | Books and stock levels | Seeds 4 books on first run. Rejects stock going below zero with `409`. |
| **orders** | Orders | Calls the catalogue to validate the book and reserve stock before saving an order. |

## Design choices

- **Database per service** – each service owns its data and only reaches the other's through its API.
- **Timeouts on every network call** (2–3 s) so one slow service can't hang the rest.
- **Clear error codes** – `400` bad input, `404` not found, `409` insufficient stock, `502` gateway can't reach a service, `503` orders can't reach the catalogue.
- **Health checks** – every service has `/health`; the gateway's version reports each downstream service and returns `503` when degraded.
- **Config from environment variables** (`PORT`, `DB_PATH`, `CATALOGUE_URL`, `ORDERS_URL`) with local defaults.

## Run it

With Docker Compose (builds all three images):

```bash
docker compose up --build
```

Or run the prebuilt images from Docker Hub, no source needed:

```bash
cd bookshop-deploy && docker compose up -d
```

Then try it out:

```bash
bash test.sh
```

## API (through the gateway, port 5000)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Health of the gateway and every service |
| `GET` | `/api/books` | List all books |
| `GET` | `/api/books/<id>` | Get one book |
| `PUT` | `/api/books/<id>/stock` | Change stock, body `{"change": -2}` |
| `GET` | `/api/orders` | List all orders |
| `GET` | `/api/orders/<id>` | Get one order |
| `POST` | `/api/orders` | Place an order, body `{"book_id": 1, "quantity": 2}` |

Example:

```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -d '{"book_id": 1, "quantity": 2}'
```

```json
{"id": 1, "book_id": 1, "quantity": 2, "total": 79.98, "created_at": "2026-10-20T14:00:00+00:00"}
```

## Project structure

```
├── gateway/            API gateway (Flask + requests)
├── catalogue/          Book and stock service (Flask + SQLite)
├── orders/             Order service (Flask + SQLite)
├── bookshop-deploy/    Compose file that runs the published images
├── docker-compose.yml  Builds and runs everything locally
└── test.sh             Quick end-to-end checks with curl
```
