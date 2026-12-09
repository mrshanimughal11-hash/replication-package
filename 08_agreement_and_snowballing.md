# Agreement checks and snowballing

## Snowballing

- **Start set size (papers that passed full text):** 14 (snowballing run from 3 of them)
- **Number of rounds:** 1
- **Added by backward snowballing:** 2 (10 papers checked)
- **Added by forward snowballing:** 0 (3 papers checked)

## Screening agreement (Cohen's kappa)

| | Reviewer B includes | Reviewer B excludes |
|---|---|---|
| Reviewer A includes | a = 2 | b = 2 |
| Reviewer A excludes | c = 0 | d = 26 |

| Calculation | Answer |
|---|---|
| N = a + b + c + d | 30 |
| Observed agreement  Po = (a + d) / N | 28 / 30 = 0.933 |
| Chance agreement  Pe = [ (a+b)(a+c) + (c+d)(b+d) ] / N squared | [(4)(2) + (26)(28)] / 900 = 736 / 900 = 0.818 |
| Kappa = (Po - Pe) / (1 - Pe) | (0.933 - 0.818) / (1 - 0.818) = 0.634 |
| Band (see Quick reference) | Substantial (0.61 to 0.80) |

## Classification agreement

- **Can a paper fall in more than one category in a facet? (yes or no, which facets):** No for research type; no for role of the human; no for topic (each paper has one main theme)
- **Papers a second reviewer classified independently:** 6 (second reviewer: a separate that did not see the first classification)
- **Classifications that differed:** 4 of 18 category choices (3 papers)
- **How the differences were resolved:** Returned to the abstracts and chose the category that fits the main contribution; 2 categories changed

## Data extraction

- **Data extracted from each paper (list the fields):** Problem addressed; what the paper proposes or studies; method; main result; theme (Part A)
- **Who extracted the data:** From abstracts; the author has not yet checked them against the full texts
- **Where it was recorded (spreadsheet, form, tool):** A table in a Word document (Part A table of the Background assignment)
