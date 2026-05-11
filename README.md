# Practical 28 – Data Mining Techniques

## Aim
To apply data mining techniques to discover patterns, relationships, inherent groups, and anomalies from a dataset and convert them into actionable insights.

## Notebook Used
`practical28_notebook(1).ipynb`

## Tools and Libraries
- Python
- pandas
- matplotlib
- seaborn
- scikit-learn
- joblib
- Excel / Power BI dashboard layout

## Dataset
The notebook expects `practical28_data_mining_dataset.csv`. Because only the notebook was uploaded, this pack includes a ready synthetic dataset with timestamp, sensor, area, reading, delta change, cluster group, and anomaly columns.

## Practical Workflow
1. Load the dataset.
2. Select numeric columns.
3. Generate correlation heatmap for relationship discovery.
4. Apply K-Means clustering to discover inherent groups.
5. Create anomaly labels using mean + 2 standard deviations.
6. Train Random Forest classifier for anomaly prediction.
7. Save trained model using joblib.

## Key Results
- Total Records: 220
- Cluster Count: 3
- Anomaly Count: 6
- Anomaly Threshold: 94.14
- Accuracy: 0.98
- Precision: 0.00
- Recall: 0.00
- F1 Score: 0.00

## Output Files
- `practical28_data_mining_dataset.csv` – dataset used for dashboard and model
- `practical28_dashboard.xlsx` – Excel dashboard with KPI sheet, dataset, and Power BI layout sheet
- `output_correlation_heatmap.png` – relationship discovery chart
- `output_cluster_scatter.png` – clustering output chart
- `classification_report.txt` – model performance report
- `practical28_mining_model.pkl` – trained Random Forest model
- `powerbi_dashboard_guide.md` – dashboard creation guide with DAX measures

## Conclusion
This practical demonstrates how data mining helps identify hidden relationships, group similar records using clustering, and detect abnormal values using anomaly prediction. The dashboard and visual outputs make the insights easy to understand for academic submission.

## Notebook Code Summary
### Cell 0 (markdown)
```
# Practical 28
Data mining techniques to discover patterns, relationships, and clusters in datasets for actionable insights.
```
### Cell 1 (code)
```python
!pip install pandas seaborn matplotlib scikit-learn joblib
```
### Cell 2 (code)
```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report
import joblib
```
### Cell 3 (code)
```python
df = pd.read_csv("practical28_data_mining_dataset.csv", parse_dates=["ts"])
df.head()
```
### Cell 4 (code)
```python
numeric_df = df.select_dtypes(include=["number"])
corr_matrix = numeric_df.corr()

plt.figure(figsize=(8, 8))
sns.heatmap(corr_matrix, annot=True, cmap="coolwarm")
plt.title("Relationship Discovery: Correlation Heatmap")
plt.tight_layout()
plt.show()
```
### Cell 5 (code)
```python
cluster_data = df[["reading", "Delta_Change"]].dropna().copy()

scaler = StandardScaler()
X_scaled = scaler.fit_transform(cluster_data)

kmeans = KMeans(n_clusters=3, init="k-means++", n_init=10, random_state=42)
cluster_labels = kmeans.fit_predict(X_scaled)

df.loc[cluster_data.index, "Inherent_Group"] = cluster_labels
df["Inherent_Group"] = df["Inherent_Group"].astype(int)

df[["reading", "Delta_Change", "Inherent_Group"]].head()
```
### Cell 6 (code)
```python
threshold = df["reading"].mean() + 2 * df["reading"].std()
df["Anomaly"] = (df["reading"] > threshold).astype(int)

X = df[["reading", "Delta_Change", "Inherent_Group"]]
y = df["Anomaly"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

clf = RandomForestClassifier(n_estimators=100, random_state=42)
clf.fit(X_train, y_train)

y_pred = clf.predict(X_test)
print(classification_report(y_test, y_pred))
```
### Cell 7 (code)
```python
joblib.dump(clf, "practical28_mining_model.pkl")
print("Model saved as practical28_mining_model.pkl")
```
