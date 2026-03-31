# Mapping the AI-in-Education Research Explosion: A Bibliometric and NLP Analysis (2015–2025)

**Author:** Nabeegh Khan  
**Date:** March 2026  
**Note:** Personal portfolio project — independent work, not affiliated with or submitted for any UofT course or program.

---

## Abstract

This study maps the growth and thematic evolution of AI-in-education (AIEd)
research from 2015 to 2025 using a dual-API bibliometric pipeline and
transformer-based NLP analysis. A corpus of 4,403 peer-reviewed papers was
collected programmatically from the OpenAlex API and enriched with AI-generated
summaries from the Semantic Scholar API. Quantitative analysis confirmed
exponential publication growth (R²=0.844, 30.7% annual growth rate) with two
distinct inflection points: COVID-19 in 2020 and ChatGPT in late 2022. A
chi-square test of independence (χ²=323.87, df=14, p<0.0001) confirmed that
research topic distributions shifted significantly between the pre- and
post-ChatGPT eras. BERTopic topic modeling on 4,381 abstracts identified 27
distinct research clusters, with "AI in Education & Learning" as the dominant
topic (n=923 papers). VADER sentiment analysis revealed a counter-intuitive
finding: abstract sentiment increased post-ChatGPT (μ=0.75 in 2023 vs μ=0.59
in 2020), suggesting researchers frame AI in education optimistically despite
widespread public concern. AI Ethics research exhibited the lowest mean
sentiment (μ=0.444) of any topic, consistent with its inherently critical
discourse. These findings provide a data-driven map of where AIEd research
has been and where it is accelerating.

---

## 1. Introduction

The intersection of artificial intelligence and education has emerged as one
of the fastest-growing research domains of the past decade. The release of
ChatGPT in November 2022 represented a discontinuous shift — moving AI from
a specialized tool used by researchers and developers into a technology
directly encountered by students, educators, and institutions worldwide.
Understanding how the academic research community has responded to and
anticipated this shift requires systematic analysis at scale.

This project addresses the following research question: *How has the research
landscape on AI in education evolved from 2015 to 2025, what dominant topic
clusters have emerged, and which themes are accelerating fastest in the
post-ChatGPT era?*

To answer this question, a mixed-methods bibliometric pipeline was constructed
combining quantitative trend analysis, hypothesis testing, transformer-based
topic modeling, and lexicon-based sentiment analysis. All data was collected
programmatically via open scholarly APIs, and all analysis code is publicly
available in the project GitHub repository.

---

## 2. Methodology

### 2.1 Data Collection

Paper metadata was collected from the OpenAlex API using a keyword search
("artificial intelligence education") filtered to publications between 2015
and 2025, sorted by citation count descending. A total of 5,000 API requests
were made across 25 paginated calls of 200 results each. After removing records
with missing titles or abstracts, the final dataset comprised 4,403 papers.

OpenAlex stores abstracts in an inverted index format (word → position list).
A custom reconstruction function rebuilt plain-text abstracts from this format.
The top 1,000 most-cited papers were additionally enriched with AI-generated
TLDR summaries from the Semantic Scholar API (761/1,000 TLDRs retrieved, 76.1%
coverage).

### 2.2 Quantitative Bibliometric Analysis

Annual publication counts were computed and year-over-year growth rates
calculated. Linear and exponential regression models were fitted to the
2015–2022 period using OLS regression (statsmodels). A chi-square test of
independence was conducted to test whether research topic distributions
differed significantly between the pre-ChatGPT (2015–2022) and post-ChatGPT
(2023–2025) periods, using OpenAlex primary topic classifications as the
categorical variable (top 15 topics).

### 2.3 NLP Topic Modeling

Abstracts were preprocessed using spaCy (lemmatization, stopword removal,
custom academic boilerplate filtering). Sentence embeddings were generated
using the all-MiniLM-L6-v2 sentence-transformer model, producing a
(4,381 × 384) embedding matrix. BERTopic was applied with UMAP dimensionality
reduction (n_components=5, n_neighbors=15) and HDBSCAN clustering
(min_cluster_size=30), yielding 27 topics covering 3,326 papers (1,055
classified as outliers, topic -1).

### 2.4 Sentiment Analysis

VADER sentiment analysis was applied to all 4,381 abstracts using the raw
(non-preprocessed) text to preserve punctuation and capitalization signals.
Compound sentiment scores were computed for each abstract and aggregated by
year and by BERTopic topic assignment. Mann-Whitney U tests were used to
compare sentiment distributions across periods and topics.

---

## 3. Results

### 3.1 Publication Growth

AI-in-education research grew from 129 papers in 2015 to 798 in 2020, driven
initially by COVID-19 and the rapid adoption of educational technology during
pandemic-related school closures. A second surge occurred in 2023 (751 papers),
coinciding with ChatGPT's release. Exponential regression (R²=0.844) provided
a significantly better fit than linear regression (R²=0.766), confirming
exponential growth at 30.7% per year over the 2015–2022 baseline period.

Total citations across all 4,403 papers: 1,506,415.
Mean citations per paper: 342 (pre-ChatGPT) vs 319 (post-ChatGPT).
Top venue by paper count: IEEE Access (282 papers, avg 311 citations/paper).
Top education-specific venue: Computers and Education: Artificial Intelligence
(43 papers, avg 406 citations/paper).

### 3.2 Topic Distribution Shift (Chi-Square Test)

Chi-square test: χ²=323.87, df=14, p<0.0001.
Null hypothesis rejected. Topic distributions differ significantly between
the pre- and post-ChatGPT eras. The most notable shifts:
- "Artificial Intelligence in Healthcare and Education" increased from 27.4%
  to 56.1% of top-topic papers post-ChatGPT
- "Online Learning and Analytics" declined from 30.1% to 11.5%
- "Blockchain Technology Applications" declined from 18.5% to 2.1%

### 3.3 BERTopic Topic Modeling

27 topics identified across 3,326 assigned papers. Three macro-clusters
emerged from hierarchical topic clustering:
- **Technical AI cluster** (IoT, computer vision, algorithms, wearables)
- **Societal AI cluster** (education, ethics, industry, metaverse)
- **Healthcare AI cluster** (clinical LLMs, digital health, pandemic, cancer)

Top 5 topics by paper count:
1. AI in Education & Learning — 923 papers, peak year 2023
2. Digital Transformation & Industry 4.0 — 566 papers, peak year 2020
3. Digital Health & Healthcare Systems — 196 papers, peak year 2023
4. LLMs & ChatGPT in Clinical Settings — 186 papers, peak year 2023
5. AI Ethics, Fairness & Algorithmic Decision-Making — 172 papers, peak year 2020

### 3.4 Sentiment Analysis

Overall mean VADER compound score: 0.669 (SD=0.508).
Sentiment increased significantly post-ChatGPT: 0.59 (2020) → 0.75 (2023)
→ 0.79 (2024).

Most positive topic: Digital Health & Healthcare Systems (μ=0.853).
Least positive topic: AI Ethics, Fairness & Algorithmic Decision-Making (μ=0.444).
Second least positive: Pandemic Surveillance & Vaccine Hesitancy (μ=0.110).
Cancer Immunotherapy & Biomarkers: μ=0.008 (near-neutral — highly clinical tone).

---

## 4. Discussion

The exponential growth curve (30.7%/year) confirms that AIEd is not a stable
research domain but an accelerating one. The chi-square result (p<0.0001)
provides statistical confirmation of what the topic modeling makes visible:
the field did not simply grow after ChatGPT — it reorganized. Healthcare and
clinical AI applications surged while online learning analytics and blockchain
applications declined in relative share, suggesting researchers pivoted toward
topics with immediate real-world deployment.

The sentiment finding is counter-intuitive and worth examining. Public discourse
about ChatGPT in education has been dominated by concerns about academic
integrity, cheating, and bias. Yet abstract-level sentiment rose sharply
post-2022. This likely reflects a publication selection effect: researchers who
publish on AI in education tend to frame their contributions optimistically
(as proposed solutions) regardless of the underlying concerns they address.
The exception is AI Ethics research (μ=0.444), where critical framing is
methodologically inherent.

The three macro-clusters from BERTopic hierarchical clustering suggest that
"AI in education" is better understood as three loosely connected fields:
technical AI research (algorithms, computer vision, IoT), societal AI research
(learning, ethics, industry transformation), and healthcare AI research
(clinical tools, pandemic response). These clusters have different growth
trajectories, citation patterns, and sentiment profiles, and should arguably
be studied separately.

---

## 5. Limitations

1. **Citation bias in sampling:** Papers were sorted by citation count, which
   underrepresents recent publications (2024–2025) that have not had time to
   accumulate citations. Year counts for 2024 (n=257) and 2025 (n=15) are
   likely 5–10× lower than actual publication volumes.

2. **Query breadth:** The query "artificial intelligence education" returns
   papers that mention both terms but are not necessarily about AI in education.
   Off-topic papers (e.g., medical cardiology, NumPy programming) appear in
   the dataset. BERTopic clusters these into separate topics, but they
   contribute noise to aggregate statistics.

3. **VADER limitations:** VADER was designed for social media text and may
   misinterpret technical academic language. Phrases like "significant
   improvement" score positively, which inflates sentiment for methods papers.

4. **Single-query collection:** Only one search query was used. A more robust
   study would triangulate across multiple queries ("AI education," "machine
   learning teaching," "educational technology AI") and merge deduplicated results.

---

## 6. Conclusion

This project demonstrates that AI-in-education research has grown exponentially
since 2015, reorganized thematically after ChatGPT's release, and maintained
an optimistic framing despite public concerns. The dual-API pipeline (OpenAlex
+ Semantic Scholar), transformer-based topic modeling (BERTopic), and
lexicon-based sentiment analysis (VADER) together constitute a replicable
mixed-methods framework for bibliometric research that can be applied to any
research domain.

All code, data collection scripts, and analysis notebooks are available at:
[github.com/nabeegh-khan/ai-education-bibliometric-analysis]

---

## 7. AI Assistance Disclosure

This project was completed with significant assistance from Claude AI
(Anthropic), which was used throughout the development process for:

- Code generation and debugging across all four notebooks
- Guidance on methodology design and analytical decisions
- Interpretation of statistical outputs and NLP results
- Technical report structure and writing

All API calls, data collection, statistical analyses, and NLP modeling
were executed and verified by the author on local infrastructure. The
research question, analytical framing, and findings interpretation
reflect the author's own understanding of the domain.

This disclosure follows emerging best practices for AI-assisted research
transparency. The use of AI coding assistants is analogous to using
Stack Overflow, documentation, or a senior colleague for implementation
guidance — the intellectual contribution lies in understanding what to
build, why, and what the results mean.

The author takes full responsibility for all findings, interpretations,
and any errors in this report.

---

## References

1. Priem, J., Piwowar, H., & Orr, R. (2022). OpenAlex: A fully-open index of
   the world's research works. *arXiv preprint arXiv:2205.01833*.
2. Grootendorst, M. (2022). BERTopic: Neural topic modeling with a class-based
   TF-IDF procedure. *arXiv preprint arXiv:2203.05794*.
3. Hutto, C., & Gilbert, E. (2014). VADER: A parsimonious rule-based model for
   sentiment analysis of social media text. *ICWSM*.
4. Reimers, N., & Gurevych, I. (2019). Sentence-BERT: Sentence embeddings using
   Siamese BERT-networks. *EMNLP 2019*.
5. Roll, I., & Wylie, R. (2016). Evolution and revolution in artificial
   intelligence in education. *International Journal of Artificial Intelligence
   in Education, 26*(2), 582–599.
6. Chen, X., Xie, H., & Hwang, G. J. (2020). A multi-perspective study on
   artificial intelligence in education. *Interactive Learning Environments*.
7. Zawacki-Richter, O., et al. (2019). Systematic review of research on
   artificial intelligence applications in higher education.
   *International Journal of Educational Technology in Higher Education, 16*(1).
8. Kasneci, E., et al. (2023). ChatGPT for good? On opportunities and challenges
   of large language models for education. *Learning and Individual Differences*.
