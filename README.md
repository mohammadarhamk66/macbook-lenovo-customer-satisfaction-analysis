# MacBook vs Lenovo Customer Satisfaction Analysis

This project analyses customer satisfaction differences between Apple MacBook and Lenovo laptops using product listing data scraped from Amazon.ae. It was originally completed as part of a university Business Analytics assignment, where it received a Distinction grade.

The project focuses on understanding how product attributes such as price, review count, RAM, storage, and brand relate to customer ratings. The goal was not only to build machine learning models, but also to interpret what the results suggest about customer satisfaction in an e-commerce setting.

## Background and Business Question

Customer ratings and reviews are important signals in online shopping because they influence how buyers compare products before making purchase decisions. In the laptop market, customers may be influenced by brand reputation, product specifications, price, and the number of reviews available.

The main business question was:

**How do MacBook and Lenovo differ in customer satisfaction, and what insights can brands and retailers derive to improve product offerings in the UAE market?**

The analytical question was:

**Which product attributes, including price, RAM, storage, and review count, significantly influence customer satisfaction ratings for MacBook and Lenovo laptops?**

## Dataset

The data was collected from Amazon.ae using Octoparse for academic and learning purposes only. The original scraped files included Apple MacBook and Lenovo laptop listings.

The cleaned dataset includes:

- Product title
- Rating
- Review count
- Price in AED
- Brand
- Storage
- RAM

During preprocessing, non-laptop products such as iPads, chargers, adapters, backpacks, sleeves, and other accessories were removed to keep the analysis focused on laptops only.

## Tools and Technologies

This project was completed using:

- Python
- Jupyter Notebook in Visual Studio Code
- Pandas
- NumPy
- Regular expressions
- Scikit-learn
- Matplotlib
- Octoparse

## Project Structure

```text
macbook-customer-satisfaction-analysis/
├── data/
│   ├── Apple laptop brands.csv
│   ├── Lenovo laptop Brands.csv
│   └── clean_laptops_final.csv
├── notebooks/
│   └── macbook_vs_lenovo_customer_satisfaction_analysis.ipynb
├── visuals/
│   ├── 01_feature_importance_insight.png
│   ├── 02_price_vs_rating_insight.png
│   ├── 03_average_rating_by_brand.png
│   └── 04_average_price_by_brand.png
└── README.md
```

## Methodology

The raw scraped data required significant cleaning before analysis. Price values were converted from text into numeric AED values, review counts were cleaned into integers, and technical specifications such as RAM and storage were extracted from messy text fields using regular expressions.

The dataset also contained unrelated products such as iPads, chargers, adapters, and backpacks, so keyword-based filtering was used to retain only laptop products relevant to the analysis. After cleaning, the Apple and Lenovo datasets were balanced through undersampling to allow a fair comparison between the two brands.

Two machine learning models were applied:

1. **Linear Regression**  
   Used as a baseline model to examine linear relationships between product attributes and customer ratings.

2. **Random Forest Regressor**  
   Used to explore more complex relationships and generate feature importance scores.

Model performance was evaluated using R² and Mean Squared Error (MSE).

## Key Findings

The feature importance analysis showed that price and review count were the strongest predictors of customer satisfaction in this dataset.

Approximate feature importance results:

| Feature | Importance |
|---|---:|
| Price | ~50% |
| Review count | ~34% |
| RAM | ~7% |
| Storage | ~6% |
| Brand | ~3% |

One of the most interesting findings was that brand itself had very low feature importance. This suggests that customer satisfaction was influenced more by product value and customer engagement than by brand identity alone.

The cleaned dataset also showed that Lenovo achieved both a higher average rating and a higher average price than Apple in this sample:

| Brand | Average Rating | Average Price (AED) |
|---|---:|---:|
| Apple | 3.77 | 2,003 |
| Lenovo | 4.03 | 3,125 |

This challenged the assumption that Apple would automatically achieve the strongest customer satisfaction or highest pricing within the dataset.

## Model Results

The Linear Regression model achieved an R² score of approximately **0.165**, meaning it explained around 16.5% of the variation in customer ratings.

The Random Forest model produced a negative R² score, meaning it performed worse than simply predicting the average rating. While this may appear weak from a predictive perspective, it still produced meaningful insight because it suggested that structured product listing variables alone cannot fully explain customer satisfaction.

This indicates that additional factors such as delivery experience, battery life, build quality, after-sales service, long-term usage experience, and review sentiment may strongly influence customer ratings but were not captured in the scraped dataset.

## Visualisations

The project includes four final visualisations:

1. Feature importance analysis  
2. Price vs rating scatter plot  
3. Average rating by brand  
4. Average price by brand  

The charts use a consistent colour system to maintain a clean and professional visual style across the project.

## Limitations

This project has several limitations:

- The dataset was scraped from Amazon.ae and may not represent the full laptop market.
- Customer ratings were heavily concentrated between 4 and 5 stars, reducing variability and making prediction more difficult.
- Some technical specifications had to be extracted from messy product titles and text fields.
- The analysis only used structured listing data and did not include review text or sentiment analysis.
- The dataset was balanced through undersampling, which reduced the total number of observations.
- The results should be interpreted as exploratory rather than as a complete model of customer satisfaction.

## How to Run the Notebook

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/macbook-lenovo-customer-satisfaction-analysis.git
```

2. Open the folder in Visual Studio Code.

3. Create and activate a virtual environment if needed:

```bash
python -m venv .venv
```

4. Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn
```

5. Open the notebook:

```text
notebooks/macbook_vs_lenovo_customer_satisfaction_analysis.ipynb
```

6. Run the notebook cells from top to bottom.

## Reflection

This project helped me practise the full analytics workflow, from handling messy scraped data to building machine learning models and communicating findings through visualisations.

One important lesson from this project was that weak predictive performance can still produce valuable business insight. In this case, the low model performance highlighted that customer satisfaction cannot be fully explained using structured product listing variables alone.

The project also strengthened my understanding of data cleaning, feature extraction using regular expressions, model evaluation, and visual storytelling. It reinforced the importance of questioning assumptions and relying on data-driven findings rather than expected outcomes.