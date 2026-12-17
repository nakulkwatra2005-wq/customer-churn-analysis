
# Customer Churn Analysis

## 1. Project Overview
This project explores customer churn patterns using a fictional practice dataset.

The main objective is to understand how customer tenure and support ticket frequency are associated with churn.

## 2. Dataset
Input file: practice-data.csv

The dataset contains 160 records and 6 columns:
- customer_id
- tenure_months
- monthly_charge
- tickets
- contract
- churn

Churn values:
- 0 = Not Churned
- 1 = Churned

## 3. Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Analysis Performed
- Dataset inspection and data quality checks
- Overall churn analysis
- Churn rate by customer tenure
- Churn rate by support tickets
- Additional analysis by contract type
- Data visualizations

## 5. Validation
Three validation checks were performed:
1. Dataset record count
2. Churn rate range
3. Valid churn values (0 and 1)

## 6. Assumptions and Limitations
- The dataset contains fictional practice data.
- Customer IDs are repeated; therefore, each row is treated as a separate record.
- Results describe associations, not causal relationships.
- Findings should not be generalized to real-world customers.

## 7. Project Structure
- practice-data.csv: Input dataset
- README.md: Project documentation
- plots/: Saved visualizations
- .ipynb: Analysis notebook
