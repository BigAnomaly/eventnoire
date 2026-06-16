[Eventnoire](https://apify.com/hypebridge/eventnoire?fpr=data)

# Eventnoire Events Scraper

Scrapes event listings and details from [Eventnoire.com](https://www.eventnoire.com), a platform for Black culture events.

## Features

- **Discover Pages**: Scrape event listings from search/discover pages with filters
- **Event Details**: Extract full event information including dates, venues, descriptions
- **Organizer Pages**: Scrape all events from a specific organizer
- **Flexible Input**: Accept any Eventnoire URL type

## Supported URL Types

| Type | URL Pattern | Example |
| --- | --- | --- |
| Discover/Search | `/discover?...` | `eventnoire.com/discover?location=atlanta_ga` |
| Event Detail | `/events/{slug}` | `eventnoire.com/events/blk-drinks-atlanta` |
| Organizer | `/o/{slug}` | `eventnoire.com/o/eventnoire-events` |

## Input

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `startUrls` | array | (required) | URLs to scrape - any supported URL type |
| `maxItems` | number | 100 | Maximum events to scrape (0 = unlimited) |
| `includeDetails` | boolean | true | Fetch full details from event pages |
| `proxyConfiguration` | object | Apify Proxy | Proxy settings |

### Example Input

```
{
  "startUrls": [
    {
      "url": "https://www.eventnoire.com/discover?sort_by=name&location=atlanta_ga&date=2026-01-24&category=All"
    },
    { "url": "https://www.eventnoire.com/events/blk-drinks-atlanta" }
  ],
  "maxItems": 50,
  "includeDetails": true
}
```

## Output

Each event includes:

- **Basic Info**: title, url, description, imageUrl
- **Date/Time**: date, startTime, endTime
- **Location**: venue, address, city, state
- **Organizer**: organizer, organizerUrl
- **Pricing**: price, currency, isFree, hasTickets
- **Metadata**: category, scrapedAt

### Sample Output

```
{
  "title": "BLK Drinks On Us - Meet Us Outside in Atlanta",
  "url": "https://www.eventnoire.com/events/blk-drinks-atlanta",
  "date": "Saturday, January 24, 2026",
  "startTime": "09:00PM",
  "endTime": "01:00AM",
  "venue": "Rock Steady - Atlanta",
  "address": "907 Marietta Street NorthWest",
  "city": "Atlanta",
  "state": "GA",
  "description": "Calling all singles! The BLK App and Eventnoire are keeping the drinks...",
  "organizer": "Eventnoire Events",
  "organizerUrl": "https://www.eventnoire.com/o/eventnoire-events",
  "imageUrl": "https://res.cloudinary.com/eventservice/image/upload/...",
  "category": "Food & Drink",
  "hasTickets": true,
  "scrapedAt": "2026-01-19T10:30:00.000Z"
}
```