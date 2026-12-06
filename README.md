# Amazon Product Data Analysis

Exploratory data analysis (EDA) of an Amazon India product-listings dataset using Python and Pandas. The notebook walks through understanding, cleaning and analysing the data, with a short written interpretation after each graph.

## Dataset

`amazon.csv` has 1,465 rows and 16 columns. The columns used in the analysis are:

| Column | Description |
|---|---|
| `product_id`, `product_name` | Product identifier and title |
| `category` | `\|`-separated category path (211 unique paths, 9 main categories) |
| `discounted_price`, `actual_price` | Prices in rupees (stored as text such as `₹1,099`) |
| `discount_percentage` | Discount as text such as `64%` |
| `rating`, `rating_count` | Average rating and number of ratings |

The remaining columns (reviews, links, user details) are not used in the analysis.

The dataset is not included in this repository. Place your copy of `amazon.csv` in the same folder as the notebook.

## What the notebook covers

1. **Stage 1 - Data understanding:** load the data, inspect head and tail, shape, column names, data types, statistical summaries, unique categories and products, and numerical vs categorical columns.
2. **Stage 2 - Data cleaning:** missing values, duplicates, removing `₹` and `%` symbols, converting price and rating columns to numbers, and stripping whitespace.
3. **Stage 3 - Univariate analysis:** most common category, average and highest rating, lowest price, highest discount, rating and price distributions, and the top 10 most-rated products.
4. **Stage 5 - Multivariate analysis:** price, discount and rating together, category comparisons, high-discount low-rating categories, and correlations.

## Key findings

- Electronics is the largest main category (490 products after de-duplication).
- The average rating is about 4.09, and about 75% of products score 4.0 or higher.
- Prices are heavily right-skewed: the median is about ₹899 while the mean is about ₹3,305.
- Only `discounted_price` and `actual_price` are strongly correlated (r = 0.96). Rating, discount and popularity are largely independent of price.

## Cleaning decisions

- No row is an exact duplicate, but 114 rows repeat a `product_id` (the same product listed under different links). One row per `product_id` is kept for product-level analysis, leaving 1,351 unique products.
- One rating (a stray `|`) and two `rating_count` values are blank. They are converted to missing values and left unfilled.
- Category comparisons only include categories with at least 10 products.

## How to run

Install the requirements:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Then open `Product_Data_Analysis.ipynb` in Jupyter or Google Colab, set `FILE_PATH` in the first code cell if your CSV has a different name or location, and run all cells.

`analysis.py` contains the same code as a plain script.

## Files

- `Product_Data_Analysis.ipynb` - the analysis notebook
- `analysis.py` - the same analysis as a script
- `README.md` - this file
