# MegaBull Paper Trading API (India)

**Free REST API for virtual stock market simulation in India** — automate paper trading strategies, fetch positions, and place simulated orders with virtual money on [MegaBull](https://megabull.in).

| Resource | URL |
|----------|-----|
| **Interactive API docs** | [https://megabull.in/paper-trading-api-india.html](https://megabull.in/paper-trading-api-india.html) |
| **Trading platform** | [https://trade.megabull.in](https://trade.megabull.in) |
| **Base URL** | `https://api.megabull.in` |

---

## Overview

MegaBull is a **paper trading** and **virtual trading** platform for the Indian stock market. This API lets developers integrate **simulation** workflows: download tradable instruments, place buy/sell orders with virtual capital, track positions and holdings, and pull P&amp;L reports — without risking real money.

Ideal for: algorithm testing, trading bots, dashboards, education, and strategy backtesting on a live simulator.

**Keywords:** paper trading API India, MegaBull API, virtual trading API, stock market simulation, free paper trading REST API, NSE paper trading.

---

## Authentication

All API endpoints require an **`api-key`** header.

1. Create a free account at [trade.megabull.in](https://trade.megabull.in)
2. Log in → open **Profile** → **Generate API key**
3. Keys expire after **1 month** (regenerate from Profile when needed)

```http
api-key: YOUR_API_KEY_HERE
```

Do **not** send an expired JWT `Authorization` header on API calls — use only `api-key`, or refresh/sign in again for JWT-based web flows.

### Error responses (401)

```json
{
  "status": "UNAUTHORIZED",
  "error": "AuthenticationException",
  "message": ["Invalid or expired API key"],
  "path": "/api/order/buysell"
}
```

Common messages: `Missing api-key header`, `Invalid or expired API key`, `JWT token has expired...` (when Bearer token is sent on protected routes).

---

## Quick start: instruments → order → report

### Step 1 — Download all instruments

Get the CSV download URL (offloaded to S3 for performance):

```bash
curl -s -H "api-key: YOUR_KEY" \
  "https://api.megabull.in/api/marketwatch/instruments"
```

**Response (200):**

```json
{
  "downloadUrl": "https://megabull-open.s3.us-east-1.amazonaws.com/Instrument-prod.csv"
}
```

Open `downloadUrl` in a browser or download with curl. CSV columns:

| Column | Description |
|--------|-------------|
| `tradingSymbol` | Exchange trading symbol |
| `instrumentName` | Display name |
| `instrumentToken` | **Use this in order APIs** |

Optional: `?redirect=true` returns HTTP **302** directly to the S3 file (browser download).

### Step 2 — Check your virtual account

```bash
curl -s -H "api-key: YOUR_KEY" \
  "https://api.megabull.in/api/user/my"
```

Returns profile, virtual money balance, premium type, etc.

### Step 3 — Place a paper order

Use an `instrumentToken` from the CSV (example: NIFTY 50 index token `256265`):

```bash
curl -s -X POST "https://api.megabull.in/api/order/buysell" \
  -H "api-key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "instrumentToken": "256265",
    "qty": 50,
    "type": "BUY",
    "duration": "MIS",
    "orderType": "LIMIT",
    "price": 25000.0
  }'
```

Save the returned **`id`** — use it to modify or cancel the order.

### Step 4 — List orders, positions, holdings

```bash
curl -s -H "api-key: YOUR_KEY" "https://api.megabull.in/api/order/my"
curl -s -H "api-key: YOUR_KEY" "https://api.megabull.in/api/position/my"
curl -s -H "api-key: YOUR_KEY" "https://api.megabull.in/api/holding/my"
```

### Step 5 — Monthly or virtual-money report

```bash
# June 2026 monthly P&L (month = 6, year = 2026)
curl -s -H "api-key: YOUR_KEY" \
  "https://api.megabull.in/api/report/monthly/6/2026"

# Day report
curl -s -H "api-key: YOUR_KEY" \
  "https://api.megabull.in/api/report/monthly/day/2026-06-19"

# Virtual money report (yyyy-MM-dd)
curl -s -H "api-key: YOUR_KEY" \
  "https://api.megabull.in/api/report/virtual/2026-05-31/2026-06-19"
```

---

## API reference

All paths are relative to `https://api.megabull.in`. Every request needs header: `api-key: <your-key>`.

### User

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/user/my` | User profile, virtual money, premium info |

### Market watch

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/marketwatch/instruments` | S3 CSV URL for all tradable instruments |
| `GET` | `/api/marketwatch/instruments?redirect=true` | HTTP 302 redirect to CSV download |
| `GET` | `/api/marketwatch/my` | User's market watch list |

### Orders

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/order/buysell` | Place buy/sell order |
| `PUT` | `/api/order/buysell/{orderId}` | Modify pending order |
| `GET` | `/api/order/my` | List open and executed orders |
| `PUT` | `/api/order/bulk/cancel` | Cancel multiple orders by ID |

#### Place / modify order body

Do **not** send `id` in the JSON body (modify uses `{orderId}` in the path).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `instrumentToken` | string | Yes | From instruments CSV |
| `qty` | integer | Yes | Quantity (&gt; 0) |
| `type` | enum | Yes | `BUY` or `SELL` |
| `duration` | enum | Yes | `MIS` (intraday) or `CNC` (delivery) |
| `orderType` | enum | Yes | `LIMIT`, `MKT`, or `SL` — **do not send `MKT_LIMIT`** |
| `price` | number | If LIMIT | Limit price |
| `triggerPrice` | number | If SL | Stop-loss trigger price |

**Rules:**

- **`LIMIT`** → provide `price`
- **`MKT`** → market order
- **`SL`** → provide `triggerPrice`

**Example — market order:**

```json
{
  "instrumentToken": "256265",
  "qty": 25,
  "type": "SELL",
  "duration": "MIS",
  "orderType": "MKT",
  "price": 0
}
```

**Example — stop loss:**

```json
{
  "instrumentToken": "256265",
  "qty": 25,
  "type": "BUY",
  "duration": "MIS",
  "orderType": "SL",
  "price": 0,
  "triggerPrice": 24800.0
}
```

#### Bulk cancel

`PUT /api/order/bulk/cancel` with JSON array of order IDs from `GET /api/order/my` or place/modify responses:

```json
[101, 102, 103]
```

Each result includes `status`: `SUCCESS` or `FAILED` and optional `msg`.

### Positions & holdings

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/position/my` | Open intraday/delivery positions |
| `GET` | `/api/holding/my` | CNC delivery holdings |

### Reports

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/report/monthly/{month}/{year}` | Monthly P&amp;L (`month` 1–12, e.g. `6` = June, `year` e.g. `2026`) |
| `GET` | `/api/report/monthly/day/{date}` | Day positions (`date` = `yyyy-MM-dd`, e.g. `2026-06-19`) |
| `GET` | `/api/report/virtual/{start}/{end}` | Virtual fund report (`start`/`end` = `yyyy-MM-dd`) |

---

## Typical integration flow

```mermaid
flowchart LR
    A[Generate API key] --> B[GET /marketwatch/instruments]
    B --> C[Parse CSV → instrumentToken]
    C --> D[POST /order/buysell]
    D --> E[GET /order/my]
    E --> F[GET /position/my]
    F --> G[GET /report/monthly/6/2026]
```

1. **Authenticate** with `api-key`
2. **Download instruments** → pick `instrumentToken`
3. **Place order** → store order `id`
4. **Modify** pending orders via `PUT /api/order/buysell/{orderId}`
5. **Cancel** via `PUT /api/order/bulk/cancel`
6. **Monitor** positions, holdings, and reports

---

## HTTP status codes

| Code | Meaning |
|------|---------|
| `200` | Success |
| `302` | Redirect (instruments with `redirect=true`) |
| `400` | Validation / business error (see `message` array) |
| `401` | Missing or invalid API key |
| `402` | Payment / access required |
| `503` | Instruments CSV not yet on S3 |

---

## Swagger / OpenAPI

Live interactive docs (Try it out with your API key):

- **Web:** [https://megabull.in/paper-trading-api-india.html](https://megabull.in/paper-trading-api-india.html)
- **OpenAPI JSON:** `https://api.megabull.in/api-docs/api-key`
- **Swagger UI:** `https://api.megabull.in/swagger-ui.html`

---

## FAQ

### Is this a real-money trading API?

No. MegaBull is **paper trading** / **simulation** only. Orders use **virtual money** on India's stock market simulator.

### Is the API free?

Yes. Sign up free, generate an API key, and use all documented endpoints at no cost.

### How often is the instrument list updated?

The instrument CSV is refreshed when the backend loads its cache (typically on application startup) and uploaded to public S3.

### Can I use both JWT and API key?

Protected API routes accept **`api-key`**. For API integrations, use only `api-key`. Expired Bearer tokens on protected routes return 401.

---

## About MegaBull

[MegaBull](https://megabull.in) provides **paper trading in India** for NSE-style instruments — practice strategies, learn order types (LIMIT, MKT, SL), and build automated **virtual trading** systems before going live.

**Paper trading API · Virtual trading · Market simulation · MegaBull India**

---

*Last updated: 2026. For the latest endpoint details, see the [official API documentation](https://megabull.in/paper-trading-api-india.html).*
