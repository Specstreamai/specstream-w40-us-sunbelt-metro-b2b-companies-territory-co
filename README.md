# US Sunbelt Metro B2B Companies Territory Coverage Wave 40 Developer CLI Dataset 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Metro and 3 Digit ZIP B2B Directory** (9,143,628 total rows across territory ready US B2B company lists by metro area and 3 digit ZIP on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=us-metro-zip3-b2b-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Sunbelt Metro B2B Companies Territory Coverage Wave 40 Developer CLI Dataset 2026"
```

## Sample Schema

Columns: `company_name`, `category`, `sector_label`, `website`, `city`, `state`, `zip3_label`, `size_label`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/us-metro-zip3-b2b-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/us-metro-zip3-b2b-v2-lists
* Pricing comparison (Data Axle Infogroup Alternative Data Pricing 2026): https://specstream.ai/data-axle-infogroup-alternative-data-pricing-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
