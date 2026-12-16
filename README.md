# Operations Delay Analysis: News Portal

## Overview
This project examines why articles at a regional Gujarati news portal miss their deadlines. As real operational records were unavailable, a dataset of 10,000 article records was generated with realistic patterns and deliberate data quality issues (missing values, duplicates). The data was then cleaned and explored to identify the sources of delay.

## Key Finding
About 57% of articles were published after their deadline. Most of this delay is attributable to a single factor: revision cycles.

## Findings

**Assignment time has no meaningful effect.** Hour of day, day of week and month showed similar delay levels, so shift timing is not a contributing factor.

**Revisions are the primary driver.** Articles with no revisions were rarely late (1%). The late rate rose to 15% with one revision, 71% with two, and nearly 100% with three or more. Each revision adds roughly 3 hours.

**Sensitive categories are slower.** Crime, Politics and Stock Market articles were late about 75% of the time, compared with about 27% for Sports and Weather. These categories likely require more review, which results in more revisions.

**Reporter performance varies.** Reporters 04, 06 and 11 averaged 4 to 5.5 hours past deadline, while the fastest reporters were close to on time.

## Recommendations
1. Investigate why Crime, Politics and Stock Market articles require more revisions. Clearer briefs or earlier editorial involvement may help.
2. Set a target of no more than one revision per article, as two or more almost guarantees a missed deadline.
3. Provide support to reporters with consistently longer delays.

## Limitations
The dataset is simulated, so the observed patterns reflect the rules used to generate it. The analysis demonstrates the method: data cleaning, hypothesis formation and testing. The same checks should be repeated on real records before any operational decisions are made.

## Tools
Python, pandas, NumPy, Matplotlib, Google Colab
