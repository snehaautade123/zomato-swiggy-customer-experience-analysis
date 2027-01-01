# Model Evaluation Summary

## Model Overview

- **Algorithm:** TF-IDF + One-vs-Rest Logistic Regression
- **Task:** Multi-label complaint classification
- **Complaint categories:** Delivery, Customer Support, Refund & Payment, Food & Order Quality, Pricing & Offers, App & Technical
- **Training data:** 229 manually labelled reviews after the final retraining stage
- **Independent validation set:** 118 manually validated reviews

## Overall Performance

| Metric | Final Score |
|---|---:|
| Micro F1-score | 0.747 |
| Macro F1-score | 0.681 |
| Exact Match Ratio | 0.449 |

## Category-wise F1-score

| Complaint Category | F1-score |
|---|---:|
| Delivery | 0.820 |
| Customer Support | 0.810 |
| Refund & Payment | 0.774 |
| Food & Order Quality | 0.727 |
| Pricing & Offers | 0.653 |
| App & Technical | 0.300 |

## Before and After Retraining

| Metric | Before | After |
|---|---:|---:|
| Micro F1 | 0.726 | 0.747 |
| Macro F1 | 0.671 | 0.681 |
| Exact Match | 0.424 | 0.449 |

## Observations

- Overall model performance improved after adding 29 additional manually validated training examples.
- Delivery and Customer Support achieved comparatively stronger F1-scores.
- App & Technical remained the weakest-performing category.
- Performance improvements were not uniform across all categories.

## Model Limitations and Their Causes

1. **Limited manual training data — Training data limitation**  
   The model was trained using a relatively small manually labelled dataset compared with the full review dataset. This can limit its ability to learn less frequent complaint patterns and generalise to unfamiliar wording.

2. **Lower performance for App & Technical — Model and category-data limitation**  
   App & Technical achieved an F1-score of 0.300, which is considerably lower than the other categories. A possible reason is that technical complaints may be expressed using short, vague or varied wording, making them harder to distinguish using TF-IDF features. Limited or inconsistent examples for this category may also affect learning. This is a possible explanation, not a confirmed cause.

3. **Overlapping complaint categories — Classification limitation**  
   A single review can describe more than one issue, such as a delivery problem followed by poor customer support. This makes multi-label classification more challenging because the model must identify all relevant categories from the same text.

4. **Small independent validation sample — Evaluation limitation**  
   The model was evaluated on 118 manually validated reviews. This provides an initial performance estimate, but the sample is relatively small and may not represent every type of customer complaint. Performance may differ on a larger and more diverse validation dataset.

5. **Google Play review data — Dataset limitation**  
   The dataset contains reviews submitted on Google Play, not feedback from every Zomato or Swiggy customer. Customers who choose to post reviews may have different experiences or motivations from customers who do not post reviews. Therefore, the findings should not be treated as a complete measure of customer satisfaction.

6. **No customer or order history — Dataset limitation**  
   The dataset does not contain customer IDs or linked order histories. Therefore, repeat purchases, customer retention and actual changes in purchasing behaviour cannot be measured.

7. **Historical data period — Dataset limitation**  
   The available reviews cover September 2018 to July 2023. The findings describe this historical period and should not be presented as the current customer experience of either platform.

