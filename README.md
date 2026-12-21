# EDA and Feature Engineering: Google Play Store Apps

Dataset: [googleplaystore.csv](https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv)

Objective: clean the data, find what relates to app ratings and installs, and create new features.

Steps: load, clean (invalid row, duplicates, data types, missing values), check outliers, plot, engineer features, encode, save.

## Observations
1. Most ratings are high (median 4.3).
2. Installs are very skewed.
3. FAMILY has the most apps.
4. GAME, COMMUNICATION and TOOLS have the most installs.
5. About 92% of apps are free.
6. Paid apps are rated slightly higher (4.26 vs 4.17).
7. Paid apps have fewer median installs (1,000 vs 100,000).
8. Reviews and installs are related (correlation about 0.63).
9. Rating has very weak correlation with reviews, installs, price and size.
10. EVENTS has the highest average rating and DATING the lowest.
11. Most apps were last updated in 2018.
12. Larger apps are rated slightly higher than small ones.

## New features
Update_Year, Update_Month, Days_Since_Update, Est_Revenue, Rating_Category, Review_Rate, Is_Paid, Size_Category, Install_Tier, Name_Length (plus Size_MB and encoded Content Rating).

## Conclusion
The data went from 10,841 rows and 13 columns to 9,659 rows and 29 columns. Popularity is closely linked to review count, and the new features make apps easier to compare.

Limitations: missing Rating and Size values were filled with the median, installs are approximate.

## Run
`pip install numpy pandas matplotlib seaborn scikit-learn jupyter`, then open `eda.ipynb` and run all cells.
