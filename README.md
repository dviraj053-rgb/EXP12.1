# EXP12.1

## Aim

This project aims to analyze a dataset of customer orders to understand various aspects of purchasing behavior and operational efficiency. Specifically, the analysis focuses on:
- Identifying the distribution of product categories, payment methods, delivery types, and customer types.
- Understanding the relative popularity of different categories and payment methods.
- Exploring relationships between different categorical variables, such as product category and payment method, to uncover potential trends or preferences.
- Providing foundational insights that can inform business strategies, inventory management, marketing campaigns, and customer segmentation.
'''

readme_theory = '''
## Theory/Methodology

The analysis employs basic descriptive statistics and data manipulation techniques using the Pandas library in Python. The methodology includes:
1.  **Data Loading and Inspection**: Loading the provided order data into a Pandas DataFrame and performing initial inspections (e.g., `df.head()`, `df.shape`, `df.info()`) to understand its structure and content.
2.  **Univariate Analysis**: Utilizing `value_counts()` and `nunique()` to assess the distribution and cardinality of individual categorical features (e.g., 'Category', 'Payment_Method', 'Delivery_Type', 'Customer_Type'). `value_counts(normalize=True)*100` is used to calculate percentage distributions.
3.  **Bivariate Analysis**: Employing `pd.crosstab()` to examine the relationship between two categorical variables, such as 'Category' and 'Payment_Method', to identify patterns or dependencies in customer choices.
4.  **Data Filtering and Sorting**: Demonstrating basic data manipulation by filtering orders based on specific criteria (e.g., `Category == 'Electronics'`) and sorting the DataFrame by a column (e.g., 'Category').

This approach provides a clear and straightforward way to extract meaningful insights from structured categorical data.
'''

readme_conclusion = '''
## Conclusion

Based on the preliminary analysis of the order data:
-   **Product Categories**: 'Electronics' is the most frequent category, followed equally by 'Clothing' and 'Grocery'.
-   **Payment Methods**: 'UPI' is the most used payment method, with 'Card' and 'Cash' being equally common for the remaining transactions.
-   **Delivery Types and Customer Types**: 'Express' and 'Standard' delivery methods are equally utilized, and the customer base is evenly split between 'New' and 'Returning' customers.
-   **Category-Payment Method Relationship**: A strong correlation is observed: 'Clothing' orders exclusively use 'Card', 'Electronics' orders exclusively use 'UPI', and 'Grocery' orders exclusively use 'Cash'. This suggests distinct purchasing behaviors or operational setups for each category regarding payment.

These findings highlight key aspects of customer behavior and order characteristics, providing a basis for further, more detailed analysis and strategic decision-making. The project successfully demonstrates how basic Pandas operations can yield valuable business intelligence from transactional data.
'''

# The original code for crosstab is below, uncomment to run it if needed.
# print(pd.crosstab(df['Category'], df['Payment_Method']))

print(readme_aim)
