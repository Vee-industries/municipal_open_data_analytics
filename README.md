# Municipal open-data analytics

Two studies on public municipal data: which New York City contracts were awarded without competition, and how information is lost across the job layers of the City of Vancouver's Engineering Services department.

- **Built for:** the AI in Municipal Governance hackathon, October 2026 (two solo projects)
- **Status:** complete
- **Author:** Kevin Vaillancourt, working with an AI assistant (Claude); see [AI use](#ai-use)
- **Licence:** Apache-2.0 for the code; the data files keep their sources' terms

## Projects

- [`municipal_bids/`](municipal_bids/): predicts which New York City contracts were awarded without competition, and measures how much a vendor's past award history improves the prediction. On later contracts, vendor history raises AUC from 0.795 to 0.858 (gradient boosting) and from 0.817 to 0.851 (logistic regression).
- [`municipal_coordination/`](municipal_coordination/): classifies City of Vancouver Engineering Services job titles into execution, coordination and governance layers, and models information loss across those layers.

## Data notes

- The Vancouver source data lists individual employees by name. Those files are not included here; the summaries by job title are. To rerun from scratch, download the remuneration data from the City of Vancouver Open Data Portal into `municipal_coordination/data/raw/`.
- The New York City contract files used by the scripts are included.

## AI use

Built with an AI assistant (Claude, Anthropic); every commit carries a Claude co-author line. The division of work is in [`municipal_coordination/docs/ai_use_disclosure.md`](municipal_coordination/docs/ai_use_disclosure.md).

## Licence

Apache-2.0 for the code. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). The data files come from New York City and City of Vancouver open data and keep their sources' terms.
