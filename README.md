# Supermarket Sales Analysis Dashboard

**Student:** Vijval | **Tool used:** Excel

## 1. Project overview

A supermarket company keeps its sales in one raw table, so management cannot easily see which products and outlets do well. I turned that table into an Excel dashboard that answers the four objectives in the Sapphire IQ brief: overall performance, category and outlet-type comparison, outlet and visibility relationships, and a statistical look at sales. It is meant for store and category managers who need quick answers, not a data team.

## 2. Dataset

- 8,523 rows and 12 columns (sheet "BlinkIT Grocery Data"), 10 outlets, 16 product categories.
- Columns: Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales, Rating.
- There is no order date in this data, so there is no monthly trend. The brief does not ask for one.
- The brief asks for: total sales, average sales and average visibility (Obj 1); top-4 category share, highest and lowest categories, sales by outlet type (Obj 2); Low Fat vs Regular by outlet, visibility vs sales, category mix by outlet type (Obj 3); average, median, min, max, variation, unusual records and averages by group (Obj 4). All of these are on the dashboard.

## 3. Data preparation

- Checks done: missing values, duplicates, text labels, and odd zeros.
  - No duplicate rows.
  - Item Weight is blank in 1,463 rows (17%). I did not fill these because weight is not used in any objective.
  - Item Visibility is exactly 0 in 526 rows. A product on the shelf cannot have zero visibility, so these are probably "not recorded". I kept them and show them as their own band so they do not hide inside the others.
- Fields I created: **Item Fat Content (Clean)**, **Sales Z-Score** and **Sales Flag** (all in the `Clean_Data` sheet).
- Fat Content had 5 spellings for 2 values (Low Fat, LF, low fat, Regular, reg). I merged them into **Low Fat** and **Regular**. Without this, the Low Fat vs Regular comparison would be split into five groups and be wrong.
- The original data sheet is untouched. The original file is also saved separately in `data/`, and a cleaned copy is in `data/cleaned_data.xlsx`.
- The dataset does not say what currency Sales is in. I assumed rupees (₹).

## 4. KPI definitions

- Total Sales = `SUMIFS(Sales, filters)`
- Average Sales per Record = Total Sales / number of records
- Average Item Visibility = `AVERAGEIFS(Item Visibility, filters)`
- Top-4 Category Share = (sum of the 4 largest category totals) / Total Sales
- Category Share of an outlet type = category sales in that outlet type / all sales of that outlet type
- Median, Min, Max, Standard Deviation, Variance = `MEDIAN`, `MIN`, `MAX`, `STDEV`, `VAR` on the Sales column
- Coefficient of Variation = Standard Deviation / Mean
- Unusual record = Sales more than 2 standard deviations away from the mean (z-score above 2 or below -2). I also ran the IQR rule (below Q1 - 1.5 x IQR or above Q3 + 1.5 x IQR) as a stricter check.
- Correlation = `CORREL(Item Visibility, Sales)`

Every KPI card is a formula linked to the `Analysis` and `Stats` sheets, which read the `Clean_Data` sheet. Nothing is typed in. I checked the totals against a separate calculation of the source column (total sales 12,01,681.49 across 8,523 records) and they match.

## 5. Dashboard preview

![Dashboard](screenshots/dashboard.png)

## 6. Key findings

1. **Half of all sales come from four categories.** Fruits and Vegetables, Snack Foods, Household and Frozen Foods together make 50.6% of sales. The other 12 categories share 49.4%. Fruits and Vegetables is the top single category at ₹1.78 lakh (14.8%), and Seafood is the lowest at ₹9.1 thousand (0.8%).
2. **Supermarket Type1 gives 65.5% of sales, but only because it has more records.** It has 5,577 of the 8,523 records (65.4%). The average sale per record is almost the same in every outlet type (₹139.8 to ₹141.7), so the gap is about volume, not value per record.
3. **The two Grocery Store outlets (OUT010 and OUT019) sell far less than the rest.** They make about ₹78 thousand and ₹74 thousand, while most other outlets make ₹129 to ₹133 thousand. Tier 3 has the highest total (₹4.72 lakh, 39.3%), but the average per record is the same in all three tiers (about ₹141).
4. **Low Fat products make 64.6% of sales, and the split is steady.** Low Fat is roughly 63% to 66% of sales in each outlet, so this does not depend much on the outlet.
5. **Visibility does not explain sales.** The correlation is -0.001, and the trend line on the scatter plot is flat. The average sale by visibility band moves only between ₹134.8 and ₹145.4 with no steady direction.
6. **Sales are widely spread but there are no extreme outliers.** Mean ₹140.99, median ₹143.01, minimum ₹31.29, maximum ₹266.89, standard deviation ₹62.28 (44% of the mean). The IQR rule flags 0 records, and 14 records are above 2 standard deviations (all on the high side, above ₹265.5).

## 7. Recommendations

1. **Protect stock and shelf space for the four big categories, and review the bottom of the range.** They carry 50.6% of sales. Seafood, Breakfast, Starchy Foods and Others together give only about 5.7% of sales, so the business should check whether the space they take is worth it, rather than add more variety there.
2. **For the two Grocery Store outlets, look at product range before price.** Their average sale per record is normal (₹140.3), but they have far fewer records (about 540 each against about 930 elsewhere). The gap comes from fewer items sold, so widening the range or footfall is a better first test than changing prices.
3. **Do not spend extra money on display only to raise sales.** Visibility shows no link with sales here. If management wants to be sure, they should run a small test in a few stores, changing display while keeping everything else the same.

## 8. How to use the dashboard

- Three dropdowns at the top of the `Dashboard` sheet: **Outlet Type**, **Location Tier** and **Fat Content** (each has an "All" option).
- They update the KPI cards, the category charts, the Low Fat vs Regular chart, the visibility chart, the category-mix heat map and the highlight lines. A chart ignores the filter that would empty it. For example, the outlet-type chart ignores the Outlet Type dropdown.
- Objective 4 (statistics, distribution, scatter plot, averages by group, unusual records) always uses all 8,523 records, so those numbers stay fixed.
- Sheets: `Dashboard`, `Analysis` (tables behind the charts), `Stats` (statistics and top/bottom records), `Clean_Data` (cleaned data with the new fields), `BlinkIT Grocery Data` (original data).

## 9. Limitations

- No date column, so there is no trend over time.
- I used dropdown filters with formulas instead of pivot-table slicers. They work the same way for a viewer, but they are not Excel slicers.
- Currency is assumed to be ₹ because the data does not state it.
- The 526 zero-visibility rows and 1,463 blank weights could not be corrected, only reported.
- Outlet Size is not consistent inside three outlets (OUT010, OUT017, OUT045 each appear with more than one size), so I did not use Outlet Size in the analysis.
- The data shows what sold, not why. It has no price, cost or profit, so I cannot say anything about margins.
