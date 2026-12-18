<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Ovoko Scraper API by Piloterr – scrape Ovoko data as JSON" width="100%"></a>
</p>

# Ovoko Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Ovoko Scraper API** lets you extract public data from Ovoko as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Ovoko Ad API** — Extract an Ovoko or RRR.lt used-part listing from its URL: price, currency, stock status, images, warranty, OEM codes, donor vehicle and seller.
- **Ovoko Search API** — Search Ovoko and RRR.lt used auto parts by OEM number or keywords from a search URL: listing SKU, URL, price, currency, OEM codes, seller, vehicle and pagination.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Ovoko Ad API](#ovoko-ad-api) | `/v2/ovoko/ad` | 100 | Extract an Ovoko or RRR.lt used-part listing from its URL |
| [Ovoko Search API](#ovoko-search-api) | `/v2/ovoko/search` | 100 | Search Ovoko and RRR.lt used auto parts by OEM number or keywords from a search URL |

## Table of contents

- [How it works](#how-it-works)
- [Ovoko Ad API](#ovoko-ad-api)
- [Ovoko Search API](#ovoko-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Ovoko Ad API

Extract an Ovoko or RRR.lt used-part listing from its URL: price, currency, stock status, images, warranty, OEM codes, donor vehicle and seller.

`GET | POST https://api.piloterr.com/v2/ovoko/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full Ovoko or RRR.lt listing URL, such as a Search `results[].url`. Ad does not search: an OEM number, a title or a SKU alone returns `400`. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/ovoko/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://rrr.lt/en/used-part/gak17092-17427526824-bmw-5-e60-e61-electric-radiator-cooling-fan",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OvokoAd = {
  id?: string;
  rhd?: boolean;
  sku?: string;
  url?: string;
  sold?: boolean;
  price?: number;
  images?: string[];
  seller?: {
    id?: number;
    name?: string;
    email?: string;
    ispro?: boolean;
    phone?: string;
    title?: string;
    rating?: number;
    address?: string;
    country?: {
      name?: string;
      isoalpha2?: string;
    };
    vatcode?: string;
    shortname?: string;
    suspended?: boolean;
    companycode?: string;
    istopseller?: boolean;
    isvatenabled?: boolean;
    workinghours?: {
      to?: string;
      from?: string;
      weekday?: number;
    }[];
    currentholidays?: unknown;
    isexpressdispatch?: boolean;
  };
  status?: string;
  quality?: string;
  vehicle?: {
    id?: number;
    make?: string;
    model?: {
      id?: number;
      name?: string;
      slug?: string;
      series?: Record<string, unknown>;
      yearend?: string;
      yearstart?: string;
    };
    images?: unknown[];
    attributes?: {
      type?: string;
      value?: string;
      translatable?: boolean;
    }[];
    description?: string;
  };
  category?: {
    id?: number;
    icon?: unknown;
    name?: string;
    slug?: string;
    parent?: {
      id?: number;
      icon?: unknown;
      name?: string;
      slug?: string;
      parent?: Record<string, unknown>;
    };
  };
  currency?: string;
  discount?: number;
  position?: unknown;
  warranty?: unknown;
  attributes?: unknown[];
  part_number?: string;
  part_numbers?: string[];
  display_labels?: unknown[];
};

const params = new URLSearchParams({
  "query": "https://rrr.lt/en/used-part/gak17092-17427526824-bmw-5-e60-e61-electric-radiator-cooling-fan",
});

const response = await fetch(`https://api.piloterr.com/v2/ovoko/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OvokoAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/ovoko/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://rrr.lt/en/used-part/gak17092-17427526824-bmw-5-e60-e61-electric-radiator-cooling-fan"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "gak17092",
  "rhd": false,
  "sku": "gak17092",
  "url": "https://rrr.lt/en/used-part/gak17092-17427526824-bmw-5-e60-e61-electric-radiator-cooling-fan",
  "sold": false,
  "price": 271.81,
  "images": [
    "https://images.ovoko.com/bl/542x407/gak/0/0/0/0/1/7/0/9/2/3f11f9f5c5469526f68144619d979079-bmw_5_e60_e61_electric_radiator_cooling_fan.jpg",
    "https://images.ovoko.com/bl/542x407/gak/0/0/0/0/1/7/0/9/2/54c5d5f2267b4ae5b5507b25e0d0dd5b-bmw_5_e60_e61_electric_radiator_cooling_fan.jpg"
  ],
  "seller": {
    "id": 0,
    "name": "example",
    "email": "example",
    "ispro": false,
    "phone": "example",
    "title": "example",
    "rating": 0,
    "address": "example",
    "country": {
      "name": "example",
      "isoalpha2": "example"
    },
    "vatcode": "example",
    "shortname": "example",
    "suspended": false,
    "companycode": "example",
    "istopseller": true,
    "isvatenabled": true,
    "workinghours": [
      {
        "to": "example",
        "from": "example",
        "weekday": 0
      },
      {
        "to": "example",
        "from": "example",
        "weekday": 0
      }
    ],
    "currentholidays": null,
    "isexpressdispatch": false
  },
  "status": "IN_STOCK",
  "quality": "USED",
  "vehicle": {
    "id": 41635446,
    "make": "BMW",
    "model": {
      "id": 1391,
      "name": "5 E60 E61",
      "slug": "bmw--4wye/5-e60-e61-2004-2010--yhpi",
      "series": {
        "id": 6,
        "name": "Series 5",
        "slug": "bmw--4wye/series-5--kdh5",
        "manufacturer": {}
      },
      "yearend": "2010",
      "yearstart": "2004"
    },
    "images": [],
    "attributes": [
      {
        "type": "YEARS",
        "value": "2004",
        "translatable": false
      },
      {
        "type": "FUEL_TYPE",
        "value": "gasoline",
        "translatable": true
      }
    ],
    "description": "BMW 5 E60 E61 (04 - 10) 2004, 125kw, 2171cm3 M54-B22"
  },
  "category": {
    "id": 233,
    "icon": null,
    "name": "Electric radiator cooling fan",
    "slug": "air-conditioning-heating-system-radiators--ynci/radiators-fans--5g2e/electric-radiator-cooling-fan--lxu1",
    "parent": {
      "id": 227,
      "icon": null,
      "name": "Radiators/fans",
      "slug": "air-conditioning-heating-system-radiators--ynci/radiators-fans--5g2e",
      "parent": {
        "id": 197,
        "icon": "icon-air-conditioner",
        "name": "Air conditioning-heating system/radiators",
        "slug": "air-conditioning-heating-system-radiators--ynci"
      }
    }
  },
  "currency": "EUR",
  "discount": 89,
  "position": null,
  "warranty": null,
  "attributes": [],
  "part_number": "17427526824",
  "part_numbers": [
    "17427526824"
  ],
  "display_labels": []
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `rhd` | boolean |  |
| `sku` | string |  |
| `url` | string |  |
| `sold` | boolean |  |
| `price` | number |  |
| `images` | string[] |  |
| `seller` | object |  |
| `seller.id` | integer |  |
| `seller.name` | string |  |
| `seller.email` | string |  |
| `seller.ispro` | boolean |  |
| `seller.phone` | string |  |
| `seller.title` | string |  |
| `seller.rating` | integer |  |
| `seller.address` | string |  |
| `seller.country` | object |  |
| `seller.vatcode` | string |  |
| `seller.shortname` | string |  |
| `seller.suspended` | boolean |  |
| `seller.companycode` | string |  |
| `seller.istopseller` | boolean |  |
| `seller.isvatenabled` | boolean |  |
| `seller.workinghours[]` | object[] |  |
| `seller.currentholidays` | null |  |

## Ovoko Search API

Search Ovoko and RRR.lt used auto parts by OEM number or keywords from a search URL: listing SKU, URL, price, currency, OEM codes, seller, vehicle and pagination.

`GET | POST https://api.piloterr.com/v2/ovoko/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full Ovoko or RRR.lt search URL. Put the OEM number or keywords in `q`. A bare OEM number returns `400`. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/ovoko/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://rrr.lt/en/search?q=17427526824",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type OvokoSearch = {
  results?: {
    id?: string;
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    seller?: {
      name?: string;
    };
    vehicle?: string;
    currency?: string;
    part_number?: string;
    part_numbers?: string[];
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "https://rrr.lt/en/search?q=17427526824",
});

const response = await fetch(`https://api.piloterr.com/v2/ovoko/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as OvokoSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/ovoko/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://rrr.lt/en/search?q=17427526824"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "gak17092",
      "url": "https://rrr.lt/en/used-part/gak17092-17427526824-bmw-5-e60-e61-electric-radiator-cooling-fan",
      "image": "https://images.ovoko.com/br/fill/1024x768/gak/0/0/0/0/1/7/0/9/2/3f11f9f5c5469526f68144619d979079-bmw_5_e60_e61_electric_radiator_cooling_…",
      "price": 271.81,
      "title": "Electric radiator cooling fan",
      "seller": {
        "name": "example"
      },
      "vehicle": "BMW 5 E60 E61  2004  2171cm3  125kW Gasoline Automatic  113 680km",
      "currency": "EUR",
      "part_number": "17427526824",
      "part_numbers": [
        "17427526824"
      ]
    },
    {
      "id": "tpe867994",
      "url": "https://rrr.lt/en/used-part/tpe867994-17427526824-bmw-5-e60-e61-electric-radiator-cooling-fan",
      "image": "https://images.ovoko.com/bl/fill/1024x768/tpe/0/0/0/8/6/7/9/9/4/839dae02a870c819a770241a0b2ef1b2-bmw_5_e60_e61_electric_radiator_cooling_…",
      "price": 156.2,
      "title": "Electric radiator cooling fan",
      "seller": {
        "name": "example"
      },
      "vehicle": "BMW 5 E60 E61  2005  2979cm3  170kW Gasoline Manual",
      "currency": "EUR",
      "part_number": "17427526824",
      "part_numbers": [
        "17427526824",
        "B1765BEHR"
      ]
    }
  ],
  "pagination": {
    "next": "https://rrr.lt/en/search?q=17427526824&page=2",
    "page": 1,
    "per_page": 15,
    "total_pages": 3,
    "total_results": 42
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].title` | string |  |
| `results[].seller` | object |  |
| `results[].vehicle` | string |  |
| `results[].currency` | string |  |
| `results[].part_number` | string |  |
| `results[].part_numbers` | string[] |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Ovoko plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Ovoko?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/ovoko/ad` **100**, `/v2/ovoko/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Ovoko API return?

Each endpoint returns structured JSON: **Ovoko Ad** — `id`, `rhd`, `sku`, `url`, `sold`, `price`; **Ovoko Search** — `results[]`, `results[].id`, `results[].url`, `results[].image`, `results[].price`, `results[].title`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Automobile.tn Scraper API](https://github.com/piloterr/automobiletn-scraper)
- [Autoplius Scraper API](https://github.com/piloterr/autoplius-scraper)
- [AutoScout24 Scraper API](https://github.com/piloterr/autoscout24-scraper)
- [Autotalli Scraper API](https://github.com/piloterr/autotalli-scraper)
- [Autotrader Scraper API](https://github.com/piloterr/autotrader-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Ovoko is a trademark of its respective owner. This repository is not affiliated with or endorsed by Ovoko. Examples are released under the MIT license.</sub>
