# SEC Form D Biotech 5M to 25M Startups 2026

Structured zero PII sample of biotechnology companies raising $5M to $25M in SEC Form D offerings, with CIK, filing date, entity type, state, amount sold, and verified SEC EDGAR source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **4,872 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (4,872 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/sec-formd-startup-lists/formd-biotechnology-5m-to-25m
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/sec-formd-startup-lists/formd-biotechnology-5m-to-25m.md
* **Browse all slices in this family:** https://specstream.ai/data/sec-formd-startup-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `accession_number` | Verified field from SpecStream |
| `issuer_name` | Verified field from SpecStream |
| `cik` | Verified field from SpecStream |
| `filing_date` | Verified field from SpecStream |
| `industry_group` | Verified field from SpecStream |
| `entity_type` | Verified field from SpecStream |
| `city` | Verified field from SpecStream |
| `state_name` | Verified field from SpecStream |
| `total_offering` | Verified field from SpecStream |
| `amount_sold` | Verified field from SpecStream |
| `exemptions` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
