# poe2Scout API Documentation

Comprehensive reference for the poe2Scout ("Jupiter") public API.

Version: 1.0  
OpenAPI: 3.1.0

Base URL prefix (relative): `/api`  
All endpoints below should be prefixed with `/api` unless otherwise stated.

> NOTE: Authentication details are not defined in the provided specification. All endpoints appear to be public. If authentication or rate limiting exists server‑side, document it here once available.

---
## Table of Contents
1. Overview
2. Error Model
3. Resources & Endpoints
	 - Root
	 - Leagues
	 - Items
4. Data Schemas
5. Pagination Conventions
6. Examples
7. Changelog / Future Enhancements

---
## 1. Overview
The API exposes pricing, categorization, and historical log data for Path of Exile 2 items (unique items & currency). It supports:

- Listing categories of unique & currency items
- Paginated search for unique items and currency items by category
- Fetching individual currency items by internal `apiId`
- Aggregated item listings (mixed unique & currency)
- Historical price logs per item
- Landing splash curated data (featured currency items)
- League metadata (including divine price baseline)

All responses are JSON. Timestamps use ISO 8601 (`YYYY-MM-DDTHH:mm:ssZ` or with offset) where applicable.

---
## 2. Error Model

Validation failures (HTTP 422) return:

```json
{
	"detail": [
		{
			"loc": ["query", "page"],
			"msg": "Value error, must be >= 1",
			"type": "value_error"
		}
	]
}
```

Field meanings:
- `loc`: Location path (e.g., `["query", "page"]`, `["path", "category"]`).
- `msg`: Human-friendly explanation.
- `type`: Machine-readable error category.

You should always validate inputs client-side to reduce 422 responses.

---
## 3. Resources & Endpoints

### 3.1 Root
| Method | Path | Summary |
|--------|------|---------|
| GET | `/` | Basic health/readiness root. Returns an empty or informational object. |

#### GET `/`
**Response 200**: `{}` (schema unspecified – treat as opaque health indicator).

---
### 3.2 Leagues
| Method | Path | Summary |
|--------|------|---------|
| GET | `/leagues` | Retrieve available leagues (with divine price reference). |

#### GET `/leagues`
Returns an array of `LeagueResponse` objects.

Sample:
```json
[
	{ "value": "Standard", "divinePrice": 180.5 },
	{ "value": "Hardcore", "divinePrice": 210.0 }
]
```

---
### 3.3 Items
Items section groups multiple functional sub-resources.

| Method | Path | Summary |
|--------|------|---------|
| GET | `/items/categories` | List unique & currency categories. |
| GET | `/items/filters` | Retrieve filters metadata (schema empty/unspecified). |
| GET | `/items` | Get all items (unique + currency) for a league. |
| GET | `/items/unique/{category}` | Paginated unique items for a category with optional search. |
| GET | `/items/currency/{category}` | Paginated currency items for a category with optional search. |
| GET | `/items/currencyById/{apiId}` | Fetch a single currency item (extended) by `apiId`. |
| GET | `/items/{itemId}/history` | Historical price logs for an item (by internal numeric id). |
| GET | `/items/landingSplashInfo` | Curated landing splash currency set. |

#### 3.3.1 GET `/items/categories`
Returns a `CategoryResponse` with two arrays: `unique_categories`, `currency_categories`.

Sample:
```json
{
	"unique_categories": [ { "id": 1, "apiId": "helmets", "label": "Helmets", "icon": "https://.../helmets.png" } ],
	"currency_categories": [ { "id": 101, "apiId": "currency", "label": "Currency", "icon": "https://.../currency.png" } ]
}
```

#### 3.3.2 GET `/items/filters`
Returns an (currently unspecified) JSON object for client filter configuration. The schema is empty in the spec — expect this to evolve.

#### 3.3.3 GET `/items`
List combined unique and currency items for a league.

Query Parameters:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `league` | string | Yes | League name. |

Response: Array where each element is either a `UniqueItemResponse` or a `CurrencyItemResponse` (discriminated externally — you can differentiate by presence of fields like `name` vs `text`).

#### 3.3.4 GET `/items/unique/{category}`
Paginated unique items in a category.

Path Parameters:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `category` | string | Yes | Category `apiId` (e.g., `helmets`). |

Query Parameters:
| Name | Type | Default | Description |
|------|------|---------|-------------|
| `search` | string | "" | Free-text search across name/type. |
| `page` | integer >=1 | 1 | 1-based page index. |
| `perPage` | integer 1..10000 | 25 | Page size. |
| `league` | string | Standard | League name. |

Response: `GetUniqueItemsResponse`
```json
{
	"currentPage": 1,
	"pages": 42,
	"total": 1042,
	"items": [
		{
			"id": 123,
			"itemId": 123,
			"iconUrl": "https://.../item.png",
			"text": "The Bringer of Rain",
			"name": "The Bringer of Rain",
			"categoryApiId": "helmets",
			"itemMetadata": { "rarity": "unique" },
			"type": "Nightmare Bascinet",
			"isChanceable": false,
			"priceLogs": [ { "price": 12.5, "time": "2025-08-30T14:20:00Z", "quantity": 4 } ],
			"currentPrice": 13.0
		}
	]
}
```

#### 3.3.5 GET `/items/currency/{category}`
Paginated currency items in a category.

Path Parameters:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `category` | string | Yes | Currency category `apiId` (e.g., `currency`). |

Query Parameters:
| Name | Type | Default | Description |
|------|------|---------|-------------|
| `search` | string | "" | Text search. |
| `page` | integer >=1 | 1 | 1-based page index. |
| `perPage` | integer 1..10000 | 25 | Page size. |
| `league` | string | Standard | League name. |

Response: `GetCurrencyItemsResponse` (paginated `CurrencyItemExtended` array)

#### 3.3.6 GET `/items/currencyById/{apiId}`
Fetch a single currency item (extended) by its `apiId`.

Path Parameters:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `apiId` | string | Yes | Currency item apiId (e.g., `divine-orb`). |

Query Parameters:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `league` | string | Yes | League name. |

Response object wrapper:
```json
{ "item": { /* CurrencyItemExtended */ } }
```

#### 3.3.7 GET `/items/{itemId}/history`
Retrieve historical price logs for any item by internal numeric `itemId`.

Path Parameters:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | integer | Yes | Internal item identifier. |

Query Parameters:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `league` | string | Yes | League name. |
| `logCount` | integer | Yes | Number of recent log entries to return. |

Response 200: Schema unspecified (likely an array of `PriceLogEntry` or enriched structure). Treat as implementation-defined until spec is updated.

#### 3.3.8 GET `/items/landingSplashInfo`
Returns `LandingSplashInfoResponse` containing curated `CurrencyItemExtended` entries for landing page display.

#### 3.3.9 GET `/items/filters`
Currently returns an empty schema `{}`. Placeholder for future filter descriptors (enums, ranges, etc.).

---
## 4. Data Schemas (Summary)

Only key fields are summarized; see OpenAPI for full constraints.

### Category
| Field | Type | Notes |
|-------|------|-------|
| `id` | integer | Internal id |
| `apiId` | string | Stable category key |
| `label` | string | Display label |
| `icon` | string | Icon URL |

### CategoryResponse
`unique_categories`: Category[]  
`currency_categories`: Category[]

### LeagueResponse
| Field | Type | Description |
|-------|------|-------------|
| `value` | string | League name |
| `divinePrice` | number | Divine Orb reference price |

### PriceLogEntry
| Field | Type | Description |
|-------|------|-------------|
| `price` | number | Unit price (likely in Divine equivalent) |
| `time` | datetime | Log timestamp |
| `quantity` | integer | Observed quantity context |

### UniqueItemExtended
Core unique item with extended metadata and pricing.
Key fields: `id`, `itemId`, `text`, `name`, `categoryApiId`, `type`, `isChanceable?`, `iconUrl?`, `itemMetadata?`, `priceLogs[]`, `currentPrice?`.

### UniqueItemResponse
Simplified list representation (subset of fields): `name`, `type`, `categoryApiId`, `priceLogs[]`, `currentPrice`.

### CurrencyItemExtended
Fields: `id`, `itemId`, `currencyCategoryId`, `apiId`, `text`, `categoryApiId`, `iconUrl?`, `itemMetadata?`, `priceLogs[]`, `currentPrice?`.

### CurrencyItemResponse
Simplified: `apiId`, `text`, `categoryApiId`, `priceLogs[]`, `currentPrice`.

### Paginated Wrappers
`GetUniqueItemsResponse` & `GetCurrencyItemsResponse` share: `currentPage`, `pages`, `total`, `items[]`.

### LandingSplashInfoResponse
`items`: `CurrencyItemExtended[]`.

### ValidationError & HTTPValidationError
As described in Error Model.

---
## 5. Pagination Conventions
- Both unique and currency listing endpoints accept `page` (>=1) and `perPage` (1..10000).
- Responses include: `currentPage`, `pages` (total pages), `total` (overall item count), and `items` (array).
- Clients should guard against overly large `perPage` to limit payload size.

---
## 6. Examples

### Fetch Unique Item Page
`GET /api/items/unique/helmets?page=1&perPage=25&league=Standard`

### Currency Search
`GET /api/items/currency/currency?search=divine&page=1&league=Standard`

### Single Currency Item by Id
`GET /api/items/currencyById/divine-orb?league=Standard`

### History
`GET /api/items/12345/history?league=Standard&logCount=90`

---
## 7. Changelog / Future Enhancements
Potential additions (not yet in spec):
- Explicit schema for `/items/filters` and `/items/{itemId}/history`
- Authentication & rate limiting docs
- Field-level currency units & conversions
- WebSocket or streaming endpoints for real-time price updates