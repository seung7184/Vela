# Vela

I use a broad ETF as the starting point when I look at an individual stock. Vela gives me a place to write down why I would choose the stock, the case against it and what would change my mind.

The Python CLI reads a portfolio, a watchlist and an optional dated snapshot. It writes the review to Markdown. Keeping the snapshot date in the report matters when I come back to an old note and want to know what I knew at the time.

## Try a weekly review

From the repository root, using Python 3.11 or later:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m vela.cli weekly --snapshot-id weekly-2026-06-14
```

Open the generated file in `reports/weekly/`. The included [June 14 snapshot](data/processed/snapshots/2026-06-14-weekly.json) contains sample data. The report shows its age and flags stale inputs. This example runs offline.

For a single company, run `python -m vela.cli ticker NVDA --snapshot-id ticker-nvda-2026-06-14`. To prepare the same material for manual review in an AI tool, use the [context pack command](docs/context_packs.md). It saves a local Markdown file.

[Data sources and limitations](docs/data_sources.md) · [Investment policy](memory/investment_policy.md) · [Tests](tests)
