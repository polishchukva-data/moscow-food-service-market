# Moscow Food Service Market Analysis

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · Phik · Jupyter Notebook

## Project Overview

This project analyzes the Moscow food service market using data from **Yandex Maps and Yandex Business** collected in summer 2022.

The analysis focuses on the structure of the market, establishment categories, geographic distribution, chain penetration, seating capacity, customer ratings, price levels, and popular chains.

The goal is to identify market characteristics that can support decisions about the **format, location, and pricing strategy of a new food service establishment**.

## Analysis

[View the full Jupyter Notebook](./moscow_food_service_market_analysis.ipynb)

## Dataset

The analysis uses two datasets:

- **`rest_info`** — information about food service establishments, including category, location, opening hours, ratings, chain status, and seating capacity.
- **`rest_price`** — information about price categories, average checks, and coffee prices.

The datasets were collected from **Yandex Maps and Yandex Business** in summer 2022.

The data is loaded directly from the original source URLs in the notebook and is not included in this repository.

## Methodology

The project includes the following stages:

1. Data loading and initial exploration
2. Data preprocessing
3. Missing value and duplicate analysis
4. Feature engineering
5. Exploratory analysis of market structure and location
6. Chain vs. independent establishment analysis
7. Seating capacity and outlier analysis
8. Customer rating analysis
9. Correlation analysis using Phik
10. Analysis of the largest food service chains
11. Average check analysis by administrative district
12. Conclusions and recommendations

## Key Findings

- **Cafes, restaurants, and coffee shops** are the largest establishment categories, with **2,378**, **2,043**, and **1,413 establishments**, respectively.
- **Independent establishments** account for **61.9%** of the sample, while chains account for **38.1%**.
- The **Central Administrative District** contains **2,242 establishments**, representing approximately **26.7%** of the sample.
- Approximately **47.6% of all bars and pubs** in the dataset are located in the Central Administrative District.
- Typical seating capacity ranges from approximately **50 to 86 seats** depending on the establishment category.
- Average customer ratings vary relatively little across categories, ranging from **4.05 to 4.39**.
- **Price category** has the strongest association with customer rating among the selected characteristics, although the relationship is weak (**Phik = 0.22**).
- **Shokoladnitsa** is the largest chain in the sample, with **120 locations**.
- Median average check varies substantially by location, reaching **1,000 RUB** in the Central and Western Administrative Districts and **450 RUB** in the South-Eastern District.

## Recommendations

The analysis suggests that the most important factors to consider when launching a new establishment are:

- **Location and local price levels**
- **Target audience**
- **Competitive environment**
- **Establishment format**
- **Pricing strategy**
- **Seating capacity**

Central and Western districts are characterized by higher typical average checks, while the Central Administrative District also has a high concentration of restaurants, bars, and pubs. A new establishment in these areas would therefore require clear differentiation and careful competitive analysis.

A seating capacity of approximately **50–80 seats** is broadly consistent with the typical capacity observed across most categories.

Price alone should not be treated as the main driver of customer ratings, as the relationship between price category and rating is relatively weak.

## Conclusion

The Moscow food service market is **large, diverse, and highly competitive**. The analysis shows substantial differences across establishment categories, locations, chain penetration, and price levels.

No single factor is sufficient to determine the optimal concept or location. A final investment decision should combine market-level analysis with additional information about **local competitors, customer profiles, rental costs, operating expenses, and the specific product offering**.
