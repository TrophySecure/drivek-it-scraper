[Drivek It Scraper](https://apify.com/lexis-solutions/drivek-it-scraper?fpr=data)

![banner](https://images.apifyusercontent.com/JE8wh5NybHxu4o0evpKiLA_rG6cM3wReZUEnndtxMb4/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9xZnBEa04xL1NjcmVlbnNob3QtMjAyNi0wMi0yMS1hdC0xMS00OC01Ni1QTS5wbmc.webp)

## What is the DriveK.it Scraper?

The DriveK.it Scraper is a web scraping tool that extracts car listing data from [DriveK.it](https://www.drivek.it), Italy's leading car comparison and configurator platform. It supports both new car offers and used car listings, providing comprehensive vehicle data including pricing, specifications, trims, images, dealer information, and equipment lists.

## What data can the DriveK.it Scraper extract?

### New cars (offerte)

- Brand, model, and full name
- Price range (min/max)
- Engine specifications (power, emissions, displacement, consumption)
- Available trims with pricing
- Financing, leasing, and rental pricing options
- Vehicle images

### Used cars (usato)

- Title, brand, model, and version
- Price and original price
- Registration date, mileage, fuel type, transmission
- Engine size, power, and color
- Dealer name and location
- Full equipment list
- Vehicle images

## What use cases does the DriveK.it Scraper have?

- Monitor new and used car pricing trends across the Italian market
- Compare pricing options (financing, leasing, long-term rental) across brands
- Track dealer inventory and used car availability
- Collect vehicle specification data for market analysis
- Build datasets for automotive research and competitive intelligence

## How to use the DriveK.it Scraper

1. [Create](https://apify.com/sign-up) an Apify account.
2. Open the DriveK.it Scraper.
3. Add your start URLs — new car search pages, used car search pages, or direct detail pages.
4. Set the maximum number of items per URL.
5. Click "Start" and wait for the data extraction.
6. Download your data in JSON, XML, CSV, Excel, or HTML format.

## Input

The scraper accepts the following input parameters:

- **startUrls** (array, required): URLs to start scraping from. Supports:

- New car search pages (`/offerte/bmw/`, `/offerte/auto-elettriche/`)
- Used car search pages (`/offerte-usato/`)
- Collection pages (`/collezioni/suv/`)
- Direct detail pages (`/bmw/serie-1/`, `/offerte-usato/toyota/yaris/229286/`)
- **maxItems** (integer): Maximum number of items to scrape per start URL. Default: 5.
- **proxyConfiguration** (object): Proxy settings for the scraping process.

Example input:

```
{
  "startUrls": [
    { "url": "https://www.drivek.it/offerte/bmw/" },
    { "url": "https://www.drivek.it/offerte-usato/" }
  ],
  "maxItems": 10
}
```

## Output

### New car output sample

```
{
  "url": "https://www.drivek.it/bmw/serie-1/",
  "type": "new",
  "brand": "BMW",
  "model": "Serie 1",
  "fullName": "BMW Serie 1",
  "minPrice": "€ 35.400*",
  "maxPrice": "€ 61.750",
  "priceCurrency": "EUR",
  "engine": {
    "power": "90-221 HP / 122-301 CV",
    "emissions": "182 - 112 g/km**",
    "displacement": "1499 - 1998 cm³",
    "consumption": "8.1 - 4.3 l/100 km**"
  },
  "trims": [
    { "name": "Serie 1", "priceFrom": "€ 35.400*", "rawPrice": 35400 },
    { "name": "MSport", "priceFrom": "€ 39.190*", "rawPrice": 39190 }
  ],
  "pricing": [
    {
      "label": "Approfitta dell'offerta",
      "type": "FINANCING",
      "finalPrice": "€ 277",
      "originalPrice": "€ 35400",
      "price": 277
    }
  ],
  "images": ["https://cdn-xy.drivek.com/..."]
}
```

### Used car output sample

```
{
  "url": "https://www.drivek.it/offerte-usato/toyota/yaris-cross/229286/",
  "type": "used",
  "title": "Toyota Yaris Cross",
  "brand": "Toyota",
  "model": "Yaris Cross",
  "versionName": "1.5H Trend E-CVT",
  "stockId": 229286,
  "price": 24800,
  "originalPrice": "€ 35.550",
  "priceCurrency": "EUR",
  "registrationDate": "6/2025",
  "mileage": "18000 km",
  "fuelType": "ibrido",
  "transmission": "automatico",
  "engineSize": "1.490 cm3",
  "power": "116 CV / 85 kW",
  "images": ["https://cdn.dealerk.it/..."],
  "dealer": {
    "name": "Linea Auto - Strada Valnure 18/D",
    "location": "Piacenza"
  },
  "equipments": [
    "Climatizzatore a controllo automatico",
    "Cruise control adattivo funzione stop/go",
    "Sistemi di navigazione 3D+voce"
  ]
}
```

## Supported URL types

| URL pattern | Description |
| --- | --- |
| `/offerte/bmw/` | New car offers filtered by brand |
| `/offerte/auto-elettriche/` | New electric car offers |
| `/offerte/noleggio-a-lungo-termine/` | Long-term rental offers |
| `/collezioni/suv/` | Collection pages (SUVs, etc.) |
| `/bmw/serie-1/` | Direct new car detail page |
| `/offerte-usato/` | All used car listings |
| `/offerte-usato/toyota/yaris/229286/` | Direct used car detail page |

## Integrations

Connect the DriveK.it Scraper with your existing tools and workflows through [Apify integrations](https://apify.com/integrations), including Make, Zapier, Slack, Google Sheets, GitHub, and webhooks.

## Using the DriveK.it Scraper with the Apify API

Access the scraper programmatically using the Apify API. Use the `apify-client` package for Node.js or Python integration. Check the [Apify API reference](https://docs.apify.com/api/v2) for complete documentation.

---

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us on our [website](https://www.lexis.solutions/?ref=apify-profile), [Email](mailto:scraping@lexis.solutions), or [LinkedIn](https://www.linkedin.com/company/lexis-solutions).

## Image Credit

Image credit: [drivek.it](https://www.drivek.it/)