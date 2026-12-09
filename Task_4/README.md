# Task 4: Text & Sentiment Analysis — Customer Behavior & Segmentation

Sentiment analysis, customer feedback profiling, and app segmentation on `googleplaystore_user_reviews.csv` (`37,427` valid reviews across `865` unique apps) using Python (`pandas`, `numpy`, `matplotlib`, `seaborn`).

## Key Findings

* **Sentiment Breakdown:** **23,998** Positive (`64.1%`), **8,271** Negative (`22.1%`), and **5,158** Neutral (`13.8%`), with an overall mean polarity of **0.18**.
* **Review Length Pattern:** Negative reviews tend to have higher median word counts than neutral reviews, reflecting detailed user feedback around bugs, ads, or friction.
* **Customer Feedback Profiles:** Classified reviews by subjectivity into **Balanced Evaluators** (`20,566`), **Highly Emotional / Expressive** (`9,145`), and **Fact-Driven / Objective** (`7,716`).
* **App Value Segments (`>= 50` reviews, `181` active apps):** **128 Potential Loyalists**, **32 At-Risk**, and **21 Champions** (led in satisfaction by *Hairstyles step by step*, *10 Best Foods for You*, *Fuelio: Gas log & costs*, and *Accounting App - Zoho Books*).

## Visualizations

### Customer Behavior & Polarity Overview
![Customer Behavior Overview](task4_customer_behavior_overview.png)

### Customer Profile & App Segmentation
![Customer Segmentation](task4_customer_segmentation.jpg)

### Top Engaged & Highest Satisfaction Apps
![Valuable Segments](task4_valuable_segments.png)
```[cite: 25, 26, 27, 28]

*(If you upload `task4_customer_segmentation.png` instead of `.jpg`, update that image extension in the README to `.png`.)*
