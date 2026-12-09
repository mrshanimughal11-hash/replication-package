# Replication Package

**Study:** Human-in-the-loop generative AI for managing changing requirements in agile software development: a systematic mapping study
**Author:** M. Zeeshan Arif (Reg. no. 26015998-013)
**Course:** MS Software Engineering, Advanced Research Methodologies
**Searches run:** 20 to 30 October 2026

This package holds the material needed to repeat the study: the search strings, the selection criteria and numbers, the final set of papers, and the classification scheme.

## Files

| File | Content |
|---|---|
| `01_research_questions.csv` | Research questions RQ1 to RQ3 and their purposes |
| `02_search_log_and_strings.csv` | Library, date searched, exact string as run, number of results |
| `02_search_strings.txt` | The same search strings as plain text, easy to copy |
| `03_inclusion_exclusion_criteria.csv` | Inclusion criteria I1 to I5 and exclusion criteria E1 to E5 |
| `04_selection_funnel.csv` | Number of papers left at each stage (83,440 found, 251 screened, 16 final) |
| `05_classification_scheme.csv` | Facets, categories and how the scheme was built |
| `06_threats_to_validity.csv` | Threats to validity and what was done |
| `07_included_papers.csv` | The final set of 16 papers: how each was found, full reference, DOI or URL |
| `08_agreement_and_snowballing.md` | Snowballing counts, kappa calculation, classification agreement, data extraction notes |
| `09_extracted_data_per_paper.csv` | Extracted data for each of the 16 papers: problem, proposal, method, main result, theme |
| `10_themes.csv` | The four themes and which papers belong to each |

## How to repeat the study

1. Run each string in `02_search_strings.txt` in its library (IEEE Xplore, ACM Digital Library, Google Scholar, arXiv). Apply the year filter 2020 to 2026 where the library allows it.
2. Export the records you select, remove duplicates by exact title match, and screen with the criteria in `03_inclusion_exclusion_criteria.csv`.
3. Apply one round of backward and forward snowballing to the start set (see `08_agreement_and_snowballing.md`).
4. Classify each included paper with the scheme in `05_classification_scheme.csv`.

## Known limits

Search results change over time, so counts may differ if the searches are repeated later. The full list of the 251 exported records is not part of this version. Scopus was not searched (no access). Other limits are in `06_threats_to_validity.csv`.
