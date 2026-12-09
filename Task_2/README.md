# Task 2: Exploratory Data Analysis (EDA) & Statistical Insights

Exploratory data analysis, outlier detection, and business insights on the cleaned Google Play Store dataset (`9,659` unique apps across `17` features).

## Key Findings

* **Rating Distribution:** App ratings cluster between **4.0 and 4.5 stars**, with a mean of **4.19** and a median of **4.30**.
* **Strongest Correlation:** `reviews` and `installs` have a strong positive correlation (**r = 0.63**), showing that high-install apps consistently generate higher user engagement.
* **Outliers (IQR Method):** Identified **491 low-rating outliers** (below `3.25` stars) and **73 paid price outliers** (above `$10.24`, peaking at `$400.00`).
* **Top Categories:** **Family** (`1,877` apps), **Game** (`945` apps, leading total installs with `13.45B`), and **Tools** (`829` apps, `8.10B` installs).
* **Free vs. Paid:** **92.2%** of apps (`8,905`) are Free and achieve **100× higher median installs** (`100,000` vs. `1,000` for Paid apps), while Paid apps (`754`) hold a slightly higher average rating (`4.27` vs. `4.19`).

## Visualizations

### Distributions & Correlation Matrix
![EDA Distributions](task2_eda_distributions.jpg)

### Outlier Detection (Boxplots)
![EDA Outliers](task2_eda_outliers.png)
```
