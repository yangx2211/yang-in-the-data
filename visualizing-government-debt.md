---
layout: default
---

[Home](./) · [Examples & workshops](dataviz-examples.html) · [Critique by Design](critique-by-design.html)

# Visualizing Government Debt

## How did debt-to-GDP ratios change from 2019 to 2023?

For this Tableau exercise, I compared 36 countries with data in both years. The ratio fell in 21 countries and rose in 15. Portugal had the largest decrease, about **30.3 percentage points**, and New Zealand had the largest increase, about **19.2 points**.

![Horizontal bars showing changes in government debt as a percentage of GDP in 36 countries between 2019 and 2023.](assets/workshops/government-debt.png)

## Design choice

I sorted countries by the size of the change and used a zero line to distinguish decreases from increases. This makes it easier to compare the two endpoints. A year-by-year heatmap would make it easier to see what happened between them.

## Source and tools

I used the 2007–2024 OECD CSV provided through Canvas and compared the 2019 and 2023 values in Tableau. [OECD general government debt indicator](https://www.oecd.org/en/data/indicators/general-government-debt.html)

I used ChatGPT to explore the data, suggest a comparison and chart design, calculate changes, help build and debug the Tableau workbook, and draft the original explanation.
