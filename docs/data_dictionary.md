# Data Dictionary

## papers_openalex.csv (4,403 rows)
| Column | Type | Description |
|---|---|---|
| openalex_id | string | Unique OpenAlex paper identifier URL |
| title | string | Paper title |
| abstract | string | Reconstructed from OpenAlex inverted index format |
| year | integer | Publication year (2015–2025) |
| cited_by_count | integer | Total citations as of collection date (March 2026) |
| venue | string | Journal or conference name |
| primary_topic | string | OpenAlex assigned topic classification |
| concepts | string | Semicolon-separated concept tags (confidence > 0.3) |
| is_open_access | boolean | Whether paper is open access |
| doi | string | Digital Object Identifier URL |
| tldr | string | AI-generated summary from Semantic Scholar (top 1,000 only) |

## papers_top1000_enriched.csv (1,000 rows)
Top 1,000 most-cited papers from the full dataset with TLDRs.
761 of 1,000 papers had TLDRs available on Semantic Scholar.

## Collection parameters
- Query: "artificial intelligence education"
- Year filter: 2015–2025
- Sort: cited_by_count descending
- Collection date: March 2026
- APIs used: OpenAlex, Semantic Scholar