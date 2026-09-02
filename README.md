# AI in education research, 2015–2025: a bibliometric and NLP analysis

A bibliometric and NLP study of 4,403 research papers on AI in education, collected through the OpenAlex and Semantic Scholar APIs.

**TL;DR.** Publication volume on AI in education grew about 30.7% per year over 2015–2022 (exponential fit, R²=0.844), and the mix of research topics shifts significantly after ChatGPT (χ²=323.87, df=14, p<0.0001, on the 15 largest of 27 BERTopic clusters). Abstract sentiment rises over the same period; AI ethics is the one topic where critical framing dominates.

## Question

How has research on AI in education changed from 2015 to 2025, which topic clusters dominate, and which themes are accelerating fastest after ChatGPT?

## Findings

| Finding | Result |
|---|---|
| Papers analyzed | 4,403 (OpenAlex + Semantic Scholar) |
| Publication growth (2015–2022 only) | exponential, R²=0.844, ~30.7%/year |
| Post-ChatGPT topic shift | χ²=323.87, df=14, p<0.0001 (15 topics) |
| Topics (BERTopic) | 27 clusters over 4,381 abstracts |
| Papers assigned to a topic | 3,326; 1,055 (24%) left as outliers |
| Largest topic | AI in education and learning (n=923) |
| Mean abstract sentiment (VADER) | 0.669 |
| Sentiment trend | 0.59 (2020) → 0.79 (2024) |
| Least positive topic | AI ethics and fairness (μ=0.444) |

The rising sentiment is the counter-intuitive part: despite loud public concern, research abstracts frame AI in education more positively over time, and ethics is the only cluster where the framing is mostly critical. Sentiment here is a rough proxy (see Limitations).

## Approach

```
OpenAlex API            Semantic Scholar API
(4,403 papers)          (761 of 1,000 queried)
       │                       │
       └──────────┬────────────┘
             cleaning → 4,403 papers
       ┌──────────┴────────────┐
 quantitative                NLP
 - publication trends        - BERTopic (27 topics)
 - chi-square topic shift    - VADER sentiment
 - OLS growth fit            - topics over time
       └──────────┬────────────┘
          dashboard + report
```

- **Collection:** OpenAlex for the paper set, cleaned to 4,403 papers with abstracts (597 dropped for missing title/abstract or duplication). Semantic Scholar was queried for a 1,000-paper subset and returned 761 TLDRs, so TLDR coverage is 17% of the corpus, not all of it.
- **Quantitative:** exponential growth fit on yearly volume for 2015–2022. The window stops at 2022 deliberately: volume is not monotonic (798 papers in 2020, then 651 and 569), and 2024–2025 are incomplete in the index, so extending the fit through the post-ChatGPT years would be fitting indexing lag. A chi-square test on topic proportions before vs after ChatGPT, run on the 15 largest topics (df=14).
- **NLP:** BERTopic (sentence-transformer embeddings + HDBSCAN) over 4,381 abstracts, yielding 27 clusters covering 3,326 papers, with 1,055 assigned to the outlier topic. VADER for abstract sentiment; topic proportions tracked over time.

## Figures

![Publication volume by year](output/figures/01_publication_volume_by_year.png)
*Yearly publication volume with the exponential fit.*

![Topics over time](output/figures/05_topics_over_time.png)
*Topic proportions over time, before and after ChatGPT.*

![Sentiment analysis](output/figures/06_sentiment_analysis.png)
*Abstract sentiment by year and by topic.*

![Integration dashboard](output/figures/09_integration_dashboard.png)
*Combined bibliometric and NLP dashboard.*

## Reproduce

```bash
git clone https://github.com/nabeegh-khan/ai-education-bibliometric-analysis.git
cd ai-education-bibliometric-analysis
python -m venv venv && source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -c "import nltk; nltk.download('vader_lexicon')"
# run notebooks 01 → 02 → 03 → 04
```

Notebook 01 makes live API calls (~5 min); notebook 03 builds embeddings on first run (~2 min on CPU) and caches them after.

```
ai-education-bibliometric-analysis/
├── notebooks/     01 collection → 02 quantitative → 03 NLP → 04 integration
├── data/{raw (gitignored), processed}
├── output/{figures, reports}
├── src/           reusable utilities
├── docs/          data dictionary, methodology notes
├── requirements.txt
└── README.md
```

## Limitations and next steps

- **VADER on abstracts is a rough proxy.** VADER is tuned for social-media text, not formal academic writing, so read the sentiment numbers as directional, not precise. A model fine-tuned on scientific text would be more trustworthy.
- **Topics are interpretive.** BERTopic's 27 clusters and their labels depend on the embedding and clustering hyperparameters; different settings give different granularity, and I chose the labels.
- **Corpus coverage is query-dependent.** The results reflect what the OpenAlex and Semantic Scholar queries return; some relevant work is missed and some off-topic work slips in.
- **Recent years are incomplete.** The corpus holds 257 papers for 2024 and 15 for 2025, against 798 for 2020. Indexing lag, not a collapse in output. The growth fit stops at 2022 for this reason, and the sentiment trend endpoint (0.79 in 2024) rests on those 257 papers.

- **A quarter of the corpus has no topic.** BERTopic left 1,055 of 4,381 abstracts in the outlier cluster. Those papers are excluded from the topic-shift test, so the chi-square describes the papers that clustered cleanly, not the whole corpus. Tuning HDBSCAN's minimum cluster size or reassigning outliers to nearest topics would change the result.
- **Association, not causation.** The post-ChatGPT topic shift is a temporal association; this doesn't establish ChatGPT as the cause.

## References

- Priem, Piwowar, Orr. "OpenAlex: A fully-open index of scholarly works." 2022.
- Grootendorst. "BERTopic: Neural topic modeling with a class-based TF-IDF procedure." 2022.
- Hutto, Gilbert. "VADER: A Parsimonious Rule-Based Model for Sentiment Analysis of Social Media Text." 2014.

## Authorship and tooling

I scoped the questions, designed the collection and analysis, ran the pipeline, and interpreted the results. I used Claude (Anthropic) as a coding assistant for implementation and debugging; I reviewed, tested, and modified the code and verified every analysis against the data. The research decisions, analysis, and conclusions are my own.
