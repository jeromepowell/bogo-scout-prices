# BOGO Scout prices

Store price files that the BOGO Scout site reads.

| File | What it is |
|---|---|
| `retailer-prices-<retailer>-<region>.json` | Prices for one retailer in one price region (schema `retailer-prices/1`). |
| `walmart-store-map.json`, `target-store-map.json` | Which price region each Publix store maps to. |

Generated every 15 minutes by a job on Jerome's Mac. Do not edit by hand.

A file is only updated when it passes the schema checks and is newer than the one here. If a check fails, the previous copy stays and the site retires old prices on its own `freshUntil` time.
