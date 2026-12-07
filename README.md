# E-Commerce Customer Segmentation

An end-to-end Data Science project focused on understanding customer purchasing behaviour and identifying meaningful customer groups using RFM analysis and K-Means clustering.

## Project Overview

Customer segmentation helps businesses understand different types of customers, identify purchasing patterns, and develop more effective marketing strategies.

This project uses transactional data from an online retail business to analyse customer behaviour and explore data-driven segmentation techniques.

## Objectives

- Understand the structure and quality of retail transaction data.
- Perform data cleaning and exploratory data analysis.
- Analyse customer purchasing behaviour.
- Develop meaningful customer-level features using RFM analysis.
- Apply K-Means clustering to identify customer groups.
- Evaluate clustering performance using appropriate metrics.
- Visualize customer segments using dimensionality reduction.

## Dataset

**Source:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset contains transactions from a UK-based online retail business.

| Attribute | Details |
|---|---|
| Original records | 541,909 |
| Original columns | 8 |
| Time period | December 2010 – December 2011 |
| Domain | Online Retail / E-commerce |

After data cleaning, the working dataset contained:

- 392,692 transaction records
- 9 columns
- 4,338 unique customers
- 18,532 invoices

**Data consideration:** The analysis retains positive transaction quantities and prices. Therefore, recorded sales are not net of returned transactions.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- SQL
- Jupyter Notebook

## Project Workflow

### 1. Data Inspection
Understanding the dataset, data types, dimensions, missing values, and duplicate records.

### 2. Data Cleaning
Handling missing values, duplicates, and inconsistent transaction records.

### 3. Exploratory Data Analysis (EDA)
Investigating customer purchasing patterns, sales distributions, product trends, and transaction behaviour.

### 4. Feature Engineering
Creating customer-level RFM features:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How frequently a customer purchased.
- **Monetary:** How much a customer spent.

### 5. Customer Clustering
Applying K-Means clustering to the prepared customer features.

Feature preparation includes log transformation and StandardScaler.

The number of clusters is explored using the Elbow Method and Silhouette Score.

### 6. PCA and Visualization
Using Principal Component Analysis (PCA) to reduce dimensionality and visualize customer clusters.

## Preliminary Clustering Evaluation

The following Silhouette Scores were obtained during experimentation:

| Number of clusters (K) | Silhouette Score |
|---|---:|
| 2 | 0.4328 |
| 3 | 0.3365 |
| 4 | 0.3375 |

Among the tested configurations, K=2 produced the highest Silhouette Score.

Further interpretation and validation are important before treating this as the final business segmentation.

## Repository Structure

```text
customer-segmentation-analysis/
│
├── dataset/
│
├── notebooks/
│   ├── 01_Data_Inspection.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_EDA.ipynb
│   ├── 04_Feature_Engineering.ipynb
│   ├── 05_Clustering.ipynb
│   └── 06_PCA_and_Visualization.ipynb
│
├── requirements.txt
└── README.md
```

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/RahulEternal/customer-segmentation-analysis.git
   ```

2. Navigate to the project directory:

   ```bash
   cd customer-segmentation-analysis
   ```

3. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

4. Activate the environment:

   Windows:
   ```bash
   .venv\Scripts\activate
   ```

5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Ensure the dataset is available in the expected location.

7. Open the notebooks folder and execute the notebooks in numerical order.

## Project Status

The core data inspection, cleaning, exploratory analysis, feature engineering, clustering, and visualization workflow has been developed.

Further work will focus on refining cluster interpretation, validating business insights, and improving project presentation.

## Author

**Rahul Agnihotri**

Aspiring Data Scientist | Python | SQL | Data Analysis | Machine Learning

[GitHub Profile](https://github.com/RahulEternal)

---

*This project is developed for practical learning and exploration of customer analytics and unsupervised machine learning.*