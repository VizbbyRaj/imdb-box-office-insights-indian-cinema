# IMDb Box Office Insights (Indian Cinema)

> **Power BI** · Media & Entertainment · Built for Film & media analysts

[![Open live report](https://img.shields.io/badge/Power%20BI-Open%20live%20report-F2C811?logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiYTM3YTMwNTYtOGQxNC00NDE2LWFmMjktZGY2MDhlZjE1OGNkIiwidCI6Ijk4Y2FlMGI0LThiM2ItNGYzYS04M2NlLTg2ZDUzY2MxN2ZlZiJ9) [![Portfolio](https://img.shields.io/badge/Portfolio-VizByRaj-0A66C2)](https://vizbyraj.netlify.app/#imdb-box-office-insights-indian-cinema)

![IMDb Box Office Insights (Indian Cinema)](https://vizbyraj.netlify.app/img/thumbs/knex-53.jpg)

## About

Explores 604 Indian films: budgets, first-day and worldwide collections, ratings, runtime, industries, languages, OTT platforms and actor hit ratios — with a movie search box and top-film call-outs (e.g. Dangal, RRR, 12th Fail).

## What it answers

- Which industries and languages earn the most?
- Do bigger budgets or higher IMDb ratings mean bigger box office?
- Which low-budget films returned the highest ROI?

## Report pages

### 1. Home

Six headline KPIs with the top film for each (budget, first-day collection, total collection, rating, runtime) and a movie search box.

| KPI | Value |
|---|---|
| Total Films | 604 |
| Total Collection | 80K |
| Avg Rating | 6.44 |
| Avg Runtime (m) | 149.83 |

**Visuals**

- KPI + top film — *Card*
- Search movie — *Text search slicer*

### 2. Industry & Releases

Industry share of collections, releases vs worldwide collections by year, top 10 films and a worldwide vs first-day collection scatter.

**Visuals**

- Performance of Film Industries by Collection — *Donut chart*
- Film Releases Vs Worldwide Collections Annually — *Line and clustered column chart*
- Top 10 Films by Worldwide Collection — *Table visual*
- Worldwide Vs 1st Day Collection — *Scatter chart*

### 3. Budgets & Genres

Budgets vs worldwide collections by film and genre performance by average rating.

**Visuals**

- Budgets vs Worldwide Collections by Films — *Stacked bar chart*
- Genre Performance Based on Average Ratings — *Table visual*

### 4. Languages, OTT & Actors

Box office by language over the decade, OTT popularity, actor success and runtime vs rating.

**Visuals**

- Box Office Performance by Language in The Past Decade — *Ribbon chart*
- OTT Popularity by Total No. of Films Released — *Clustered bar chart*
- Actor/Actress Success: Avg Rating & Hit Ratio — *Table visual*
- Film Runtime vs. Audience Ratings — *Scatter chart*

### 5. Overseas & ROI

Overseas leaders, high-ROI low-budget films, IMDb rating vs box office and industry comparison.

**Visuals**

- Box Office Leaders by Overseas Collections — *Clustered bar chart*
- High-ROI Films with Low Budgets — *Table visual*
- IMDb Ratings vs. Box Office Performance — *Scatter chart*
- Film Industry Performance Comparison — *Clustered column chart*

## Built with

- Power BI Desktop & Power BI Service (publish to web)
- DAX measures and Power Query (M)
- Star-schema data modelling

**Tags:** `Movies` `Box office` `Search`

> The report file and underlying data are not included in this repository. Use the live link above to explore the interactive report.

---

**Rajeshwar Shukla** — Microsoft Certified Power BI Data Analyst (PL-300) · Microsoft Fabric BI Developer  
[Portfolio](https://vizbyraj.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/rajeshwar-shukla) · [Medium](https://medium.com/@rajeshwar_shukla) · vizbyraj@gmail.com
