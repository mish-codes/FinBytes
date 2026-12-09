# FinBytes

A technical blog on Python internals, quantitative finance and building reliable systems.

**Live site:** https://mish-codes.github.io/FinBytes/

## What's in it

| Section | What it covers |
|---|---|
| [Deep Dives](https://mish-codes.github.io/FinBytes/notes/) | How Python works under the hood: the GIL and concurrency, reference counting and garbage collection, descriptors, the MRO, the import system. Also refreshers on counterparty risk and XVA, regulation and infrastructure. |
| [Python](https://mish-codes.github.io/FinBytes/python/) | Practical references: testing, async, data handling, packaging. |
| [Design & Reliability](https://mish-codes.github.io/FinBytes/design/) | Notes on building systems that stay up. |
| [Math / Finance](https://mish-codes.github.io/FinBytes/math-finance/) | The finance behind the code, such as P&L explain and attribution. |
| [Quant Lab](https://mish-codes.github.io/FinBytes/quant-lab/) | Write-ups for [QuantLabs](https://quantlabs.streamlit.app/), around 30 Streamlit apps for risk, portfolio and market analytics ([source](https://github.com/mish-codes/QuantLab)). |
| [Cheatsheets](https://mish-codes.github.io/FinBytes/cheatsheets/) | Short PDF quick references: Python, pandas, C#, C++, pytest, Git, Redis, design patterns, reliability. |
| [Etymology graph](https://mish-codes.github.io/FinBytes/quant-lab/etymology/) | An interactive word-origin graph, driven by a validated YAML dataset (etymologies adapted from Wiktionary, CC BY-SA 4.0). |

## How it's built

- **Jekyll 4** with the **Chirpy 7** theme. The site source lives in [`docs/`](docs/).
- **GitHub Actions** ([`pages-deploy.yml`](.github/workflows/pages-deploy.yml)) builds `docs/` and deploys it to GitHub Pages on every push to `master`.
- **Ruby validation** for the etymology dataset: [`scripts/validate_etymology.rb`](scripts/validate_etymology.rb), with a Minitest suite and fixtures.
- Written with an AI-assisted workflow. [`CLAUDE.md`](CLAUDE.md) documents the repo's conventions.

## Repo layout

```
docs/
  _posts/       blog posts
  _notes/       Deep Dives (Python internals, refreshers)
  _quant_lab/   QuantLabs write-ups
  _cpp/         C++ series
  _tabs/        top-level navigation pages
  _pages/       standalone pages (Cheatsheets)
  _layouts/     custom layouts (tabbed notes, Quant Lab projects)
  _data/        etymology dataset
scripts/        etymology validator + tests (Ruby)
```

## Run locally

```bash
cd docs
bundle install
bundle exec jekyll serve --future
```

Validate the etymology data after editing it:

```bash
ruby scripts/validate_etymology.rb docs/_data/etymology.yml
ruby scripts/test_validate_etymology.rb
```

## Licence

[CC0 1.0 Universal](LICENSE): public domain.

One exception: the etymology data in `docs/_data/etymology.yml` is adapted from [Wiktionary](https://en.wiktionary.org/) and stays under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
