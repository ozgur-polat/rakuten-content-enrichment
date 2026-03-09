# CHANGES.md — Change History

All notable changes to this project are documented in this file.

---

## [1.1.0] — 2026-03-05

### Changed
- Model updated from `gemini-3.1-pro-preview` to `gemini-2.5-flash-lite` (1,000 RPD free tier, 50x more than flash)
- Python environment upgraded from 3.9.6 to 3.13.12 via Homebrew
- Recreated venv with Python 3.13
- API key handling: switched from `getpass()` to **Colab Secrets** (`google.colab.userdata`)
- **UX and Presentation Polish**: Elevated notebook to a consultancy-grade presentation, including unified categorical field descriptors (Pacing, Mood, ICAA Ratings, CNMC Warnings, Content Types) embedded in the Prompt Design section, explicit Visualisation Methodology tables to justify the QA purpose of generated charts, an interactive `IPython.display.JSON` schema viewer, and a Q&A section on editorial score generation versus production reality.

### Fixed
- ICAA age ratings: added missing **ER** (Especially Recommended) and **X** (adults only) — now 7 ratings total
- Source URLs: ICAA now references [MovieLabs](https://www.movielabs.com/md/ratings/v2.0/html/ES_ICAA_Ratings.html), CNMC now references [blog.cnmc.es](https://blog.cnmc.es/2015/07/28/nuevos-criterios-de-calificacion-de-contenidos-audiovisuales/)
- **Rate limit handling**: added `REQUEST_DELAY=15s` between API calls (free tier allows 5 req/min), smart 429 detection with 60s wait, `MAX_RETRIES` increased from 3 to 5
- **Genre taxonomy**: grounded in [IAB Content Taxonomy 3.0/3.1](https://github.com/InteractiveAdvertisingBureau/Taxonomies) (30+ genre categories)
- **Score weights**: derived via [AHP (Analytic Hierarchy Process)](https://en.wikipedia.org/wiki/Analytic_Hierarchy_Process) — pairwise comparison produces 40/30/30 with CR=0 (perfectly consistent)
- **Removed umbrella references**: replaced Netflix Tech Blog, Gracenote, IAB landing page links with verified, specific sources

---

## [1.0.0] — 2026-03-05

### Added
- **content_enrichment.ipynb** — Main Colab-ready notebook with 12 sections, 32 cells
- **README.md** — Solution documentation with setup, technology rationale, and schema overview
- **AGENTS.md** — Agent strategy guide for scaling and extending the system
- **CHANGES.md** — This change history file
- **requirements.txt** — Python dependencies
- **.gitignore** — Git ignore rules for API keys, caches, outputs

### Prompt Design
- System prompt: Senior Content Strategist role with 16 rules
- User prompt: Per-item template with exact JSON structure
- Edge case handling: foreign films, documentaries, classics, TV series, social commentary

### Schema & Output
- Pydantic v2 schema with 17 enriched fields in 3 groups
- Content type taxonomy: FEATURE_FILM, CLASSIC_FILM, ANIMATED_FEATURE, TV_SERIES, DOCUMENTARY
- Spanish ICAA/CNMC compliance: age ratings (APTA/7/12/16/18) and 7 CNMC harm categories
- Composite Rakuten Score: `(acclaim × 0.4) + (rewatch × 0.3) + (discoverability × 0.3)`
- Dual output: JSON (nested) + CSV (flattened)
- JSON Schema export for output structure documentation

### Features
- Interactive weight explorer with ipywidgets sliders
- 6 visualisations: genre distribution, mood, themes, Rakuten rankings, before/after, content types
- Edge case analysis spotlight
- Full test suite with inline assertions

### Renamed
- `README.md` → `TASK.md` (original assignment brief, content unchanged)
