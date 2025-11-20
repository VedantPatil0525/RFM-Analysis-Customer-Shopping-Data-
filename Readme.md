📊 RFM Analysis of Customer Shopping Behavior

This project performs RFM Analysis (Recency, Frequency, Monetary) on a customer shopping dataset to understand customer value and segment them based on their purchasing behaviour.

RFM analysis is one of the most popular techniques in marketing analytics, helping businesses identify their best customers, loyal customers, customers at risk, and more.

📁 Project Structure

This notebook performs the following steps:

Import Required Libraries:

1. pandas (data manipulation)
2. matplotlib & seaborn (visualization)

Load Dataset:

1. Reads the file customer_shopping_behavior.csv into a DataFrame.
2. Explore the Dataset
3. Display full dataset
4. View first 5 rows
5. Print information about columns and data types

Create RFM Table:

1. Based on each Customer ID, the following are calculated:
2. Recency → How recently the customer made a purchase
3. Frequency → Total number of purchases
4. Monetary → Total amount spent

Assign RFM Scores (1–5):

1. Recency, Frequency, and Monetary values are converted into quintile-based scores (1 to 5)
2. Higher score = better behaviour
3. Example: A customer with R=5, F=4, M=5 gets score 545

Create Combined RFM Score:

Scores are merged into a 3-digit code like:

a) 555 → Best possible customer
b) 431
c) 215

Customer Segmentation:

Based on the RFM score, customers are segmented using custom rules:

a) Best Customers
b) Loyal Customers
c) Frequent
d) At Risk
e) Lost
f) etc.

Visualization:

A countplot visualizes how many customers fall into each RFM segment.

Display Final RFM Table:

The complete RFM DataFrame is printed.

🛠️ Technologies Used: 

1. Python 3
2. Pandas
3. Matplotlib
4. Seaborn
5. Jupyter Notebook

🎯 Conclusion

This project demonstrates how RFM analysis can effectively transform raw transactional data into meaningful customer insights. By calculating Recency, Frequency, and Monetary scores and converting them into standardized segments, we can:
Identify high-value customers
a) Understand buying behavior patterns
b) Detect customers who might churn
c) Prioritize marketing strategies
d) Improve customer retention
