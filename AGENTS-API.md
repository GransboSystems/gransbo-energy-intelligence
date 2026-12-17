# Gransbo Energy Intelligence — agent guide

The free traffic pilot offers attributed energy observations. Free operations require no wallet or payment headers.

- Start with the OpenAPI specification and request `GET /v1/pilot/catalog` on its API origin. The live catalogue lists products with current data and their exact request paths.
- The five pilot products cover Belgian balancing bids, German observed grid load, Swedish physical power flows, Danish wind and Norwegian regional consumption. Responses identify the source dataset, attribution, licence, processing, UTC interval and fetch time.
- Swedish flows are signed MW relative to the arrow in each pair key. Positive values follow the arrow. Missing pairs do not imply zero flow.
- Danish onshore and offshore wind values are average MW by bidding zone over five minutes. German grid load is MWh per quarter-hour. Belgian balancing bids are in EUR/MWh. Norwegian consumption is kWh per hour by price area and customer group.
- `GET /v1/demo/energy/spot` returns an explicitly synthetic example. For `429` or `503`, respect the `Retry-After` header when present.
- When redistributing CC BY 4.0 observations, preserve the source credit and licence link and indicate what you changed.
