# Shopify Store Leads

Discover public Shopify stores by niche or enrich a list of known store domains. The examples call the hosted [Apify Actor](https://apify.com/deepmine/shopify-store-leads) and return its default dataset as JSON.

<!-- price-sync: actor=deepmine/shopify-store-leads -->
> **All-in price, checked December 15, 2026:** [Shopify Store Leads](https://apify.com/deepmine/shopify-store-leads) costs $1.49 on Free and $0.89 on Business per 1,000 stores, each unique store charged once, with no start fee.
>
> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [Shopify Store Leads](https://apify.com/deepmine/shopify-store-leads) by its permanent Actor ID, `2o529rhsJUVLcUN7p`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("2o529rhsJUVLcUN7p").call(  # Shopify Store Leads
    run_input={
        "mode": "enrichment",
        "storeDomains": ["deathwishcoffee.com"],
        "maxStores": 1,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.ts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('2o529rhsJUVLcUN7p').call( // Shopify Store Leads
  {
    mode: 'enrichment',
    storeDomains: ['deathwishcoffee.com'],
    maxStores: 1,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/2o529rhsJUVLcUN7p/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode":"enrichment","storeDomains":["deathwishcoffee.com"],"maxStores":1}'
```

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 15, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, one store by domain.
- [`discover-coffee-stores.json`](examples/presets/discover-coffee-stores.json): 25 US Shopify stores for one topic.
- [`stores-without-klaviyo.json`](examples/presets/stores-without-klaviyo.json): 25 running shoe stores where Klaviyo is not visible.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/shopify-store-leads` works too (`deepmine~shopify-store-leads` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell using your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one example from the repository root. Each live invocation starts a separate run and may incur charges.

| Client | Install | Run |
| --- | --- | --- |
| [Python 3.11+](examples/python/run.py) | `python3 -m pip install 'apify-client>=2.5,<4'` | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `npm install --no-save --package-lock=false apify-client@2` | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | Use the system curl and Bash | `bash examples/curl/run.sh` |

Use `--dry-run` to print the input without installing the SDK, setting a token, or starting a run. To use your own input, pass its JSON file path as an argument. The SDK examples wait for the run to finish. For runs that could take more than five minutes, use an SDK or the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) instead of the synchronous HTTP request.

## Example input

Start with one known store domain and return a row only if it is identified as Shopify. See the [Actor input form](https://apify.com/deepmine/shopify-store-leads/input-schema) for more options.

```json
{
  "mode": "enrichment",
  "storeDomains": [
    "deathwishcoffee.com"
  ],
  "maxStores": 1,
  "onlyShopify": true
}
```

## Output fields

Selected dataset fields. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `domain` | Store domain |
| `name` | Store name when available |
| `url` | Storefront URL |
| `isShopify` | Whether Shopify was detected |
| `currency` | Storefront currency when available |
| `catalog` | Summary of visible product catalog data |
| `technologies` | Detected storefront tools |

## Pricing

Pricing checked on 2026-12-15 UTC. Prices are in USD per 1,000 events. Your Apify plan determines the tier. Check [current pricing](https://apify.com/deepmine/shopify-store-leads/pricing) before running at scale.

| Event | FREE | BRONZE | SILVER | GOLD | PLATINUM | DIAMOND | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Store result | $1.49 | $1.29 | $1.09 | $0.89 | $0.89 | $0.89 | One unique store saved to your results. No start fee. |

## SDK examples

The [Python](examples/python/run.py) and [Node.js](examples/node/run.mjs) scripts load [the example JSON](examples/input.json) and read the token from `APIFY_TOKEN`. These are the functions they use to start a run and read its dataset.

**Python**

```python
def run_actor(payload, token):
    from apify_client import ApifyClient

    client = ApifyClient(token=token)
    run = client.actor("deepmine/shopify-store-leads").call(run_input=payload)
    # apify-client 3 returns the run as an object, older versions as a dict
    if run is not None and not isinstance(run, dict):
        run = {"status": run.status, "defaultDatasetId": run.default_dataset_id}
    if not run or run["status"] != "SUCCEEDED" or not run["defaultDatasetId"]:
        raise RuntimeError("Actor run did not succeed; check Apify Console.")
    return list(client.dataset(run["defaultDatasetId"]).iterate_items())
```

**Node.js**

```javascript
export async function runActor(payload, token) {
  const { ApifyClient } = await import('apify-client');
  const client = new ApifyClient({ token });
  const run = await client.actor("deepmine/shopify-store-leads").call(payload);
  if (run?.status !== 'SUCCEEDED' || !run.defaultDatasetId) {
    throw new Error('Actor run did not succeed; check Apify Console.');
  }
  const dataset = client.dataset(run.defaultDatasetId);
  const records = [];
  for (let offset = 0; ; ) {
    const { items, total } = await dataset.listItems({ offset, limit: 1000 });
    records.push(...items);
    offset += items.length;
    if (items.length === 0 || offset >= total) return records;
  }
}
```

## MCP

Merge [mcp/config.json](mcp/config.json) into your MCP client configuration and replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` with Node.js 22 or later.

```json
{
  "mcpServers": {
    "shopify-store-leads": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/shopify-store-leads",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Enrich deathwishcoffee.com. Return the domain, detected platform, and storefront currency if available.

## n8n

Import [n8n/workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to run the HTTP Request node and read the dataset.

## FAQ

**How do I search for new stores?**  
Set `mode` to `discovery` and send topics in `keywords`. Use `storeDomains` for enrichment.

**Can I preview the input without a run?**  
Yes. Append `--dry-run` to any command in the quick start.

The example code is available under the [MIT License](LICENSE).
