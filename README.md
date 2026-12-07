# Customer Segmentation Using K-Means Clustering

## Project Overview

This project implements customer segmentation using the K-Means Clustering algorithm, an unsupervised machine learning technique.

It analyzes customer transaction data and groups customers according to their spending behavior across different product categories. The project uses feature scaling, the Elbow Method, Silhouette Score, and K-Means clustering to identify customer segments.

The results are visualized using PCA and exported as customer-level and segment-level reports.

## Objectives

- Load and validate customer transaction data.
- Clean transaction records and handle duplicates and missing values.
- Aggregate customer spending by product category.
- Scale features using StandardScaler.
- Determine a suitable number of clusters using the Elbow Method and Silhouette Score.
- Apply K-Means Clustering and assign customer segment labels.
- Visualize customer segments using PCA.
- Generate business insights and export segment reports.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

**Dataset Name:** `customer_transactions.csv`

The project uses a synthetic customer transaction dataset created for practice and reproducibility.

The dataset contains the following columns:

- `TransactionID`
- `CustomerID`
- `TransactionDate`
- `Category`
- `Amount`
- `Quantity`
- `PaymentMethod`

The dataset is loaded, validated, and cleaned before performing customer segmentation.

## Project Implementation

### Step 1: Import Libraries and Configure Project
- Import the required Python libraries.
- Configure dataset and output paths.
- Set random state and clustering parameters.

### Step 2: Load and Clean Transaction Data
- Load the CSV dataset using Pandas.
- Validate the required columns.
- Check missing values and duplicate records.
- Remove unusable records and invalid transaction amounts.

### Step 3: Exploratory Data Analysis
- Calculate total spending by category.
- Analyze transaction counts.
- Visualize category-wise spending.
- Examine the distribution of transaction amounts.

### Step 4: Create Customer-Level Features
- Aggregate transaction amounts for each customer.
- Convert category-wise spending into separate features.
- Create a customer-level feature matrix.

### Step 5: Feature Scaling
- Apply StandardScaler to standardize spending features.
- Prepare the scaled data for K-Means clustering.

### Step 6: Determine Optimal Clusters
- Apply the Elbow Method.
- Calculate inertia for different K values.
- Calculate Silhouette Scores.
- Visualize both metrics to compare cluster choices.

### Step 7: Apply K-Means Clustering
- Train the K-Means model.
- Use 4 as the configured starting number of clusters.
- Assign cluster labels to customers.
- Generate customer segment profiles.

### Step 8: Visualize Customer Segments
- Apply Principal Component Analysis (PCA).
- Reduce the scaled features to two dimensions for visualization.
- Create a 2-D scatter plot showing different customer segments.

### Step 9: Generate Segment Reports and Insights
- Calculate customer counts for each segment.
- Identify dominant spending categories.
- Generate readable segment labels.
- Calculate customer percentages and average spending.
- Generate key business insights.

### Step 10: Export and Validate Results
- Export the customer-level segment report.
- Export the segment summary.
- Export cluster diagnostics.
- Perform validation checks to ensure every customer has a unique record and a valid segment assignment.

## Output Files

The notebook generates the following CSV files inside the `outputs` folder:

| File | Description |
|---|---|
| `customer_segment_report.csv` | Customer-wise spending, cluster, and segment labels |
| `segment_summary.csv` | Customer count, average spending, and percentage by segment |
| `cluster_diagnostics.csv` | Inertia and Silhouette Scores for different K values |

## Visualizations

The project includes:

1. Total Spending by Category – Bar chart showing category-wise spending.
2. Transaction Amount Distribution – Histogram showing transaction value distribution.
3. Elbow Method – Graph showing inertia for different cluster values.
4. Silhouette Score – Graph comparing cluster separation.
5. Customer Segmentation – PCA-based 2-D scatter plot showing the identified customer groups.

## Conclusion

This project demonstrates how K-Means Clustering can be used to identify customer groups based on purchasing behavior.

By aggregating category-wise spending, applying StandardScaler, evaluating cluster counts, and visualizing the results using PCA, the project provides an organized approach to customer segmentation.

The generated reports and business insights help summarize customer spending patterns and understand the characteristics of different customer segments.

## Limitations

- The dataset is synthetic and should be validated using real transaction data before business use.
- K-Means is sensitive to outliers and feature scaling.
- Category-wise spending does not capture customer recency, purchase frequency, or customer lifetime value.

## Author

Machine Learning Project – Customer Segmentation Using K-Means Clustering
