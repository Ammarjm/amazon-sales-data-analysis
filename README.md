<div align="center">

# 📊 Amazon Sales Data Analysis

**End-to-end cleaning, feature engineering and visual exploration of an Amazon product sales dataset.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

</div>

---

## 📌 Overview

Raw e-commerce data is messy: prices stored as text, missing ratings and duplicate rows.
This project turns the Amazon sales dataset into a **clean, model-ready table** and explores how
pricing, discounts and categories relate to customer ratings.

## 🔄 Workflow

```mermaid
flowchart LR
    A[Raw CSV] --> B[Remove duplicates & missing values]
    B --> C[Convert price, discount & rating text to numbers]
    C --> D[Extract main category]
    D --> E[One-hot encoding]
    E --> F[Standardization]
    F --> G[Visual analysis]
```

### 1. Data Cleaning
- Detected and removed duplicate rows
- Handled missing values
- Converted `discounted_price`, `actual_price`, `discount_percentage`, `rating` and `rating_count` from text to numeric
- Removed invalid values created during conversion

### 2. Feature Engineering
- Extracted the **main product category** from the category hierarchy
- Applied **one-hot encoding** to categories
- Standardized numerical features with `StandardScaler`

### 3. Visual Analysis
| Chart | Question answered |
|---|---|
| Scatter: discounted price vs rating | Do cheaper products get better ratings? |
| Scatter: discount % vs rating count | Do bigger discounts attract more reviews? |
| Bar: main category vs average rating | Which categories satisfy customers most? |
| Bar: products per category | How is the catalogue distributed? |
| Histogram: rating distribution | How are ratings spread? |
| Histogram: discount distribution | How aggressive is discounting? |

## 🧰 Tech Stack

Python · Pandas · NumPy · Matplotlib · Scikit-learn · Jupyter Notebook

## 🚀 Getting Started

```bash
git clone https://github.com/Ammarjm/amazon-sales-data-analysis.git
cd amazon-sales-data-analysis
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook task1.ipynb
```

## 👤 Author :

**Ammar Alsabateen** — AI & Machine Learning Engineer
[GitHub](https://github.com/Ammarjm) · [Email](mailto:alsabateenammar@gmail.com)
