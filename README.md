# AML Account Clustering

Grouping account owners by their account-holding patterns, using unsupervised
learning in Google Colab. Based on *Introduction to Machine Learning with Python*
by Müller and Guido (O'Reilly).

## Data
`LI-Small_accounts.csv` from IBM Transactions for Anti Money Laundering (synthetic data).
[Dataset on Kaggle](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml)

Data license: CDLA-Sharing-1.0

## Method
1. Build features for each owner (accounts, banks, bank groups, entity type)
2. Log transform, one-hot encoding and standard scaling
3. PCA for visualisation
4. k-means clustering, compared using silhouette scores (k = 4 chosen)

## Results
- 712,688 accounts belonging to 224,931 owners
- Three clusters have few accounts (about 1.3 each) and differ mainly by entity type
- One cluster of 44,533 owners averages 10.7 accounts across 8.65 banks

## Limitations
The data has no transactions or labels in this file, so these clusters
do **not** detect money laundering.

## How to run
Open `aml_account_clustering.ipynb` in Google Colab and choose **Runtime > Run all**.
