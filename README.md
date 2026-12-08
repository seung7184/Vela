# Vela

Vela is an offline Python research journal for comparing a stock research thesis with a broad ETF alternative. It reads a portfolio, a watchlist and an optional dated snapshot, then writes a Markdown review or a context pack for manual review. Keeping the snapshot date in the report makes it possible to distinguish the research context from a later update.

## Try a weekly review

From the repository root, using Python 3.11 or later:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m vela.cli weekly --snapshot-id weekly-2026-06-14
```

Open the generated file in `reports/weekly/`. The included [June 14 snapshot](data/processed/snapshots/2026-06-14-weekly.json) is a manually prepared example with missing market values, not a verified historical market feed. Reports show the snapshot age and flag stale inputs. This command uses local data.

For a single company, run `python -m vela.cli ticker NVDA --snapshot-id ticker-nvda-2026-06-14`. The [context pack command](docs/context_packs.md) prepares local Markdown for manual review in an AI tool; it does not itself call an LLM.

## A reproducible portfolio example

The starter `portfolio.csv` contains zero quantity, cost basis and market value fields. To exercise the CSV loader with non-zero values, use the [fictional single-currency example](examples/synthetic_portfolio.csv). Its tickers and amounts are invented.

```python
from decimal import Decimal
from vela.load_portfolio import load_portfolio, portfolio_total_market_value

positions = load_portfolio("examples/synthetic_portfolio.csv")
assert len(positions) == 3
assert {position.currency for position in positions} == {"EUR"}
assert portfolio_total_market_value(positions) == Decimal("1500.25")
```

The loader parses monetary values as `Decimal`, validates required columns and sums the supplied market values. It does not fetch prices or calculate market value from quantity. The total is a raw sum, so inputs must share a currency; there is no FX conversion. Blank numeric fields currently default to zero.

## Validation and scope

```bash
python -m pytest
```

The [loader tests](tests/test_loaders.py) cover input parsing, required columns, watchlist constraints and the synthetic portfolio total. The [CLI tests](tests/test_cli.py) cover local report generation and missing-snapshot handling. The project is a research aid, not a backtested investment strategy, live portfolio valuation, or automated trading system.

[Data sources and limitations](docs/data_sources.md) · [Tests](tests)
