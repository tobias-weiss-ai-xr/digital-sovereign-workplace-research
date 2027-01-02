<h1 align="center">
  <strong>Digital Sovereign Workplace</strong>
</h1>
<h3 align="center">Evidence base for digital sovereign workplace research</h3>

<p align="center">
  <a href="assets/hero.svg"><img src="assets/hero.svg" alt="Digital Sovereign Workplace hero banner"></a>
</p>

### 🔗 Links

- **License**: https://github.com/tobias-weiss-ai-xr/digital-sovereign-workplace-research/blob/main/LICENSE
- **CI**: https://github.com/tobias-weiss-ai-xr/digital-sovereign-workplace-research/actions/workflows/validate.yml
- **GitHub Pages**: https://tobias-weiss-ai-xr.github.io/digital-sovereign-workplace-research/
- **Paper list**: [docs/paper_list.md](docs/paper_list.md) (auto-generated, grouped by taxonomy)

> 📚 **Digital sovereign workplace research corpus:** evidence base for sovereign,
> open, and interoperable digital workplaces. Part of the family of consistent
> `*-research` corpora.

## What you get

| Capability | How |
|------------|-----|
| 📄 **Curated corpus** | `papers.yaml` is the source of truth — one structured entry per paper |
| ✅ **Auto-validation** | `scripts/validate_papers.py` checks schema, duplicates, URL normalization, LaTeX artifacts |
| 🧾 **Auto-generated paper list** | `scripts/generate_readme.py` renders `docs/paper_list.md` grouped by your taxonomy |
| 📊 **Statistics & trends** | `scripts/standard_stats.py` → `statistics.json` (momentum, gaps, bursts, venues, authors) |
| 🔍 **Literature review report** | `scripts/analysis/generate_reports.py` → `docs/research/literature_review.md` + `docs/research/trends.md` |
| 🧭 **Topic planning** | `tools/topic_planner.py`, `tools/trend_scanner.py`, `tools/landscape_analyzer.py`, `tools/brief_generator.py` |
| 🔎 **New paper discovery** | `scripts/fetch/fetch_new_papers.py` (arXiv), `fetch_other_sources.py` (dblp/crossref/europepmc), `fetch_openalex_bulk.py` |
| 🐙 **GitHub repos discovery** | `scripts/fetch/fetch_github_repos.py` (optional, config-driven via `github_queries` in taxonomy.yaml) |
| 🦊 **GitLab projects discovery** | `scripts/fetch/fetch_gitlab_repos.py` (optional, config-driven via `gitlab_queries` in taxonomy.yaml) |
| 🏠 **Codeberg repos discovery** | `scripts/fetch/fetch_codeberg_repos.py` (optional, config-driven via `codeberg_queries` in taxonomy.yaml) |
| 📰 **News / intelligence digest** | `run_pipeline.py` — RSS/Atom + arXiv + GitHub releases + catalogs (e.g. CISA KEV) → scored, de-duplicated daily digest (`data/latest.md`/`.html`/`.json`) |
| 🖥️ **GitHub Pages site** | `docs/index.html` — searchable, filterable paper browser |
| 🤖 **Agentic workflow** | `AGENTS.md` + `config/taxonomy.yaml` make this repo agent-friendly by design |

## 🎯 Overview

This repository is the evidence base for the **digital sovereign workplace**
research program: a corpus of papers on sovereign, open, and interoperable
digital workplaces (collaboration suites, identity & access, data sovereignty,
public-sector and SME adoption), analyzed with the taxonomy → momentum → burst
→ gap pipeline shared by the `*-research` corpus family.

**Research target:** the definitive, corpus-grounded guides on
(1) **designing and operating** sovereign digital workplaces and
(2) **adopting** them in public-sector and SME contexts.

### Research Scope

| Metric | Value |
|--------|-------|
| **Papers Analyzed** | 3,648 |
| **Categories** | 20 (19 with papers) |
| **Research Aspects** | 8 |

## 📖 How it works

```
config/taxonomy.yaml ──► papers.yaml ──► validate_papers.py
                          │   ▲              │
                          ▼   └── fetch_* ───┘
                   generate_readme.py ──► docs/paper_list.md (auto)
                          │
                          ▼
                  standard_stats.py ──► statistics.json, docs/papers.json,
                                        README.md corpus statistics (auto)
                          │
                          ▼
              analysis/generate_reports.py ──► docs/research/literature_review.md, docs/research/trends.md
```

The generated README section (corpus statistics) and the paper list document are
**marker-delimited** (`<!-- BEGIN … -->` … `<!-- END … -->`) and are owned by
the pipeline: `generate_readme.py` regenerates `docs/paper_list.md`
and `standard_stats.py` regenerates the corpus-statistics section on every run. Everything else in the README is user-owned prose
and is left untouched. The paper list now lives in `docs/paper_list.md`; the README only links to it.

- **Never edit the generated README sections by hand** — run the pipeline.
- The **taxonomy lives in one place** (`config/taxonomy.yaml`); every script reads it via `scripts/research_config.py`, which now validates the config up front so mistakes fail loudly.
- **CI (validate.yml)** runs on every push/PR and weekly to discover new papers. The `validate` job re-checks that all generated outputs are fresh (README, statistics, reports), and a `test` job runs the pytest suite.

## 🧪 Local pipeline (all in one)

```bash
make all          # validate → check freshness → generate → test
# …or run the raw steps:
python3 scripts/validate_papers.py && \
python3 scripts/generate_readme.py && \
python3 scripts/standard_stats.py && \
python3 scripts/analysis/generate_reports.py

# Freshness checks (non-destructive; exit 1 if stale) — used by CI
python3 scripts/generate_readme.py --check
python3 scripts/standard_stats.py --check
python3 scripts/analysis/generate_reports.py --check

# Unit tests
python3 -m pytest
```

## 📰 News / Intelligence Digest (`run_pipeline.py`)

A complementary pipeline that ingests **RSS/Atom feeds**, **arXiv queries**,
**GitHub release feeds**, and **structured catalogs** (e.g. CISA KEV), then
classifies + scores each item, de-duplicates against a seen-history, and renders
a daily digest (`data/latest.md`, `data/latest.html`, `data/raw.json`).

```bash
python3 run_pipeline.py --dry-run   # ingest + score only (no writes)
python3 run_pipeline.py              # full run → writes digest + marks seen
python3 run_pipeline.py --top 30     # smaller digest
```

Sources, weights and keyword classification live in `config/sources.yml`.

### Anti-saturation controls

Without guards, static catalogs (CISA KEV's 1,600+ entry list) and full-archive
feeds (Snyk's 1,600+ post history) recycle old items every run, and one
high-volume feed (e.g. a project blog) can crowd out everything else. Three
config knobs in `config/sources.yml` prevent this:

| Knob | Effect |
|------|--------|
| `recent_days` (per source) / `default_recent_days` | Drop items published/added older than N days. Applied to RSS + catalog sources; **opt in only on archive/catalog feeds** — normal blogs already return recent items, so leave the default at `0` to avoid starving low-frequency, high-signal feeds. |
| `max_items` (per source) | Hard cap on raw items kept from one source (e.g. 15 for an archive feed). |
| `max_source_share` (global) | Hard ceiling on how many digest slots a single source may occupy (default `0.40` → no source takes >40% of the digest). |

> Why `default_recent_days: 0`? Only archive/catalog feeds recycle. A blanket
> window would silently drop infrequent but high-signal feeds (e.g. Project
> Zero, which posts monthly). Set `recent_days` explicitly on the feeds that
> need it.

## 🔎 Discovery & utility scripts

Beyond the core pipeline, several scripts remain available for manual / scheduled use:

| Script | What it does |
|---|---|
| `scripts/fetch/fetch_new_papers.py` | arXiv discovery; `--create-pr` opens a weekly PR (used by CI) |
| `scripts/fetch/fetch_openalex_bulk.py` | OpenAlex bulk discovery per category (`--months`, `--local`) |
| `scripts/fetch/fetch_other_sources.py` | dblp / crossref / Europe PMC / Semantic Scholar discovery |
| `scripts/fetch/fetch_metadata.py` | backfill authors/abstracts/venues for existing arXiv papers |
| `scripts/fetch/saturate_papers.py` | expand queries & loop arXiv until corpus saturates |
| `scripts/fetch/fetch_github_repos.py` / `fetch_gitlab_repos.py` / `fetch_codeberg_repos.py` | discover topic-relevant code repos → `repos.yaml` |
| `scripts/fetch/search_arxiv_html.py` / `search_arxiv_offline.py` | alternate/ad-hoc arXiv search helpers |
| `scripts/export_bibtex.py` | write `paper/references.bib` from `papers.yaml` |
| `scripts/visualize_statistics.py` | visualise `statistics.json` |

The repo-discovery fetchers share rate-limit/backoff + relevance logic in `scripts/fetch/repos_common.py`.

## 🤖 Agentic workflow (AGENTS.md)

This repo is designed to be driven by coding agents (OpenCode, Claude Code, …):

- **Spec-style guardrails** in `AGENTS.md` — agents know the pipeline, never edit README, always re-validate.
- **One config file** to change → one re-run to verify (low context cost for agents).
- **Auto-validation** gives agents an objective pass/fail signal.
- **Weekly discovery** keeps the corpus fresh without human babysitting.

<!-- BEGIN CORPUS STATISTICS -->

## 📊 Corpus Statistics

**5486 papers** across **20 categories**.  
Sources: **arXiv** 1408 (26%).  

### Top categories

| Category | Papers | Recent | |
|----------|--------|--------|-|
| employee-wellbeing | **548** | 428 | ████████████ |
| ai-llm | **493** | 429 | ███████████░ |
| adoption-change | **438** | 330 | ██████████░░ |
| open-source | **433** | 245 | █████████░░░ |
| evaluation | **402** | 272 | █████████░░░ |
| survey | **389** | 306 | █████████░░░ |
| method | **372** | 271 | ████████░░░░ |
| hybrid-work | **371** | 239 | ████████░░░░ |
| public-sector | **319** | 223 | ███████░░░░░ |
| interoperability | **310** | 175 | ███████░░░░░ |
| tooling | **306** | 228 | ███████░░░░░ |
| digital-transformation | **253** | 177 | ██████░░░░░░ |
| collaboration | **246** | 145 | █████░░░░░░░ |
| federated-privacy | **228** | 180 | █████░░░░░░░ |
| identity-access | **151** | 84 | ███░░░░░░░░░ |
| data-sovereignty | **95** | 65 | ██░░░░░░░░░░ |
| security-compliance | **53** | 26 | █░░░░░░░░░░░ |
| sme-adoption | **40** | 19 | █░░░░░░░░░░░ |
| digital-workplace | **38** | 12 | █░░░░░░░░░░░ |
| architecture | **1** | 1 | █░░░░░░░░░░░ |

### By year

| Year | Papers | |
|------|--------|-|
| 2003 | 1 | █░░░░░░░░░░░ |
| 2005 | 1 | █░░░░░░░░░░░ |
| 2007 | 2 | █░░░░░░░░░░░ |
| 2010 | 1 | █░░░░░░░░░░░ |
| 2011 | 1 | █░░░░░░░░░░░ |
| 2013 | 2 | █░░░░░░░░░░░ |
| 2014 | 1 | █░░░░░░░░░░░ |
| 2016 | 3 | █░░░░░░░░░░░ |
| 2017 | 8 | █░░░░░░░░░░░ |
| 2018 | 4 | █░░░░░░░░░░░ |
| 2019 | 2 | █░░░░░░░░░░░ |
| 2020 | 7 | █░░░░░░░░░░░ |
| 2021 | 3 | █░░░░░░░░░░░ |
| 2022 | 11 | █░░░░░░░░░░░ |
| 2023 | 50 | █░░░░░░░░░░░ |
| 2024 | 433 | █░░░░░░░░░░░ |
| 2025 | 1101 | ███░░░░░░░░░ |
| 2026 | 3855 | ████████████ |

### Momentum (hottest categories)

| Category | Total | Rate | Recent | Score |
|----------|-------|------|--------|-------|
| Ai Llm | 493 | 35.8/mo | 87% | 740 |
| Employee Wellbeing | 548 | 35.7/mo | 78% | 534 |
| Data Sovereignty | 95 | 5.4/mo | 68% | 510 |
| Survey | 389 | 25.5/mo | 79% | 472 |
| Tooling | 306 | 19.0/mo | 74% | 460 |
| Federated Privacy | 228 | 15.0/mo | 79% | 440 |
| Adoption Change | 438 | 27.5/mo | 75% | 427 |
| Method | 372 | 22.6/mo | 73% | 424 |
| Digital Transformation | 253 | 14.8/mo | 70% | 355 |
| Evaluation | 402 | 22.7/mo | 68% | 263 |
| Public Sector | 319 | 18.6/mo | 70% | 249 |
| Hybrid Work | 371 | 19.9/mo | 64% | 221 |
| Open Source | 433 | 20.4/mo | 57% | 214 |
| Identity Access | 151 | 7.0/mo | 56% | 142 |
| Interoperability | 310 | 14.6/mo | 56% | 133 |
| Digital Workplace | 38 | 1.0/mo | 32% | 132 |
| Collaboration | 246 | 12.1/mo | 59% | 126 |
| Architecture | 1 | 0.1/mo | 100% | 100 |
| Sme Adoption | 40 | 1.6/mo | 48% | 94 |
| Security Compliance | 53 | 2.2/mo | 49% | 94 |

### Trending keywords

| Keyword | Papers | Burst |
|---------|--------|-------|
| self-hosted | 8 | 1.26 |
| retrieval augmented | 19 | 1.23 |
| occupational health | 104 | 1.19 |
| psychological safety | 157 | 1.18 |
| education | 624 | 1.13 |
| federation | 27 | 1.13 |
| autonomous agent | 87 | 1.12 |
| language model | 407 | 1.1 |

### Top venues

| Venue | Papers |
|-------|--------|
| Zenodo (CERN European Organization for Nuclear Research) | 326 |
| Routledge eBooks | 67 |
| SSRN Electronic Journal | 51 |
| Academy of Management Proceedings | 48 |
| IGI Global eBooks | 46 |
| Iterative International Publishers eBooks | 32 |
| Frontiers in Psychology | 30 |
| Open Science Framework | 28 |
| Springer eBooks | 27 |
| Advances in computational intelligence and robotics book series | 24 |

### Research gaps (thinnest cells)

| Cell | Papers |
|------|--------|
| `public-sector/development` | 1 |
| `sme-adoption/evaluation` | 1 |
| `evaluation/survey` | 1 |
| `method/systems` | 1 |
| `security-compliance/method` | 1 |

*Generated 2027-01 by `scripts/standard_stats.py`.*

<!-- END CORPUS STATISTICS -->

## 📖 Citation

If you use this corpus, please cite:

```bibtex
@misc{digital-sovereign-workplace-research,
  author = {Weiß, Tobias},
  title = {Digital Sovereign Workplace — Data-Driven Agentic Literature Review},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/tobias-weiss-ai-xr/digital-sovereign-workplace-research}
}
```

## 📄 License

MIT — see [LICENSE](LICENSE).
