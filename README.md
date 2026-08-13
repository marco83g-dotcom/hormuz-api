# Strait of Hormuz Ship Monitor — Free JSON API

Free, no-auth JSON API for **live and historical ship traffic through the Strait of Hormuz** — the chokepoint carrying ~20% of the world's oil. Data is collected from AIS transponders every 30 minutes, 24/7, covering ~950 vessels across the Persian Gulf and the Gulf of Oman.

**Dashboard:** https://hormuz.data-tracking.net/

**Base URL:** `https://hormuz.data-tracking.net/api`

No API key. No registration. HTTPS only. Please keep request rates reasonable (data updates every 30 minutes, so polling faster than that gains nothing) and attribute `hormuz.data-tracking.net` when you publish derived work (CC BY 4.0).

---

## Endpoints

### `GET /api/summary?hours=24`
Dashboard headline stats: ship counts by zone, inbound/outbound crossings, ships currently mid-strait, and estimated oil export (barrels) over a rolling window.

```bash
curl "https://hormuz.data-tracking.net/api/summary?hours=24"
```

```json
{
  "total_ships": 934,
  "persian_gulf_ships": 782,
  "gulf_of_oman_ships": 152,
  "inbound": 4,
  "outbound": 9,
  "outbound_oman": 6,
  "outbound_iran": 2,
  "oil_export_barrels": 4260000,
  "in_strait": 29,
  "total_crossings": 13,
  "last_poll": "2026-08-13T02:38:12+00:00",
  "period_hours": 24
}
```

### `GET /api/crossings?hours=24&direction=completed&limit=100`
Recent strait crossings with ship details (name, type, flag, DWT, destination, transit lane). `direction`: `completed` | `inbound` | `outbound` | `in_strait`.

### `GET /api/crossings/by_type?hours=24`
Crossings grouped by vessel category (VLCC, product/chem tanker, bulk carrier, container, LNG/LPG, ...), with total DWT per direction.

### `GET /api/crossings/daily?days=30`
Daily crossing counts by direction — the core historical series.

### `GET /api/ships`
Current position, speed, course, zone, type, flag, DWT and destination for every tracked ship (latest poll). Optional filters: `zone`, `category`.

### `GET /api/ships/by_zone`
Ship counts per zone per category.

### `GET /api/ships/directory`
Searchable directory of all tracked vessels. Params: `q`, `category`, `zone`, `flag`.

### `GET /api/ships/daily?days=30`
Daily unique-ship counts per zone.

Full endpoint reference (kept current, machine-readable): https://hormuz.data-tracking.net/llms.txt

---

## Data notes

- **Coverage:** Persian Gulf (lat 23.5–30.24, lon 47.36–56.15) and Gulf of Oman (lat 22.4–26.09, lon 56.3–60.89). Crossings are detected when a vessel transitions between the two zones.
- **Cadence:** positions polled every 30 minutes; historical data retained 90 days; daily aggregates kept indefinitely.
- **Wartime caveat:** since mid-July 2026, GPS/AIS jamming linked to the Iran conflict degrades position reporting in parts of the strait. The detection pipeline compensates by inferring transits, but crossing counts and oil-export estimates should be read as conservative lower bounds.
- **Oil export estimate:** outbound crude/product-tanker DWT × load factor × barrels/ton — an AIS-derived proxy, not customs data.

## License & attribution

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, including commercially, with attribution to [hormuz.data-tracking.net](https://hormuz.data-tracking.net/).

## Contact

Use the feedback form on the [dashboard](https://hormuz.data-tracking.net/) (footer → Feedback & suggestions).
