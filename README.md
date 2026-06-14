\# S\&P 500 Company Segmentation Using Financial Metrics



\## Project Overview



This project analyzes companies in the S\&P 500 using fundamental financial metrics rather than short-term stock price movements. The goal is to explore whether companies can be segmented into meaningful groups based on size, growth, and operational efficiency.



The analysis uses Python to clean and analyze company-level financial data, apply KMeans clustering, and use a Decision Tree classifier to interpret the clustering results.



\## Business Questions



This project focuses on the following questions:



1\. How do S\&P 500 companies differ across market capitalization, revenue growth, and EBITDA per employee?

2\. Can companies be grouped into segments based on financial characteristics?

3\. Which financial metrics are most important in explaining the clustering results?

4\. How do sector patterns relate to the clustering outcome?



\## Dataset



The dataset contains company-level financial information for S\&P 500 constituents, including:



\* Symbol

\* Company name

\* Sector

\* Market capitalization

\* EBITDA

\* Full-time employees

\* Revenue growth

\* Current price



A derived metric, EBITDA per employee, was created to approximate operational efficiency.



\## Methods



The project follows this workflow:



1\. Data cleaning and feature engineering

2\. Exploratory data analysis

3\. Sector-level financial comparison

4\. KMeans clustering

5\. Cluster summary and interpretation

6\. Decision Tree interpretation of cluster assignments

7\. Limitations and future improvement analysis



\## Key Findings



\* Most S\&P 500 companies fall into one dominant cluster, while smaller clusters capture extreme observations.

\* Market capitalization is the strongest driver of the clustering result.

\* EBITDA per employee and revenue growth provide additional explanatory value, but they have less influence than market capitalization.

\* The clustering result is highly imbalanced, reflecting the skewed nature of company-level financial data.

\* The Decision Tree classifier helps explain the KMeans cluster assignments, but it should not be interpreted as a model for predicting future stock performance.



\## Visualizations



\### Cluster Size Distribution



!\[Cluster Size Distribution](images/cluster\_size\_distribution.png)



The cluster size distribution shows that the initial KMeans clustering result is highly imbalanced. Most companies are assigned to one dominant cluster, while smaller clusters capture extreme observations.



\### Decision Tree Feature Importance



!\[Decision Tree Feature Importance](images/feature\_importance.png)



The feature importance chart shows that market capitalization is the dominant feature in explaining the KMeans cluster assignments. EBITDA per employee and revenue growth provide additional explanatory value.



\### Sector Composition of Cluster 0



!\[Cluster 0 Sector Distribution](images/cluster0\_sector\_distribution.png)



Cluster 0 contains the majority of companies in the dataset, so its sector composition provides the clearest view of the broad S\&P 500 baseline. The distribution is diversified across major sectors, including Technology, Industrials, Healthcare, and Consumer Cyclical.



\## Limitations



This project is exploratory and has several limitations:



\* The dataset is a static snapshot and may become outdated over time.

\* Financial variables such as market capitalization and EBITDA per employee are highly skewed.

\* KMeans is sensitive to scale and outliers.

\* The model does not test whether the clusters are associated with future stock returns.

\* Sector differences may require sector-level normalization in future versions.



\## Future Improvements



Future versions of this project could include:



\* Log transformation or outlier treatment for highly skewed financial variables

\* Sector-level normalization

\* Additional financial metrics such as profit margin, debt-to-equity ratio, ROE, free cash flow, and valuation ratios

\* Validation against future stock returns or risk-adjusted performance

\* Updated financial data from Yahoo Finance or SEC filings



\## Tools Used



\* Python

\* Pandas

\* NumPy

\* Matplotlib

\* Scikit-learn

\* KMeans clustering

\* Decision Tree classifier



\## Project Structure



```text

sp500-company-segmentation/

│

├── README.md

├── requirements.txt

├── notebooks/

│   └── sp500\_company\_segmentation.ipynb

├── images/

│   ├── cluster\_size\_distribution.png

│   ├── feature\_importance.png

│   └── cluster0\_sector\_distribution.png

└── data/

```



\## Conclusion



This project demonstrates how financial metrics can be used to explore company segmentation within the S\&P 500. The results show that market capitalization strongly influences the clustering outcome, while operational efficiency and revenue growth provide additional context.



The project also highlights the importance of interpreting unsupervised learning results carefully, especially when working with skewed financial data.



