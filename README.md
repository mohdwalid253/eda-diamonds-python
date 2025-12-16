# 💎 Diamonds Dataset — Exploratory Data Analysis

## 📑 Table of Contents
- [🎯 Objective](#-objective)
- [📘 Project Description](#-project-description)
- [📊 Dashboard](#-dashboard)
- [💡 Observations and Key Insights](#-observations-and-key-insights)
  - [1. Price Variation with Carat Weight](#1-price-variation-with-carat-weight)
  - [2. Price Differences Across Cut Categories](#2-price-differences-across-cut-categories)
  - [3. Effect of Color and Clarity on Price](#3-effect-of-color-and-clarity-on-price)
  - [4. Strongest Correlated Variables](#4-strongest-correlated-variables)
  - [5. Central Tendency of Diamond Prices](#5-central-tendency-of-diamond-prices)
  - [6. Impact of Carat vs Quality Attributes](#6-impact-of-carat-vs-quality-attributes)
- [✅ Key Insights Summary](#-key-insights-summary)
- [🚀 How to Use](#-how-to-use)
- [👨‍💻 Authors and Contact](#-authors-and-contact)

---

## 🎯 Objective
To perform Exploratory Data Analysis (EDA) on the **Diamonds dataset** to understand how physical and quality attributes such as **carat, cut, color, and clarity** influence diamond pricing.

---

## 📘 Project Description
The **Diamonds dataset** contains information on over **53,000 diamonds**, including their price and various quality measures.  
Each observation represents a single diamond described by:

- **Carat weight**
- **Cut quality**
- **Color grade**
- **Clarity level**
- Physical dimensions (`x`, `y`, `z`)
- Price (USD)

This EDA focuses on identifying key price drivers and understanding how diamond quality affects value.

---


## 📊 Dashboard

| Plot | Description |
|------|--------------|
| ![diamonds_price_carat](images/diamonds_price_carat.png) | Relationship between carat weight and price |
| ![diamonds_price_factors](images/diamonds_price_factors.png) | Price distribution by cut, color, and clarity |
| ![diamonds_corr_heatmap](images/diamonds_corr_heatmap.png) | Correlation heatmap of numeric variables |

---

## 💡 Observations and Key Insights

### 1. Price Variation with Carat Weight
- Diamond price increases sharply as **carat weight increases**.
- The relationship is **non-linear**, with larger diamonds commanding exponentially higher prices.

📊 **Insight:**  
Carat weight is the **single most influential factor** affecting diamond price.

---

### 2. Price Differences Across Cut Categories
- Better cuts (*Ideal*, *Premium*) show **higher median price per carat**.
- Total price overlaps across cuts because lower-quality diamonds often have larger carat sizes.

📊 **Insight:**  
Cut quality affects **value per carat**, not raw price alone.

---

### 3. Effect of Color and Clarity on Price
- Diamonds closer to **color grade D (colorless)** command higher prices per carat.
- **Higher clarity grades** (*IF, VVS1, VVS2*) are priced higher per carat.
- Substantial overlap exists due to carat size dominance.

📊 **Insight:**  
Color and clarity increase **diamond value**, but their effect is secondary to size.

---

### 4. Strongest Correlated Variables
- **Carat** has the strongest correlation with **price**.
- Physical dimensions (`x`, `y`, `z`) also correlate strongly with price.
- `Depth` and `table` show weak correlations.

📊 **Insight:**  
Price is primarily driven by **size-related attributes**.

---

### 5. Central Tendency of Diamond Prices
- Most diamond prices lie between **$1,000 and $5,000**.
- The distribution is **right-skewed**, with a small number of very expensive diamonds.

📊 **Insight:**  
Typical consumer diamonds fall within a moderate price range.

---

### 6. Impact of Carat vs Quality Attributes
- Carat weight has a **stronger impact** on price than cut, color, or clarity.
- When normalized using **price per carat**, quality attributes show clear trends.

📊 **Insight:**  
Carat dominates total price, while cut, color, and clarity refine value.

---

## ✅ Key Insights Summary

| Aspect | Insight |
|------|---------|
| **Primary Price Driver** | Carat weight |
| **Quality Effect** | Cut, color, clarity raise price per carat |
| **Strongest Correlation** | Carat ↔ Price |
| **Price Distribution** | Right-skewed; majority $1k–$5k |
| **True Value Measure** | Price per carat reveals quality impact |

---
```
eda-diamonds-python/
├── README.md
├── notebooks/
│   └── EDA-Diamonds.ipynb
├── images/
│   ├── diamonds_price_carat.png
│   ├── diamonds_price_factors.png
│   └── diamonds_corr_heatmap.png
└── requirements.txt
```
---

## 🚀 How to Use
1. Clone this repository.  
2. Navigate to the `notebook/` folder.  
3. Open the `.ipynb` files using **Jupyter Notebook**.  
4. Explore the jupyter file for deeper analysis.  

---

## 👨‍💻 Author & Contact
**Author:** Mohd Walid Ansari  
**Email:** [walidmohd2532001@gmail.com](mailto:walidmohd2532001@gmail.com)  
**GitHub:** [mohdwalid253](https://github.com/mohdwalid253)   
**LinkedIn:** [Mohd Walid Ansari](https://www.linkedin.com/in/mohdwalidansari/)