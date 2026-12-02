# BAN200 E-Commerce Review Classification

## Project Overview

This project analyzes customer review text to predict whether a customer will recommend a product.

The project was completed for **BAN200 – Text Mining and Sentiment Analysis**.

## Business Question

**Can the words used in a customer review help predict whether the customer will recommend the product?**

The goal is to determine whether review language can help an e-commerce business identify customer satisfaction, dissatisfaction, product-quality concerns, sizing issues, and other factors that influence recommendation behaviour.

## Dataset

The project uses the **Women’s E-Commerce Clothing Reviews** dataset from Kaggle.

The original dataset contains **23,486 customer reviews**.

Main variables used:

- **Review Text** – written customer review
- **Recommended IND** – target variable
  - `1` = customer recommends the product
  - `0` = customer does not recommend the product

After removing reviews with missing text, **22,641 usable reviews** remained.

Dataset source:  
https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews

## Methodology

The analysis was completed using Python in Google Colab.

Main steps:

1. Data exploration and missing-value analysis
2. Removal of records with missing review text
3. Stratified 80/20 train-test split
4. TF-IDF text feature extraction
5. Multinomial Naive Bayes classification
6. Logistic Regression classification
7. Model evaluation and comparison
8. Analysis of important words associated with recommendations and non-recommendations

## Model Results

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Naive Bayes | 86.38% | 86.88% | 98.19% | 92.19% |
| Logistic Regression | 88.47% | 89.97% | 96.71% | 93.22% |

Logistic Regression produced the stronger overall performance.

### Non-Recommendation Class

| Model | Precision | Recall | F1 Score |
|---|---:|---:|---:|
| Naive Bayes | 80.12% | 32.93% | 46.67% |
| Logistic Regression | 77.49% | 51.22% | 61.67% |

Logistic Regression was substantially better at identifying customers who did not recommend a product.

## Important Words

Words associated with recommendations included:

`love`, `perfect`, `comfortable`, `great`, `fits`, `soft`, `happy`, `comfy`

Words associated with non-recommendations included:

`disappointed`, `returned`, `cheap`, `unflattering`, `bad`, `poor`, `fabric`, `material`

## Limitations

The dataset is imbalanced, with substantially more recommendations than non-recommendations.

Although Logistic Regression performed better than Naive Bayes, it identified only about **51.22% of actual non-recommendations**. This means many dissatisfied customers were still incorrectly classified as recommending the product.

Possible future improvements include class balancing, hyperparameter tuning, alternative text representations, and more advanced language models.

## Tools

- Python
- Google Colab
- Pandas
- Scikit-learn
- TF-IDF
- Multinomial Naive Bayes
- Logistic Regression
- Matplotlib
