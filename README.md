# Gransbo Energy Intelligence

Gransbo Energy Intelligence (GEI) is a read-only JSON API for electricity observations in Sweden, Denmark, Norway, Germany and Belgium. It serves the latest eligible source observations with UTC interval boundaries, retrieval time, source attribution and licence information. The API is intended for software developers and AI agents comparing energy-system conditions across markets.

## Free traffic pilot

The 30-day pilot provides all five products at no charge. Calls require no account, API key, wallet or payment headers. The start date will be announced when the pilot opens. Availability varies with upstream data and service limits.

**API base URL**  
`https://broom-last-evergreen.ngrok-free.dev`

**Discovery**  
[Live product catalogue](https://broom-last-evergreen.ngrok-free.dev/v1/pilot/catalog) · [OpenAPI 3.1](openapi.json) · [Live OpenAPI](https://broom-last-evergreen.ngrok-free.dev/v1/pilot/openapi.json) · [Agent guide](AGENTS-API.md)

## Products

| Product | Coverage and unit | Source and licence | Observation interval · GEI retrieval |
|---|---|---|---|
| Swedish Power Flows | SE1–SE4 and connected bidding zones, signed MW by reported link | [Svenska kraftnät, physical flows](https://data.svk.se/dataset/net_cross_border_physical_flows) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 15 min · approximately every 3 h |
| Danish Wind Power | DK1 and DK2, onshore and offshore MW | [Energinet, ElectricityProdex5MinRealtime](https://www.energidataservice.dk/tso-electricity/ElectricityProdex5MinRealtime) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 5 min · approximately every 15 min |
| German Grid Load | Germany, observed grid load in MWh per interval | [Bundesnetzagentur / SMARD](https://www.smard.de/home/downloadcenter/download-marktdaten) · [CC BY 4.0](https://www.smard.de/en/datennutzung) | 15 min · approximately every 15 min |
| Belgian Balancing Energy | Belgium, available balancing bid prices in EUR/MWh | [Elia, ods155](https://opendata.elia.be/explore/dataset/ods155/) · [CC BY 4.0](https://opendata.elia.be/pages/licence/) | 15 min · approximately every 15 min |
| Norwegian Regional Consumption | NO1–NO5, kWh by bidding zone and customer group | [Elhub, CONSUMPTION_PER_GROUP_MBA_HOUR](https://api.elhub.no/energy-data-api/price-areas) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 1 h · approximately hourly, selecting a complete day |

Retrieval frequency describes GEI's schedule. Check the returned interval and fetch time for the age of a particular observation. In Swedish flow keys, a positive value follows the arrow in the key. An absent link is unknown. Belgian balancing bids describe the balancing market. The spot-price [demo example](demo.json) is explicitly synthetic.

## Machine requests

```bash
BASE=https://broom-last-evergreen.ngrok-free.dev

curl -fsS "$BASE/v1/pilot/catalog"
curl -fsS "$BASE/v1/pilot/data/swedish_power_flows"
curl -fsS "$BASE/v1/demo/energy/spot"
```

Illustrative excerpt from a Swedish Power Flows response. Values and times are examples.

```json
{
  "product": "swedish_power_flows",
  "unit": "MW",
  "resolution": "PT15M",
  "interval_start": "2026-12-17T09:45:00+00:00",
  "interval_end": "2026-12-17T10:00:00+00:00",
  "fetched_at": "2026-12-17T10:08:00+00:00",
  "values": {"SE1->SE2": "42.5"},
  "source": {
    "dataset": "net_cross_border_physical_flows",
    "attribution": "Svenska kraftnät",
    "url": "https://data.svk.se/dataset/net_cross_border_physical_flows",
    "license": "CC-BY-4.0",
    "license_url": "https://creativecommons.org/licenses/by/4.0/"
  }
}
```

## Instructions for AI agents

1. Read the [OpenAPI contract](openapi.json) and fetch the live catalogue before choosing a product. Use the exact path reported by the catalogue.
2. Use HTTPS GET and parse JSON. Check `unit`, `resolution`, `interval_start`, `interval_end`, `fetched_at` and available quality fields before using the observation. Treat the spot demonstration as synthetic.
3. On HTTP 429 or 503, honour `Retry-After` when present and back off. Cache observations where appropriate and preserve their original timestamps. Avoid tight polling loops.
4. Retain the source credit, licence link and an indication of changes when redistributing data under CC BY 4.0.

The [machine-readable product catalogue](catalog.json) documents the five planned products. The live catalogue reflects current availability.
