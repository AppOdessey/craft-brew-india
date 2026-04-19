Dataset schema — 5 files
batches.csv
Core brew records — one row per batch
batch_idbrewery_idbeer_stylebrew_dateABVIBUSRMpHoriginal_gravityfinal_gravitybatch_size_Lyield_efficiency_%quality_scoreseasonhead_brewer
sales.csv
Multi-channel sales transactions per batch
sale_idbatch_idbrewery_idsale_datechannelvolume_sold_Lprice_per_literrevenuecustomer_ratingcitystate
fermentation_log.csv
Hourly sensor readings during fermentation
log_idbatch_idtimestamptemperature_CpHgravity_readingCO2_ppm
ingredients.csv
Ingredient breakdown by batch (malt/hop/yeast)
ingredient_idbatch_idingredient_typenamequantityunitcost_per_unitorigin_country
quality_lab.csv
Lab QA test results per batch (multiple parameters tested per batch — long format)
test_idbatch_idtest_dateparametervalueunitpass_failtested_by
Project questions
Beginner — foundations
Loading, inspecting, basic stats, indexing, nulls
Q01
Load batches.csv into a DataFrame. Print its shape, column names, dtypes, and display the first 7 and last 5 rows.
pandas
pd.read_csv · .shape · .dtypes · .head · .tail
Q02
Using NumPy, extract the ABV column as a NumPy array. Compute mean, median, standard deviation, min, max, and the 25th/75th percentiles — without using Pandas.
numpy
np.array · np.mean · np.median · np.std · np.percentile
Q03
Find all missing values across every column in batches.csv. Report count and percentage of nulls per column, then fill numerical nulls with the column median and categorical nulls with "Unknown".
pandas
.isnull · .sum · .fillna · .median
Q04
Filter all batches where ABV is above 8% AND quality_score is 8 or higher. How many such "premium strong" batches exist? Which beer styles appear most?
pandas
boolean indexing · .value_counts
Q05
Sort the batches DataFrame by quality_score descending, then by brew_date ascending as a tiebreaker. Reset the index and display the top 10.
pandas
.sort_values · .reset_index
Q06
Add two new columns to batches: attenuation = (OG - FG) / (OG - 1) × 100, and abv_category — "Session" (<4.5%), "Standard" (4.5–6.5%), "Strong" (6.5–8.5%), "Imperial" (>8.5%).
pandas
column arithmetic · pd.cut
Q07
Using NumPy, create a 2D array from the columns [ABV, IBU, SRM, pH, quality_score]. Compute the column-wise mean and row-wise sum. What is the shape of each result?
numpy
np.array · axis=0/1 · .mean · .sum
Q08
Count how many batches belong to each beer_style. Then find the proportion (%) of each style. Display results sorted by count descending.
pandas
.value_counts · normalize=True
Intermediate — core power tools
Groupby, merge, pivot, datetime, apply, rolling
Q09
Merge batches.csv with sales.csv on batch_id. How many batches have no recorded sales? Use the right type of join to identify them.
merge
pd.merge · how='left' · identifying unmatched rows
Q10
Group the merged dataset by brewery_id and compute: total revenue, average quality_score, total volume sold, and average price_per_liter. Rank breweries by total revenue.
pandas
.groupby · .agg · .rank
Q11
Create a pivot table showing average revenue across rows of beer_style and columns of channel (taproom / restaurant / retail / online). Which style-channel combo earns most?
pandas
pd.pivot_table · aggfunc · fill_value
Q12
Parse brew_date as datetime. Extract year, month, quarter, and day-of-week. Find which month has the highest average batch quality_score and which quarter sees the most batches brewed.
datetime
pd.to_datetime · .dt.month · .dt.quarter · groupby
Q13
Using NumPy, normalize the quality_score, ABV, IBU, and yield_efficiency_% columns to a 0–1 range using min-max scaling. Store results in new columns with a _norm suffix.
numpy
broadcasting · (x - min) / (max - min)
Q14
Load ingredients.csv and compute the total ingredient cost per batch. Then merge this cost back into batches.csv and calculate gross profit margin per batch using sales revenue.
merge
pandas
.groupby · .sum · pd.merge · derived column
Q15
Load fermentation_log.csv. For each batch, compute the temperature range (max−min), average pH, and total fermentation duration in hours. Merge these summary stats into batches.
datetime
pandas
.groupby · .agg · timedelta · pd.merge
Q16
For each brewery, find which batches had a yield_efficiency_% below that brewery's own average — these are underperforming batches. Report count and percentage of underperformers per brewery.
pandas
.groupby · .transform · conditional filtering
Q17
Using quality_lab.csv (long format), pivot it wide so each lab parameter becomes a column per batch. Identify batches that failed more than 2 lab tests and flag them in the batches DataFrame.
pandas
pd.pivot · .merge · conditional flag column
Q18
Compute a rolling 4-batch average of quality_score per brewery (sorted by brew_date). Plot the trend to check if breweries are improving over time.
pandas
.sort_values · .groupby · .rolling · .mean
Advanced — deep analytics
Multi-level ops, window functions, broadcasting, custom metrics, reshaping
Q19
Detect outlier batches using the Z-score method (NumPy). For columns [ABV, IBU, pH, yield_efficiency_%], flag any batch where |Z| > 2.5 in at least 2 features simultaneously.
numpy
np.abs · (x - mean) / std · multi-feature flagging
Q20
Build a full Pearson correlation matrix (NumPy) for all 8 numerical batch features. Then use Pandas to display it as a styled heatmap-ready table. Which two features are most negatively correlated?
numpy
statistics
np.corrcoef · DataFrame styling
Q21
Compute a 3-level groupby: (state → beer_style → season). For each group find the top-selling channel by volume. Use .idxmax() on a sub-aggregation to extract it efficiently.
pandas
multi-level groupby · .idxmax · nested agg
Q22
Resample sales.csv by month to get total revenue and volume sold per month. Compute month-over-month revenue growth %. Find the single worst and best MoM growth months across all breweries combined.
datetime
pandas
.resample · .pct_change · .idxmin/idxmax
Q23
For each brewery, find their single best-performing batch (by revenue) in each calendar quarter. Return a DataFrame with one row per (brewery × quarter) showing that batch's stats.
pandas
.groupby · .transform · .loc + boolean · quarter extraction
Q24
Using NumPy broadcasting, compute the ingredient cost as a percentage of batch revenue for every ingredient row simultaneously — without using any loop. Handle the case where revenue is zero.
numpy
broadcasting · np.where · vectorised ops
Q25
Rank every batch within its beer_style by quality_score using window-style ranking. Add columns for: dense rank, percent rank, and cumulative distribution within the style group.
pandas
.groupby · .rank(method='dense') · .rank(pct=True)
Q26
From fermentation_log.csv, resample each batch's temperature readings to hourly averages. Detect any batch that had a temperature spike >3°C above its own rolling mean — a sign of a stuck fermentation.
datetime
numpy
.resample · .rolling · np.where · per-group ops
Q27
Melt the wide quality-lab pivot table back to long format. Then use pd.crosstab with normalize=True to find which breweries have the highest pass-rate per lab parameter. Which brewery is the most consistent?
pandas
pd.melt · pd.crosstab · normalize='index'
Q28
Build a composite Brewery Performance Score by combining: avg quality_score (40% weight), avg yield_efficiency (30%), avg revenue per batch (20%), and lab pass rate (10%). Use NumPy matrix multiplication for the weighted aggregation. Rank all 18 breweries.
numpy
statistics
np.dot · np.array · weighted scoring · final ranking
Q29
Merge all 5 datasets into one master DataFrame. Then use .groupby + .apply with a custom function to produce a brewery-level "health report" dict — including total batches, revenue, dominant beer style, top brewer, and avg fermentation stability score.
pandas
merge
5-way merge · .groupby · .apply(custom_fn) · dict aggregation
Q30
Final challenge: identify the single most profitable style × season × channel combination — accounting for total revenue, ingredient costs, and lab pass rate as a quality penalty. Present a clean summary DataFrame justifying your finding with all contributing metrics.
pandas
numpy
statistics
multi-file aggregation · cost-adjusted revenue · composite ranking
