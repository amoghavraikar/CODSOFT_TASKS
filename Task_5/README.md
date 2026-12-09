# Task 5: Web Scraping & Exploratory Analysis

Automated multi-page web scraper and exploratory data analysis built with Python (`requests`, `BeautifulSoup`, `pandas`, `matplotlib`, `seaborn`) on **200 products** scraped across **10 catalog pages** from `books.toscrape.com`.

## Key Findings

* **Dataset & Cleaning:** Extracted **200** product records (`Title`, `Price_GBP`, `Price_Tier`, `Star_Rating`, `In_Stock`, `Page_Number`, `Product_URL`) with **0 missing values** and standardized GBP pricing and numeric star ratings.
* **Price Distribution:** Product prices span **£10.16 to £59.64**, with a mean of **£34.80** and a median of **£35.64**.
* **Price Tiers:** Split into **79 Mid-Range (£20–£40)**, **79 Premium (> £40)**, and **42 Budget (< £20)** items (`21.0%`).
* **Price vs. Rating:** Shows virtually no correlation (**r = 0.017**), with **37 five-star books** (`18.5%`) available—including affordable 5-star options under £20 such as *The Third Wave* (**£12.61**) and *Princess Between Worlds* (**£13.34**).

## Visualization

### Web Scraping Price & Rating EDA
![Web Scraping EDA](task5_web_scraping_eda.png)
