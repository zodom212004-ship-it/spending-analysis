# Spending Analysis with pandas

Made-up student expenses from August to November 2026, cleaned with pandas, then added up by month and by
category.

**Built for:** Workora Python Development, Task 6 (Spending Analysis with pandas)

## Files

- `2-spending-analysis.ipynb`: the notebook, with every step and its output
- `python_expenses_messy_v1.csv`: the messy file I started from
- `python_expenses_clean.csv`: the clean data
- `fix-log.csv`: every fix I made, and how many rows it changed
- `chart-monthly-total.png` and `chart-category-share.png`: the two charts

## Charts

![Total spending by month](chart-monthly-total.png)

![Share of spending by category](chart-category-share.png)

## Five findings

1. Shopping is the biggest category: Rs 54,560, or 23.0% of all spending, ahead of Groceries at Rs 44,980 (19.0%). It is the first place to look for savings.
2. November was the most expensive month at Rs 61,700, which is Rs 7,065 more than September (Rs 54,635). Shopping was much higher in November (Rs 16,580 against Rs 9,705).
3. Shopping changes a lot from month to month: August's Rs 19,125 was about twice September's Rs 9,705 and October's Rs 9,150, so these purchases can be planned or delayed.
4. Rent is a fixed Rs 9,000 every month, Rs 36,000 in total (15.2%). It cannot easily be cut, so savings have to come from the other 85%.
5. Food is the most frequent expense, 62 purchases, but they are small (about Rs 353 each, Rs 21,855 in all). Shopping has only 22 purchases, at about Rs 2,480 each.

## What I fixed

- Removed extra spaces around values (2 rows).
- Read the dates written as 05/08/2026 and 5 Aug 2026, with the day first (67 rows).
- Removed "Rs" and commas from amounts (19 rows).
- Fixed capitals and misspellings in category names, leaving 8 categories (41 rows).
- Dropped rows with a blank or N/A amount (16 rows).
- Dropped exact copies (4 rows).

The result is 217 clean rows, Rs 236,905 in total.

## What this project taught me

I learned to clean real-world data with pandas and to log every change. The tricky part was that the dates and category names were written in many different ways. Next, I would like to compare spending with a monthly budget.
