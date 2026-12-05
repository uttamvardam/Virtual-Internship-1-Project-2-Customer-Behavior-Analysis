# Customer Behavior Analysis

![Customer Behavior Analysis Presentation](<img width="698" height="353" alt="Demo" src="https://github.com/user-attachments/assets/06acc5ad-8d6d-4ad4-ab46-dde9e8bea316" />
)

## 🌐 Live Presentation

[➤ Click here to view the live presentation](https://uttamvardam.github.io/Virtual-Internship-1-Project-2-Customer-Behavior-Analysis/)

A Python-based exploratory and statistical analysis of e-commerce customer behavior, focused on customer demographics, spending, website engagement, purchase frequency, and cross-sell conversion.

## Project overview

An e-commerce client provided customer-level data and requested an analysis using mathematical and statistical concepts to support marketing strategy decisions.

This notebook addresses ten business questions:

1. What is the customer age range?
2. What are the mean, median, and mode of customer spending?
3. What are the variance and standard deviation of time spent on site?
4. What is the interquartile range (IQR) of customer spending?
5. What is the relationship between purchase count and time spent on site?
6. How does a $450 purchase compare with average customer spending?
7. Is customer spending right-skewed or left-skewed?
8. What is the probability that a customer makes more than five purchases **or** spends more than $300?
9. What is the 95% confidence interval for average customer spending?
10. What is the probability that a customer with at least five purchases has a cross-sell conversion rate above 80%?

## Tools and libraries

- Python
- Pandas — data loading and manipulation
- NumPy — numerical calculations
- SciPy — statistical functions
- Matplotlib — plotting
- Seaborn — statistical visualization
- Jupyter Notebook — analysis environment

## Dataset

The notebook analyzes **1,000 records** and **7 columns**:

| Column | Description |
|---|---|
| `cust_id` | Customer identifier |
| `gender` | Customer gender |
| `age` | Customer age |
| `no_of_purchases` | Number of purchases made by the customer |
| `amount_spend` | Customer spending amount |
| `time_spent_on_site` | Time spent on the website |
| `cross_sell_conversion_rate` | Cross-sell conversion rate, represented as a decimal |

### Data quality checks

| Check | Result |
|---|---:|
| Records | 1,000 |
| Columns | 7 |
| Missing values | 0 |
| Exact duplicate rows | 0 |

The notebook checks missing values and exact duplicate rows. It does not establish whether customer IDs are unique or validate every field against business rules.

## Executive summary

| Metric | Result |
|---|---:|
| Customer age range | 18–65 years |
| Mean customer spending | $238.23 |
| Median customer spending | $200.00 |
| Mode customer spending | $240.00 |
| Mean time on site | 45.17 |
| Variance of time on site | 277.78 |
| Standard deviation of time on site | 16.67 |
| Spending Q1 | $120.00 |
| Spending Q3 | $320.00 |
| Spending IQR | $200.00 |
| Pearson correlation: purchases vs. time on site | 0.9376 |
| Z-score for $450 spending | 1.36 |
| Spending distribution | Right-skewed |
| Probability of >5 purchases OR spending >$300 | 39.6% |
| 95% confidence interval for mean spending | $228.57–$247.89 |
| P(conversion >80% \| purchases ≥5) | 35.1% |
| P(purchases ≥5 \| conversion >80%) | 100.0% |

**Note:** The time unit for `time_spent_on_site` is not specified in the notebook. The values are therefore reported without labelling them as minutes or seconds. Spending values are shown in dollars as in the notebook.

## Detailed analysis and business interpretation

### 1. Customer age range

- Minimum age: **18**
- Maximum age: **65**
- Difference between maximum and minimum: **47 years**

**Interpretation:** The dataset covers customers from age 18 through 65. This provides a broad adult age range for further segmentation. The age range alone does not show which age groups purchase more or spend more.

**Business opportunity:** Compare purchase frequency, spending, and cross-sell conversion across age groups before designing age-specific campaigns.

### 2. Central tendency of customer spending

- Mean: **$238.23**
- Median: **$200.00**
- Mode: **$240.00**

**Interpretation:** Average spending is $238.23, while the middle spending value is $200. The most frequently occurring spending value is $240. Since the mean is higher than the median, higher spending observations may be pulling the average upward. This is consistent with the right-skewed distribution identified in Question 7.

**Business opportunity:** Use both mean and median when describing customer spending. The median provides a useful reference for the typical customer and is less influenced by extreme high values.

### 3. Variability in time spent on site

- Mean: **45.17**
- Variance: **277.78**
- Standard deviation: **16.67**

**Interpretation:** Time spent on site varies across customers, with a standard deviation of 16.67 time units around the mean. The notebook does not define the unit of time.

**Business opportunity:** Segment customers by engagement level and compare purchase frequency and conversion across those segments. Do not assume that longer visits are automatically better; long visits can also reflect difficulty finding products or completing checkout.

### 4. Interquartile range of customer spending

- Q1 (25th percentile): **$120.00**
- Q3 (75th percentile): **$320.00**
- IQR: **$200.00**

**Calculation:** IQR = Q3 − Q1 = $320 − $120 = **$200**.

**Interpretation:** The middle 50% of spending observations fall between $120 and $320. The IQR describes the spread of the central half of customer spending and is less sensitive to extreme values than the full range.

**Business opportunity:** Track the quartiles over time to see whether the central spending distribution is shifting.

### 5. Relationship between purchase count and time on site

- Pearson correlation coefficient: **r = 0.9376**

**Interpretation:** The result indicates a very strong positive linear association between number of purchases and time spent on site in this dataset. Customers with higher time-on-site values tend to have higher purchase counts.

**Important:** Correlation does not establish causation. This result does not prove that increasing time on site will cause customers to make more purchases. The notebook prints the correlation coefficient but does not print the p-value returned by `pearsonr`; a formal significance claim should include that p-value.

**Business opportunity:** Investigate the site journeys and product-discovery experiences associated with both engagement and purchases. Test proposed website changes with controlled experiments and track conversion, revenue per visitor, and user experience.

### 6. Z-score for a customer spending $450

- Mean spending: **$238.23**
- Standard deviation: **$155.94**
- Customer spending: **$450**
- Z-score: **1.36**

**Interpretation:** A $450 spend is 1.36 standard deviations above the sample mean. It is above average, but it does not exceed the notebook's 2-standard-deviation threshold for being labelled significantly above average.

**Business opportunity:** Treat this as an above-average transaction, not proof that the customer is a high-value or VIP customer. Assess repeat purchases, profitability, returns, and customer lifetime value before assigning a customer-value tier.

### 7. Skewness of customer spending

- Classification from notebook: **Right-skewed**

**Interpretation:** A right-skewed distribution has a longer tail toward higher spending values. A smaller number of high-spending observations can raise the mean above the median. This is consistent with the mean of $238.23 being higher than the median of $200.

The notebook displays a histogram with a density curve and reference lines for the mean and median. The exact numerical skewness coefficient is not included in the saved text output.

**Business opportunity:** Consider different approaches for the broad middle of customers and the higher-spending segment. Validate segment size and profitability before directing a larger share of marketing spend toward high spenders.

### 8. Probability of more than five purchases OR spending more than $300

The notebook defines:

- A: customer makes **more than 5 purchases**.
- B: customer spends **more than $300**.

Counts from the notebook:

| Group | Customers |
|---|---:|
| Total customers | 1,000 |
| More than 5 purchases | 255 |
| Spending more than $300 | 280 |
| Both conditions | 139 |

The addition rule is:

**P(A ∪ B) = P(A) + P(B) − P(A ∩ B)**

Result: **0.396 = 39.6%**.

**Interpretation:** 39.6% of customers meet at least one of the two conditions. The overlap is subtracted once to avoid counting customers who meet both conditions twice.

**Business opportunity:** This combined group may be a useful starting point for customer segmentation. Compare its revenue, margin, and future behavior with the rest of the customer base before designing a campaign.

### 9. 95% confidence interval for average customer spending

- Sample mean: **$238.23**
- Sample standard deviation: **$155.94**
- Sample size: **1,000**
- Z-critical value: **1.96**
- Margin of error: **$9.66**
- Lower limit: **$228.57**
- Upper limit: **$247.89**

**Result:** The notebook's 95% z-based confidence interval is **$228.57 to $247.89**.

**Interpretation:** This interval estimates the population mean spending under the method's assumptions. It does not mean that 95% of individual customers spend between these two amounts.

**Method note:** The notebook uses a z-critical value with the sample standard deviation. When the population standard deviation is unknown, a t-interval is generally the standard method. With 1,000 observations, the numerical difference is usually small, but the method should be stated accurately. The estimate also depends on whether the sample represents the customer population of interest.

### 10. Conditional probability and Bayes' theorem for cross-sell conversion

The notebook defines:

- A: customer makes **5 or more purchases**.
- B: customer has a cross-sell conversion rate **greater than 80%**.

The conversion-rate values are stored as decimals, so **0.80 represents 80%**.

Results:

| Probability | Result |
|---|---:|
| P(A) | 0.385 |
| P(B) | 0.135 |
| P(B \| A) | 0.351 = **35.1%** |
| P(A \| B) | 1.000 = **100%** |

**Answer to the client's question:** The probability that a customer who makes at least five purchases has a cross-sell conversion rate above 80% is **35.1%**.

**Bayes' theorem distinction:** The notebook also calculates P(A \| B) = 100%. This is the reverse conditional probability: among customers with conversion above 80%, all have at least five purchases in this dataset. It is not the answer to the original question.

**Business opportunity:** Investigate why only 35.1% of frequent purchasers exceed the 80% conversion threshold. Compare product affinities, offer relevance, recommendation exposure, and customer journeys between higher- and lower-converting frequent purchasers.

## Reproducing the analysis

1. Clone or download this repository.
2. Ensure the customer dataset is available locally.
3. Open the notebook in Jupyter.
4. Update the CSV path in the dataset-loading cell to match your local file location.
5. Run the notebook cells from top to bottom.

Install the required packages if they are not already available:

```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
```

The notebook currently uses a machine-specific absolute Windows path to load the CSV. For a shareable GitHub project, replace that path with a relative path that matches the repository's dataset folder. Do not commit customer-level data to a public repository unless you have permission and have confirmed it contains no personal or confidential information.

## Suggested repository structure

```text
customer-behavior-analysis/
├── README.md
├── Untitled.ipynb
└── data/
    └── ecommerce_data.csv   # include only if permitted
```

## Conclusion

The analysis finds a broad customer age range, average spending of $238.23, a right-skewed spending distribution, and a very strong positive association between time spent on site and purchase count. Around 39.6% of customers meet at least one of the conditions of making more than five purchases or spending more than $300. Among customers making at least five purchases, 35.1% have a cross-sell conversion rate above 80%.

These results provide useful directions for customer segmentation, website optimization, and cross-sell investigation. Further validation over time and controlled experiments are needed before treating these patterns as drivers of business performance.
