# AI-Powered Content Enrichment System
## Rakuten TV — Technical Test Solution

**Author**: Özgür | **Date**: March 2026 | **Model**: Google Gemini 2.5 Flash

---

## 🎯 Overview

This project is an AI-powered content metadata enrichment system built for Rakuten TV's catalog. It takes 15 movies/TV shows with basic metadata and uses Google's **Gemini 3.1 Pro Preview** to generate rich, structured metadata — including specific genres, mood, themes, audience targeting, Spanish ICAA-compliant content warnings, and a composite quality score.

## 🚀 Quick Start

### Option 1: Google Colab (Recommended)

1. Upload `content_enrichment.ipynb` to [Google Colab](https://colab.research.google.com)
2. Run all cells (`Runtime → Run all`)
3. When prompted, enter your [Google AI Studio API key](https://aistudio.google.com)
4. Results are saved as `enriched_output.json` and `enriched_output.csv`

### Option 2: Local Jupyter

```bash
# Clone the repository
git clone <repo-url>
cd "Technical Test"

# Install dependencies
pip install -r requirements.txt

# Launch notebook
jupyter notebook content_enrichment.ipynb
```

### Prerequisites

- Python 3.13+ (recommended) or 3.10+
- A free [Google AI Studio API key](https://aistudio.google.com) (no credit card needed)

## 📁 Repository Structure

```
├── TASK.md                     # Original assignment brief (unchanged)
├── content_sample.json         # Original input data (unchanged)
├── content_sample.csv          # Original input data (unchanged)
│
├── README.md                   # This file — solution documentation
├── content_enrichment.ipynb    # Main deliverable — Colab-ready notebook
├── requirements.txt            # Python dependencies
├── AGENTS.md                   # Agent strategy & scaling guide
├── CHANGES.md                  # Change history log
├── output_schema.json          # JSON Schema for the enriched output
├── enriched_output.json        # Generated enriched metadata (JSON)
├── enriched_output.csv         # Generated enriched metadata (CSV)
└── .gitignore                  # Git ignore rules
```

## 🏗️ Technology Choices

| Component | Choice | Rationale |
|-----------|--------|-----------|
| **Language** | Python | Industry standard for AI/ML, best LLM SDK ecosystem |
| **LLM** | Gemini 2.5 Flash | Google's capable and fast model, generous free tier (250 req/day), excellent structured JSON output |
| **Validation** | Pydantic v2 | Strict schema enforcement, auto JSON schema generation, type safety |
| **Notebook** | Jupyter / Colab | Interactive, narrative + code, shareable, presentation-ready |
| **Output** | JSON + CSV | JSON for nested structure; CSV for flat views, database import, and spreadsheets |
| **Compliance** | Spanish ICAA / CNMC | Region-specific content warnings for Rakuten TV's Spanish market |

## 📝 Prompt Design

### Architecture
- **System Prompt**: Defines the Senior Content Strategist role with 16 rules covering genre specificity, mood authenticity, theme abstraction, audience segmentation, Spanish ICAA compliance, and editorial scoring
- **User Prompt**: Per-item template feeding title, year, description, and existing genres with exact JSON structure expected

### Key Principles
1. Specific sub-genres following [Gracenote](https://www.gracenote.com/video/video-descriptors/) and [IAB Content Taxonomy](https://iabtechlab.com/standards/content-taxonomy/) conventions
2. Creative mood/theme descriptors for authentic content discovery UX
3. Spanish [CNMC 7 harm categories](https://www.epra.org) for content warnings
4. Spanish [ICAA age classification](https://www.cultura.gob.es/cultura/areas/cine/mc/catalogodecine/inicio.html) (APTA, 7, 12, 16, 18)
5. Mutually exclusive content type taxonomy (FEATURE_FILM, CLASSIC_FILM, ANIMATED_FEATURE, TV_SERIES, DOCUMENTARY)

Full prompt templates are documented inline in the notebook (Section 5).

## 📊 Output Schema

Each enriched item contains:

| Group | Fields |
|-------|--------|
| **Classification** | `content_type`, `detailed_genres`, `original_language`, `pacing` |
| **Discovery** | `mood`, `themes`, `target_audience`, `keywords`, `similar_content_suggestions`, `viewing_context` |
| **Compliance** | `spain_compliance.age_rating`, `spain_compliance.content_warnings` |
| **Scores** | `acclaim_score`, `rewatch_value`, `discoverability_score`, `rakuten_score` |

The formal JSON Schema is available in `output_schema.json`.

### Rakuten Score Formula

```
rakuten_score = (acclaim × 0.40) + (rewatch × 0.30) + (discoverability × 0.30)
```

Weights are [research-backed](https://netflixtechblog.com/) based on streaming platform priority analysis. The notebook includes interactive sliders to experiment with different weight configurations.

## 🔗 References

- [Google Gemini 2.5 Flash — Google AI](https://ai.google.dev/gemini-api/docs/models)
- [ICAA — Spanish Film Classification (MovieLabs)](https://www.movielabs.com/md/ratings/v2.0/html/ES_ICAA_Ratings.html)
- [CNMC — Content Rating Criteria (2015)](https://blog.cnmc.es/2015/07/28/nuevos-criterios-de-calificacion-de-contenidos-audiovisuales/)
- [IAB Content Taxonomy 3.0/3.1 — Genre Categories](https://github.com/InteractiveAdvertisingBureau/Taxonomies)
- [Analytic Hierarchy Process (AHP) — Weight Derivation Method](https://en.wikipedia.org/wiki/Analytic_Hierarchy_Process)
- [Gracenote — Video Metadata](https://www.gracenote.com/video)
- [Netflix Tech Blog — Recommendation Systems](https://netflixtechblog.com/)

## 📋 License

This project was created as a technical test submission.
