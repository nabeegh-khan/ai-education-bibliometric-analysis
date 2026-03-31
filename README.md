# Mapping the AI-in-Education Research Explosion (2015–2025)
### Bibliometric + NLP Analysis of 4,403 Papers via OpenAlex & Semantic Scholar APIs

**Author:** Nabeegh Khan | MEng ECE, University of Toronto  
**Note:** Personal portfolio project — independent work, not affiliated with UofT  
**Date:** March 2026

---

## Research Question

How has the research landscape on AI in education evolved from 2015 to 2025,
what dominant topic clusters have emerged, and which themes are accelerating
fastest in the post-ChatGPT era?

---

## Key Findings

| Finding | Result |
|---|---|
| Papers analyzed | 4,403 (collected via OpenAlex API) |
| Publication growth model | Exponential — R²=0.844, 30.7%/year |
| Topic shift significance | χ²=323.87, df=14, **p<0.0001** |
| Topics discovered (BERTopic) | 27 distinct research clusters |
| Largest topic | AI in Education & Learning (n=923) |
| Overall mean sentiment | 0.669 (VADER compound score) |
| Post-ChatGPT sentiment trend | Rising — 0.59 (2020) → 0.79 (2024) |
| Least positive topic | AI Ethics & Fairness (μ=0.444) |

**Counter-intuitive finding:** Abstract sentiment increased post-ChatGPT
despite widespread public concern — researchers frame AI in education
optimistically. AI Ethics is the only topic where critical framing dominates.

---

## Methodology Overview
```
OpenAlex API          Semantic Scholar API
(5,000 papers)        (761 TLDRs)
       │                      │
       └──────────┬───────────┘
                  │
            Data Cleaning
            (4,403 papers)
                  │
       ┌──────────┴───────────┐
       │                      │
Quantitative Analysis    NLP Analysis
- Publication trends     - BERTopic (27 topics)
- Chi-square test        - VADER sentiment
- OLS regression         - Topics over time
       │                      │
       └──────────┬───────────┘
                  │
         Integration Dashboard
         + Technical Report
```

---

## Project Structure
```
ai-education-bibliometric-analysis/
├── notebooks/
│   ├── 01_data_collection.ipynb        # OpenAlex + Semantic Scholar APIs
│   ├── 02_quantitative_analysis.ipynb  # Stats, chi-square, regression
│   ├── 03_nlp_analysis.ipynb           # BERTopic, VADER, topics-over-time
│   └── 04_integration_and_visualization.ipynb  # Dashboard + report
├── data/
│   ├── raw/                            # Raw API JSON responses (gitignored)
│   └── processed/                      # Cleaned CSVs and embeddings
├── output/
│   ├── figures/                        # 9 PNG figures + 2 interactive HTML
│   └── reports/                        # Technical report (markdown + PDF)
├── src/                                # Reusable utility modules
├── docs/
│   ├── data_dictionary.md
│   └── methodology_notes.md
├── requirements.txt
└── README.md
```

---

## Selected Figures

### Publication Volume by Year
![Publication Volume](output/figures/01_publication_volume_by_year.png)

### Integration Dashboard
![Integration Dashboard](output/figures/09_integration_dashboard.png)

### Topics Over Time
![Topics Over Time](output/figures/05_topics_over_time.png)

### Sentiment Analysis
![Sentiment](output/figures/06_sentiment_analysis.png)

---

## Tech Stack

| Category | Tools |
|---|---|
| Data collection | `requests`, `pyalex`, OpenAlex API, Semantic Scholar API |
| Data manipulation | `pandas`, `numpy` |
| Statistics | `scipy.stats`, `statsmodels`, `pingouin` |
| NLP | `BERTopic`, `sentence-transformers`, `spaCy`, `nltk` (VADER) |
| Visualization | `matplotlib`, `seaborn`, `plotly` |
| Environment | Python 3.12, Jupyter Notebook |

---

## How to Reproduce
```bash
# 1. Clone the repository
git clone https://github.com/nabeegh-khan/ai-education-bibliometric-analysis.git
cd ai-education-bibliometric-analysis

# 2. Create and activate virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

# 3. Install dependencies
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -c "import nltk; nltk.download('vader_lexicon')"

# 4. Run notebooks in order
# notebooks/01 → 02 → 03 → 04
```

> **Note:** Notebook 01 makes live API calls (~5 min).
> Notebook 03 generates embeddings on first run (~2 min on CPU)
> then loads from cache on subsequent runs.

---

## AI Assistance Disclosure

This project was developed with significant assistance from Claude AI
(Anthropic) for code generation, debugging, and methodology guidance.
All analyses were executed and verified by the author. See the technical
report for full disclosure details.

---