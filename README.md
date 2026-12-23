# AI Word Cloud

An animated word cloud of the AI terms that appear in the most AI news articles published 20 November - 20 December 2026 (75 articles: 36 TechCrunch, 23 VentureBeat, 9 MIT Technology Review, 7 from Forklog and Martin Fowler). Hover or tap a word for a plain-language definition, its article count, and two articles to read.

**Live page:** https://minervakhajuria-svg.github.io/ai-word-cloud/

## Method and limits
- Each term is counted once per article, however many times it appears.
- Variants are merged, so "token", "input tokens" and "cached tokens" all count as tokens.
- A model read each article's full text and noted which terms appear, so counts are approximate.
- Sources are TechCrunch, VentureBeat, MIT Technology Review, Forklog and Martin Fowler's site. Sponsored pieces and finance stories are left out.
- Articles are a sample, not every story. VentureBeat's older articles are hard to list, and Forklog is only covered from 3 December. Interesting Engineering and AI Chief had no in-window article that was read, so neither is counted.
- Last refreshed 23 December 2026.
- Definitions were written for this page and have not been editorially reviewed.

## Updating
Replace `WORDS`, `LINKS`, `TOTAL`, the date range and the source note in `index.html`. Keep `WORDS` sorted from highest count to lowest.
