# Google Play Store Apps — Market Intelligence & Regulatory Analysis

> A comprehensive market intelligence analysis of 9,659 unique apps on the Google Play Store, combined with sentiment analysis of 37,000+ user reviews.

---

## Project Overview

The Google Play Store hosts over 2.5 million apps and represents one of the most competitive digital marketplaces in the world. This project performs a full end-to-end data analysis to answer the questions developers, product managers, and regulatory analysts actually care about:

- Which categories are oversaturated vs. underserved?
- What separates high-install apps from the long tail?
- Does price, size, or update frequency affect user ratings?
- What do users actually say in reviews — and where is frustration concentrated?
- Can we predict app ratings from metadata alone?

---

## Dataset

| File | Description | Rows | Columns |
|---|---|---|---|
| `googleplaystore.csv` | App metadata scraped from Google Play Store | 10,841 | 13 |
| `googleplaystore_user_reviews.csv` | Translated user reviews with sentiment labels | 64,295 | 5 |

**Source:** Kaggle — [Google Play Store Apps](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

### Main Dataset Columns

| Column | Type | Description |
|---|---|---|
| App | string | Application name |
| Category | string | Category (33 unique values) |
| Rating | float | Average user rating (1.0–5.0) |
| Reviews | string → int | Total number of user reviews |
| Size | string → float | App size (MB/KB) |
| Installs | string → int | Number of installs |
| Type | string | Free or Paid |
| Price | string → float | Price in USD |
| Content Rating | string | Age appropriateness label |
| Genres | string | Detailed genre classification |
| Last Updated | string → datetime | Date of most recent update |
| Current Ver | string | Current app version |
| Android Ver | string | Minimum required Android version |

---

## Tools and Libraries

```
Python 3.10
pandas          — data manipulation and SQL-style queries
numpy           — numerical operations
matplotlib      — all visualizations
seaborn         — statistical plot styling
scikit-learn    — machine learning (Linear Regression, Random Forest, Gradient Boosting)
```

---

## Project Structure

```
google-play-store-apps-analysis/
│
├── googleplaystore.csv                    # Main app metadata dataset
├── googleplaystore_user_reviews.csv       # User reviews + sentiment dataset
├── Google_Play_Store_Apps_Analysis.ipynb  # Complete analysis notebook
└── README.md                              # This file
```

---

## Analytical Workflow

The notebook follows a structured 9-phase pipeline:

| Phase | Description |
|---|---|
| 1 | Data Understanding and Audit |
| 2 | Data Cleaning and Preprocessing |
| 3 | Category and Market Landscape Analysis |
| 4 | Install and Reach Analysis |
| 5 | Monetization and Pricing Analysis |
| 6 | User Sentiment and Review Analysis |
| 7 | SQL-Style Business Intelligence Queries |
| 8 | Key Insights and Business Recommendations |
| 9 | Predictive Modeling — App Rating Regression |

---

## Key Findings

1. **The Play Store is winner-take-all.** Over 56% of apps have fewer than 100K installs. Five social/communication apps account for 5B+ installs combined.

2. **Category volume ≠ user demand.** FAMILY is the most crowded category but ranks 6th in total installs. COMMUNICATION has 3x fewer apps but generates nearly 2x more installs.

3. **App size directly impacts reach.** Apps under 5 MB have significantly higher median install counts — critical for emerging markets like India and Southeast Asia.

4. **Regular updates drive higher ratings.** Apps updated within 3 months average 4.27 stars vs. 4.10 for apps updated 4+ years ago.

5. **Free apps get 100x more installs than paid apps.** The paid model is viable only for niche professional tools with clearly defined ROI.

6. **Ratings are inflated and weakly correlated with installs.** 61.4% of apps are rated 4.0+. The correlation between Rating and Installs is only 0.05.

7. **DATING and MAPS categories have the highest user frustration.** These categories show the largest proportion of negative reviews in the sentiment analysis.

8. **Negative reviews contain more actionable information than positive ones.** Factual negative reviews (low subjectivity, negative polarity) are direct product improvement signals.

9. **EVENTS, ART_AND_DESIGN, and EDUCATION are high-rating, low-competition niches.** Strong user satisfaction meets limited supply — a market entry opportunity.

10. **Metadata alone explains ~15% of rating variance.** The remaining 85% is driven by app quality, UX, and responsiveness — factors not captured in the dataset.

---

## Machine Learning Results

**Target:** App Rating (Regression)  
**Features:** Category, Type, Content Rating, Reviews, Installs, Price, App Size, Update Recency, Min Android Version

| Model | R² Score | MAE | RMSE |
|---|---|---|---|
| Linear Regression | 0.0308 | 0.3358 | 0.4990 |
| Random Forest | 0.1025 | 0.3213 | 0.4802 |
| **Gradient Boosting** | **0.1543** | **0.3098** | **0.4661** |

**Best model:** Gradient Boosting (R²=0.154, MAE=0.310)

The R² of 0.154 is the analytically correct and expected result. App ratings are driven primarily by user experience quality — which metadata cannot capture. The top 3 predictive features were **Number of Reviews**, **Months Since Last Update**, and **App Size (MB)** — all of which directly reflect developer engagement and app accessibility.



## Author

**[Your Name]**  
Data Analyst Intern — Unified Mentor  
[LinkedIn](#) · [GitHub](#)
