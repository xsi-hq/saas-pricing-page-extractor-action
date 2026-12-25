# SaaS Pricing Page Extractor (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/saas-pricing-page-extractor/

GitHub Action that runs the public Apify Actor [xsi/saas-pricing-page-extractor](https://apify.com/xsi/saas-pricing-page-extractor) and writes the dataset rows to results.json. When the Actor returns a markdown field, those texts are also written to pricing.md.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run SaaS Pricing Page Extractor
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/saas-pricing-page-extractor-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          urls: |
            https://supabase.com/pricing
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: saas-pricing
          path: saas-pricing
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| urls | yes |  | Pricing page URLs or domains, one per line. |
| output-dir | no | saas-pricing | Directory where results.json and pricing.md are written. |
| discover | no | true | If true, look for /pricing or /plans when the URL is not a pricing page. Schema default is true. |
| max-pages | no | 500 | Upper limit of input URLs processed, from 1 to 5000. |
| include-markdown | no | true | If true, include the Markdown comparison table. Schema default is true. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |
| markdown-file | Path of the Markdown file built from returned markdown fields. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/saas-pricing-page-extractor/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one extracted pricing page costs $0.005. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/saas-pricing-page-extractor
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/saas-pricing-page-extractor
- XSI-Ai: https://xsi-ai.com

## n8n workflow

Importable n8n workflow: [n8n/saas-pricing-page-extractor-n8n.json](n8n/saas-pricing-page-extractor-n8n.json). It calls the public paid Apify Actor [xsi/saas-pricing-page-extractor](https://apify.com/xsi/saas-pricing-page-extractor) at `https://api.apify.com/v2/acts/xsi~saas-pricing-page-extractor/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/saas-pricing-page-extractor-make.json](make/saas-pricing-page-extractor-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/saas-pricing-page-extractor](https://apify.com/xsi/saas-pricing-page-extractor) at `https://api.apify.com/v2/acts/xsi~saas-pricing-page-extractor/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/saas-pricing-page-extractor-activepieces.json](activepieces/saas-pricing-page-extractor-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/saas-pricing-page-extractor](https://apify.com/xsi/saas-pricing-page-extractor) at `https://api.apify.com/v2/acts/xsi~saas-pricing-page-extractor/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
