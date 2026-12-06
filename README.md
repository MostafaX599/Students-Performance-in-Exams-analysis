# Students Performance Dashboard (Power BI)

An interactive three-page Power BI dashboard that analyzes how student exam scores in math, reading and writing vary with demographic and support factors.

## Overview
The dataset contains 1,000 students with gender, race/ethnicity, parental level of education, lunch type, test preparation status, subject scores, average score, subjects passed (score ≥ 50) and a performance level.

**Headline metrics**
| Metric | Value |
|---|---|
| Overall average score | 67.77 |
| Average math / reading / writing | 66.09 / 69.17 / 68.05 |
| Performance levels | Average 438, Good 343, Excellent 116, Needs Improvement 103 |

## Dashboard pages
1. **Executive Overview**: KPI cards, performance-level distribution, gender comparison and share, subject averages, key insights.
2. **Academic Performance**: subject scores by race/ethnicity, parental education, lunch type and test preparation, plus performance mix by test preparation.
3. **Student Insights**: math vs reading and reading vs writing scatter plots, score distribution, performance mix by race/ethnicity, and a sortable student table.

Four slicers (gender, race/ethnicity, lunch, test preparation) are synced across all pages.

## Key findings
- Math is the weakest subject (66.09) compared with reading (69.17) and writing (68.05).
- Female students score higher in reading (72.61) and writing (72.47); male students score higher in math (68.73).
- Students who completed test preparation average 72.67 vs 65.04 without it, and 17.6% reach Excellent vs 8.3%.
- Standard-lunch students average 70.84 vs 62.20 for free/reduced lunch.
- Average scores rise with parental education, from 63.10 (high school) to 73.60 (master's degree).
- Reading and writing scores are very strongly correlated (r = 0.96); math correlates with reading at r = 0.82.

## Data model and DAX
One table (`students_performance_cleaned`), loaded and typed in Power Query.

**Measures**
- `Math Average`, `read Average`, `write Average`
- `Total Students`, `Overall Average Score`
- `Pass All 3 Subjects %`, `Needs Improvement %`, `Good or Excellent %`

**Helper columns**: `Performance Order`, `Parental Education Order`, `Score Band`, `Score Band Order` (used for logical sorting and the score-distribution chart).

## Repository structure
