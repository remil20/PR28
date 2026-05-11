# Power BI Dashboard Guide – Practical 28

## Import Data
1. Open Power BI Desktop.
2. Get Data → Text/CSV → select `practical28_data_mining_dataset.csv`.
3. Set `ts` column as Date/Time.
4. Load the data.

## Recommended Dashboard Pages
### Page 1: Overview
Cards: Total Records, Average Reading, Anomaly Count, Anomaly Rate.
Line chart: Reading by timestamp.
Bar chart: Average Reading by Area.

### Page 2: Data Mining Insights
Scatter chart: `reading` vs `Delta_Change`, legend = `Inherent_Group`.
Cluster summary table: Inherent_Group, count of records, average reading, anomaly count.

### Page 3: Anomaly Analysis
Table: timestamp, sensor_id, area, reading, Delta_Change, Anomaly.
Filter slicers: area, sensor_id, Inherent_Group, Anomaly.

## DAX Measures
```DAX
Total Records = COUNTROWS('practical28_data_mining_dataset')
Average Reading = AVERAGE('practical28_data_mining_dataset'[reading])
Anomaly Count = SUM('practical28_data_mining_dataset'[Anomaly])
Anomaly Rate = DIVIDE([Anomaly Count], [Total Records])
Average Delta Change = AVERAGE('practical28_data_mining_dataset'[Delta_Change])
```

## Suggested Dashboard Title
Practical 28 – Data Mining Pattern and Anomaly Discovery Dashboard
