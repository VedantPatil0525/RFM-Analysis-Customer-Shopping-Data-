📊 RFM Analysis of Customer Shopping Behavior

This project performs RFM Analysis (Recency, Frequency, Monetary) on a customer shopping dataset to understand customer value and segment them based on their purchasing behaviour.

RFM analysis is one of the most popular techniques in marketing analytics, helping businesses identify their best customers, loyal customers, customers at risk, and more.

📁 Project Structure

This notebook performs the following steps:

Import Required Libraries
pandas (data manipulation)
matplotlib & seaborn (visualization)

Load Dataset
Reads the file customer_shopping_behavior.csv into a DataFrame.
Explore the Dataset
Display full dataset
View first 5 rows
Print information about columns and data types

Create RFM Table
Based on each Customer ID, the following are calculated:
Recency → How recently the customer made a purchase
Frequency → Total number of purchases
Monetary → Total amount spent

Assign RFM Scores (1–5)
Recency, Frequency, and Monetary values are converted into quintile-based scores (1 to 5)
Higher score = better behaviour
Example: A customer with R=5, F=4, M=5 gets score 545

Create Combined RFM Score
Scores are merged into a 3-digit code like:
555 → Best possible customer
431
215

Customer Segmentation
Based on the RFM score, customers are segmented using custom rules:
Best Customers
Loyal Customers
Frequent
At Risk
Lost
etc.

Visualization
A countplot visualizes how many customers fall into each RFM segment.

Display Final RFM Table
The complete RFM DataFrame is printed.

🛠️ Technologies Used
Python 3
Pandas
Matplotlib
Seaborn
Jupyter Notebook

🎯 Conclusion

This project demonstrates how RFM analysis can effectively transform raw transactional data into meaningful customer insights. By calculating Recency, Frequency, and Monetary scores and converting them into standardized segments, we can:
Identify high-value customers
  Understand buying behavior patterns
  Detect customers who might churn
  Prioritize marketing strategies
  Improve customer retention