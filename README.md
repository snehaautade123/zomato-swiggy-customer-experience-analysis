# AI-Powered Customer Experience & Complaint Intelligence: Zomato vs Swiggy

A comparative customer experience analysis using Python, Natural Language Processing, Machine Learning, PostgreSQL and Power BI.

## 1. Project Overview

This project analyses Google Play Store customer reviews of Zomato and Swiggy to understand customer feedback, identify recurring complaint patterns and compare their customer experience.

The project combines NLP and machine learning to classify eligible negative reviews into complaint categories. PostgreSQL is used for structured data storage and business analysis, while Power BI presents the findings through an interactive comparative dashboard.

The goal is to demonstrate how unstructured customer feedback can be transformed into actionable business insights.

## 2. Business Problem

Food delivery platforms receive large volumes of customer feedback in the form of unstructured text reviews. Manually analysing these reviews can make it difficult to identify recurring problems and compare customer complaint patterns.

This project addresses the following business questions:

- How do customer ratings compare between Zomato and Swiggy?
- Which complaint categories are most frequently mentioned?
- Which complaint categories are associated with more severe negative feedback?
- How have customer ratings and complaint patterns changed over time?
- What areas should each platform prioritise for further investigation?

**Business objective:** Identify important customer experience concerns and provide data-backed recommendations for investigation and improvement.

## 3. Dataset Details and Limitations

**Dataset:** Zomato and Swiggy Google Play Store Reviews

**Source:** Kaggle

**Files used:** `zomato.csv` and `swiggy.csv`

**Combined dataset:** Approximately 465,660 reviews.

| Dataset attribute | Details |
|---|---|
| Platforms | Zomato and Swiggy |
| Data type | Google Play Store reviews |
| Time period | September 2018 – July 2023 |
| Columns | 8 |
| Main fields | Rating, review date, review text, developer response, app version and thumbs-up count |

The dataset includes customer ratings and written feedback, allowing both quantitative rating analysis and text-based complaint analysis.

### Dataset limitations

- The data represents Google Play Store reviewers, not the complete customer base of either platform.
- Customer IDs and order histories are unavailable, so individual customer behaviour and repeat purchases cannot be measured.
- The dataset ends in July 2023 and does not represent current customer experience.
- Review text may contain subjective opinions, unclear descriptions and repeated wording.
- The dataset does not establish the actual operational cause of a complaint.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data preparation, text processing and analysis |
| Pandas & NumPy | Data manipulation |
| Scikit-learn | Machine learning and model evaluation |
| TF-IDF | Text feature extraction |
| Logistic Regression | Multi-label complaint classification |
| PostgreSQL | Data storage, validation and SQL analysis |
| Power BI | Interactive dashboard and visualisation |
| Google Colab | Python development environment |

## 5. Data Preparation

The two platform datasets were prepared for combined analysis.

Key preparation activities included:

- Loading and inspecting both review files.
- Standardising column names and data formats.
- Identifying missing values and invalid ratings.
- Converting review dates into a consistent date format.
- Combining Zomato and Swiggy reviews into a common dataset.
- Preparing review text for NLP processing.
- Creating identifiers and fields required for prediction storage and analysis.

The prepared data was used across the Python, PostgreSQL and Power BI workflow.

## 6. NLP and ML Methodology

A multi-label text classification approach was developed to identify complaint categories from customer review text.

### Methodology

1. Review text preprocessing.
2. Manual labelling of selected reviews.
3. TF-IDF vectorisation to convert text into numerical features.
4. One-vs-Rest Logistic Regression for multi-label classification.
5. Prediction of complaint categories for eligible reviews.
6. Storage of predicted categories and related metadata for SQL analysis.

### Complaint categories

1. Delivery
2. Customer Support
3. Refund & Payment
4. Food & Order Quality
5. Pricing & Offers
6. App & Technical

A review may belong to more than one category because a customer can describe multiple problems in the same review.

**Classification scope:** The complaint classification was restricted to eligible 1–2 star reviews with usable review text. Overall rating analysis, however, includes all ratings from 1 to 5 stars.

## 7. Model Evaluation

The model was evaluated using an independent manually validated review sample.

### Evaluation metrics

- Micro F1-score
- Macro F1-score
- Exact Match Ratio
- Category-wise F1-score

### Final evaluation results

| Metric | Final score |
|---|---:|
| Micro F1-score | 0.747 |
| Macro F1-score | 0.681 |
| Exact Match Ratio | 0.449 |

### Category-wise F1-score

| Complaint category | F1-score |
|---|---:|
| Delivery | 0.820 |
| Customer Support | 0.810 |
| Refund & Payment | 0.774 |
| Food & Order Quality | 0.727 |
| Pricing & Offers | 0.653 |
| App & Technical | 0.300 |

The results show stronger classification performance for categories such as Delivery and Customer Support, while App & Technical remains a challenging category.

*Note: F1-scores measure classification performance. Prediction coverage alone should not be interpreted as model accuracy.*

## 8. PostgreSQL Analysis

PostgreSQL was used to store structured review data and predicted complaint categories and to perform business-focused analysis.

The SQL analysis covered:

- Data quality and completeness checks.
- Overall rating comparison.
- Low-rating review distribution.
- Complaint category frequency and share.
- Complaint severity based on rating.
- Multiple complaint categories within a review.
- Common complaint category combinations.
- Year-wise rating and complaint trends.
- Recent-period rating comparisons.
- Identification of complaint areas requiring business attention.

The analysis distinguishes between overall rating metrics and the restricted population used for AI complaint classification.

## 9. Power BI Dashboard

An interactive Power BI dashboard was developed to compare customer feedback and complaint patterns across Zomato and Swiggy.

### Dashboard components

- Overall review and average rating KPIs.
- Low-rating review comparison.
- Rating distribution analysis.
- AI-predicted complaint category distribution.
- Complaint severity analysis.
- Complaint priority comparison.
- Year-wise complaint trends.
- Interactive filters for company, year, rating and category.

The dashboard uses predictions generated in Python and stored in PostgreSQL. The machine learning model does not run live inside Power BI.

## 10. Key Findings and Business Recommendations

### Finding 1: Overall customer ratings

Swiggy recorded a higher low-rating share than Zomato.

- Swiggy: 55.26%
- Zomato: 46.91%

**Recommendation:** Investigate recurring negative feedback, with particular attention to delivery-related complaints for Swiggy.

### Finding 2: Delivery complaints

Delivery was the most frequently identified complaint category for both platforms.

- Swiggy: 47.95%
- Zomato: 41.32%

**Recommendation:** Examine review text for recurring delivery-related issues, such as delays, missing orders and incorrect deliveries. These are areas to investigate, not confirmed causes.

### Finding 3: Customer support complaints

Zomato had a higher customer-support complaint share.

- Zomato: 35.87%
- Swiggy: 28.76%

**Recommendation:** Analyse support-related reviews and developer responses to investigate possible complaint-resolution gaps.

### Finding 4: Recent rating trends

Comparing the two latest 12-month periods:

- Swiggy low-rating share increased from 63.50% to 69.24%.
- Zomato low-rating share decreased from 55.71% to 41.34%.

**Recommendation:** Compare complaint themes across both periods to identify areas that may require further investigation.

*Complaint category percentages are calculated among eligible unlabelled 1–2 star reviews and are multi-label. Overall rating findings use all 1–5 star reviews.*

## 11. Limitations and Future Improvements

### Limitations

- **Dataset coverage:** Google Play Store reviews may not represent the complete customer base.
- **Historical data:** The available data ends in July 2023.
- **No customer-level information:** Repeat purchases, retention and individual customer journeys cannot be measured.
- **Restricted classification scope:** AI complaint predictions cover eligible 1–2 star reviews, not all reviews.
- **Category performance variation:** App & Technical classification has lower F1-score than the other categories.
- **Validation sample size:** The independent validation sample contains 118 manually validated reviews, so results may vary on a larger and more diverse sample.

### Future improvements

- Expand the manually labelled training and validation datasets.
- Improve classification performance for weaker complaint categories.
- Evaluate additional NLP models and compare their performance.
- Include more recent customer reviews.
- Integrate customer and order-level data, where available, to study repeat purchases and retention.
- Explore automated review monitoring and periodic model updates.

---

## Project Workflow

**Google Play Store Reviews → Python & NLP → Machine Learning Predictions → PostgreSQL → Power BI Dashboard**

## Author

**Sneha Autade**

[GitHub](https://github.com/snehaautade123) 

## Project Files

- [Python Notebook](notebooks/Zomato_Swiggy_Customer.ipynb)
- [Model Evaluation Summary](model/model_evaluation_summary.md)
- [Power BI Dashboard (.pbix)](https://github.com/snehaautade123/zomato-swiggy-customer-experience-analysis/releases/tag/v1.0)
- ![Power BI Dashboard](powerbi/dashboard_screenshot.png)
- [Power BI Dashboard (.pbix)](https://drive.google.com/file/d/12PKfefTMkDfX3kfTzLF75U1FlLKVdqyU/view?usp=sharing)
