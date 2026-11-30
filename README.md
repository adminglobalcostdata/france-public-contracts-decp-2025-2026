# France Public Procurement Contracts DECP 2025-2026

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/france-public-contracts-decp-2025-2026) ![Licence](https://img.shields.io/badge/licence-Licence_Ouverte_2.0-blue) ![Records](https://img.shields.io/badge/records-318%2C604-green)

Search French public procurement contracts notified in 2025-2026 (DECP essential data): buyer, supplier company, object, amount, CPV code, procedure, nature, notification date, duration and number of offers. Suppliers are legal entities only. Embedded data, pay per record.

## What you get
- **318,604 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [France Public Procurement Contracts DECP 2025-2026 on Apify](https://apify.com/phonic_lily/france-public-contracts-decp-2025-2026).

## One record
```json
{
  "contract_key": "2000703240001320260000170016|34340353103351",
  "contract_uid": "2000703240001320260000170016",
  "notification_date": "2026-11-06",
  "notification_year": 2026,
  "supplier_siren": "343403531",
  "supplier_siret": "34340353103351",
  "supplier_name": "COLLECTES VALORISATION ENERGIE DECHETS - COVED",
  "supplier_size": "GE",
  "supplier_city": "Paris 8e Arrondissement",
  "supplier_department": "Paris",
  "buyer_siret": "20007032400013",
  "buyer_name": "CC DU TERRITOIRE DE LUNEVILLE A BACCARAT"
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/france-public-contracts-decp-2025-2026').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~france-public-contracts-decp-2025-2026/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `contract_key` | Contract uid + supplier SIRET. |
| `contract_uid` | DECP contract uid (shared by co-contractors). |
| `notification_date` | Notification date (ISO), null if invalid. |
| `notification_year` | Year. |
| `supplier_siren` | Supplier SIREN. |
| `supplier_siret` | Supplier SIRET. |
| `supplier_name` | Supplier legal name. |
| `supplier_size` | PME / ETI / GE, null if unknown. |
| `supplier_city` | Supplier city. |
| `supplier_department` | Supplier department name. |
| `buyer_siret` | Buyer SIRET. |
| `buyer_name` | Buyer name. |
| `buyer_city` | Buyer city. |
| `buyer_department` | Buyer department name. |
| `buyer_region` | Buyer region. |
| `object` | Contract object (first 500 chars). |
| `amount_eur` | Declared amount EUR, null if absent. |
| `amount_normalised_eur` | Source-normalised amount EUR, null if absent. |
| `amount_flag` | suspect / aberrant / null. |
| `cpv_code` | CPV code. |
| `procedure` | Procedure. |
| `nature` | Nature. |
| `duration_months` | Duration in months. |
| `offers_received` | Offers received, null if not declared. |
| `innovative` | Innovative contract flag. |

## Data, licence and attribution
DECP consolidated tabular dataset (data.gouv.fr, Licence Ouverte 2.0), current data only (superseded modifications excluded), notification dates up to 2026-07. One row per supplier per contract (contract_key = uid|supplier SIRET). A supplier row is kept only if the supplier is a legal entity: confirmed by the INSEE SIRENE extract (not an individual entrepreneur, fully diffusible), or, when absent from the extract, classified ETI/GE or carrying a company legal form in its name. Rows with no supplier SIREN or an unverifiable supplier (possible individual) are dropped. Amounts are as declared: amount_flag marks values the source qualifies as suspect or aberrant; amount fields are null when absent, never 0. Offers received and duration are null when not declared. Dates before 2000 are source errors and set to null. This Actor holds the contracts notified in 2025-2026; the other years are in sibling Actors named france-public-contracts-decp-<years>, split only to keep each embedded file small.

**Licence:** Licence Ouverte 2.0 (Etalab)

**Attribution:** Source: data.gouv.fr, Donnees essentielles de la commande publique (DECP) consolidees, Licence Ouverte 2.0 (Etalab); supplier verification with INSEE SIRENE.

Snapshot date: 2026-11-12. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/france-public-contracts-decp-2025-2026.html](https://adminglobalcostdata.github.io/datasets/france-public-contracts-decp-2025-2026.html).
