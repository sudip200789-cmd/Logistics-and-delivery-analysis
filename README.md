**Description: Logistics and Delivery Analysis (Sudip Samanta)**

This is a Python (pandas, matplotlib, seaborn) notebook that cleans and explores a logistics dataset of 2,000 shipment records with 8 columns: Shipment ID, Dispatch Month, Delivery Status, Transport Mode, Priority, Fuel Cost, Distance (km), and Handling Charges.

**What it does**

1. **Load data:** reads `Sudip_Samanta.xlsx`, giving a shape of (2000, 8).
2. **Inspect:** finds about 200 missing values in each of Delivery Status, Priority, Fuel Cost, Distance and Handling Charges, plus 100 duplicate rows.
3. **Clean:** fills numeric columns with the median and text columns with the mode, then drops duplicates. The result is 1,900 clean rows.
4. **Visualise:** makes four graphs, each saved as a PNG:
   - **Distance vs Handling Charges** (scatter): correlation of about -0.51, a moderate negative relationship.
   - **Handling Charges by Priority** (boxplot): Express, Same Day and Standard all have a similar mean of about 2,420–2,480.
   - **Total Fuel Cost by Dispatch Month** (line): highest in February (about 6.19M) and lowest in November (about 4.77M).
   - **Distribution of Distance** (histogram): mean about 1,228 km, median 1,209 km, range 191–2,457 km.

**Points worth noting**

- The negative correlation between distance and handling charges is counterintuitive, so it deserves a comment in the write-up.
- Median-filling many missing values is why the handling-charge median is identical (2,409.6) across all priority groups. It flattens the real differences between groups.
- Priority groups are imbalanced: Standard has 963 rows, Same Day 659 and Express 278.

The notebook has no concluding summary. I can write one, or tidy the notebook, if you'd like.
