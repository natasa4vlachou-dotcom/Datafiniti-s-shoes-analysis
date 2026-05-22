# Datafiniti's Shoes Analysis

## Academic overview

This analysis was conducted for academic purposes as part of an exploratory retail data analytics project focusing on women’s footwear products and pricing patterns.

The original dataset, which is the Datafiniti's Product Database, contains a large number of variables related to product descriptions, pricing, availability and retailer metadata. Following an initial preprocessing and cleaning phase, a reduced version of the dataset was created containing only the variables relevant to the scope of the analysis.

The preprocessing stage included:

- removal of unnecessary columns
- handling of missing values
- standardisation of categorical variables
- basic price cleaning and formatting
- currency conversion to EUR
- feature engineering for price segmentation and category analysis

## Project objective

This notebook analyses a women’s shoes product dataset to understand:

- which brands appear most often in the dataset
- how shoe prices are distributed
- which brands have higher or lower average prices
- which colours are most common
- whether colour and brand are related to price differences
- how footwear categories differ across price segments

## Project structure

```text
.
├── notebook/
│   └── datafiniti-s-shoes-analysis.ipynb
├── data/
│   └── raw/
│       └── 7210_1.csv
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Main analysis sections

### 1. Introduction
- Academic overview
- Project objective

### 2. Data Preparation
- Import libraries
- Load dataset
- Dataset overview
- Dataset cleaning
- Currency conversion
- Feature engineering

### 3. Exploratory Data Analysis (EDA)
- Summary KPIs
- Brand analysis
- Price analysis
- Colour analysis
- Category analysis

### 4. Key Findings
- Brand positioning
- Price segmentation
- Colour preferences
- Category trends

### 5. Limitations and Future Work
- Missing values and metadata inconsistencies
- Simplified category extraction
- Currency conversion assumptions
- Future NLP and segmentation extensions

### 6. Conclusion
Final summary of the analytical findings and project outcomes.

## Technologies used

- Python
- pandas
- NumPy
- matplotlib
- seaborn
- requests
- Jupyter Notebook

## Dataset

Dataset source:
https://www.kaggle.com/datasets/ashishpatel26/womens-shoes-prices

## Notes

This project was developed for academic and portfolio purposes.
