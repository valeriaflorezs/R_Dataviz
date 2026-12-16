# Data Visualization Assignments in R

**English** · [Español](README.es.md)

Data wrangling and visualization exercises in R, published as a Bookdown book for the Data Visualization course at Universidad del Norte.

## Contents

| Exercise | Dataset | What it covers |
|---|---|---|
| 1 | Wildfires (`StudyArea.csv`) | Filter Idaho fires, select and rename columns, group by cause and year, sum burned acres and plot the totals |
| 2 | Olympic athletes (`athlete_events.csv`) | 2016 medals in the top five sports: medal counts, age distribution of medalists, top national teams per sport and average weight by sport and sex |
| 3 | US state population (`us_state_population.tsv`) | Tidy-data operations: gather, spread, separate and unite |
| 4 | Wildfires (`StudyArea.csv`) | In-class exercise: histogram of burned acres with `ggplot()` (bin width 500), showing strong right skew |

## Tech stack

R · Bookdown · readr · dplyr · tidyverse · ggplot2 · plotly · reactable

## Getting started

Open the project in RStudio and run `bookdown::render_book("index.Rmd")`. The book is written to `docs/` (ready for GitHub Pages).

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López
