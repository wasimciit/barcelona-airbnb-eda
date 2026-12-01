# Barcelona Airbnb Listings: Data Cleaning & Exploratory Data Analysis

A comprehensive, end-to-end analysis of Airbnb listings in Barcelona
using Python. This project focuses on data quality, careful price
interpretation, host-market concentration, listing characteristics,
location, reviews, revenue estimates, and exploratory listing
segmentation.

> **Project type:** Data Cleaning · Exploratory Data Analysis (EDA) ·
> Statistical Analysis · Unsupervised Learning\
> **Data source:** Inside Airbnb --- detailed listings snapshot\
> **Snapshot period:** 17--19 September 2026

------------------------------------------------------------------------

## Project Overview

Airbnb listing data can appear straightforward, but important fields may
be incomplete, inconsistently formatted, or easy to misinterpret. This
project audits and prepares the raw data before exploring the structure
of Barcelona's short-term and longer-stay accommodation market.

The notebook is designed around three practical questions:

1.  **Can the data be trusted?** What is missing, inconsistent, or
    misleading, and how should those issues be handled?
2.  **Who supplies the market?** Is Barcelona's Airbnb supply
    distributed among many small hosts or concentrated among a smaller
    number of large operators?
3.  **What is associated with nightly prices?** How do property size,
    room type, location, amenities, reviews, and licence information
    relate to price?

The analysis emphasizes transparent cleaning decisions and avoids
treating correlation or descriptive patterns as causal evidence.

## Dataset

The project uses the detailed Barcelona listings file from [Inside
Airbnb](https://insideairbnb.com/get-the-data/).

  Attribute                           Description
  ----------------------------------- -----------------------
  Initial observations                15,236 listings
  Initial variables                   90 columns
  Scrape dates                        17--19 September 2026
  Main source file                    `listings.csv.gz`
  Currency identified in quote data   EUR (€)

The notebook reports 13 columns that are completely empty and identifies
additional fields requiring type conversion or interpretation. The raw
dataset is kept unchanged while cleaning is performed on a working copy.

**Important:** The `price` field is a sampled quote price per night, not
necessarily a fixed advertised price or a completed transaction. Quote
lengths differ, and monthly stays can carry substantial discounts. The
project therefore separates short-stay, mid-stay, and monthly quotes
before making price comparisons.

### Obtain the data

Download the Barcelona detailed listings dataset from Inside Airbnb and
place `listings.csv.gz` in the project working directory. The notebook
reads this file directly:

``` python
DATA_PATH = "listings.csv.gz"
raw = pd.read_csv(DATA_PATH, low_memory=False)
```

The dataset is not included in this repository by default. Refer to the
source website for the current data and its terms of use.

## Tools & Technologies

-   **Python** --- core programming language
-   **Pandas** --- data loading, transformation, grouping, and analysis
-   **NumPy** --- numerical operations
-   **Matplotlib** and **Seaborn** --- charts and visual exploration
-   **SciPy** --- statistical tests and non-parametric analysis
-   **Scikit-learn** --- feature scaling, PCA, K-Means clustering, and
    silhouette scoring
-   **Regular expressions (`re`)** --- extraction and cleaning of
    unstructured text
-   **JSON** --- parsing quote and amenities fields

## Workflow

### 1. Raw data audit

-   Checked dataset dimensions, data types, missingness, duplicate IDs,
    duplicate rows, and constant columns.
-   Examined scrape dates and identified fully empty variables.
-   Reviewed missing-value patterns before selecting a treatment.

### 2. Data cleaning and transformation

-   Converted price strings to numeric values and verified the currency
    using quote metadata.
-   Parsed sampled quote dates and created quote-length categories.
-   Removed fully empty, URL, constant, and redundant fields where
    appropriate.
-   Converted text-based Boolean values and date fields to appropriate
    data types.
-   Extracted structured information from bathroom descriptions,
    amenities, and licence text.
-   Checked host and listing fields for logical consistency.

### 3. Missing-data assessment

Missing values were not treated as one uniform problem.

-   **Structural missingness:** For example, listings without reviews
    should not be assigned fabricated review scores.
-   **Group-related missingness:** Missingness was examined across
    relevant listing characteristics.
-   **Missing target values:** Price was not imputed because it is a
    principal outcome of the analysis; filling it would manufacture
    observations.

Price analyses use the available priced listings and apply quote-type
restrictions where needed. Supply-side analyses use the full listing
population.

### 4. Outlier analysis

Used multiple complementary approaches rather than automatically
deleting extreme observations:

-   Robust outlier detection using median and median absolute deviation
    on log-price.
-   Comparisons within room type and quote type.
-   Domain checks for implausible price-per-guest and bedroom-capacity
    combinations.
-   Visual inspection of distributions and relationships.

Extreme listings were investigated and flagged so that unusual market
structure was not hidden by blanket removal.

### 5. Feature engineering

Created analysis-ready variables from raw fields, including quote
categories, cleaned bathroom and bedroom measures, amenity counts,
licence-status categories, and listing/host indicators.

### 6. Exploratory data analysis

The notebook explores:

-   Listing supply by room type and district.
-   Price distributions and short-stay price differences.
-   Price relationships with capacity, bedrooms, bathrooms, amenities,
    and ratings.
-   Host portfolio size and market concentration.
-   Review activity and rating patterns.
-   Availability and estimated revenue.
-   Geographic patterns and licence-status differences.

### 7. Statistical analysis and segmentation

-   Used non-parametric methods for comparisons and associations where
    appropriate.
-   Applied Spearman correlations to examine monotonic relationships.
-   Used Kruskal--Wallis and effect-size interpretation for group
    comparisons.
-   Used chi-square tests and Cramér's V for categorical relationships.
-   Standardized selected listing features, evaluated K-Means solutions
    using silhouette scores, and used PCA to visualize the resulting
    segments.

## Key Findings

The figures below are the results reported by the notebook for this
particular September 2026 snapshot.

### Market composition

-   Entire homes/apartments account for **69.6%** of listings; private
    rooms account for **29.1%**.
-   Eixample and Ciutat Vella together contain approximately **59.7%**
    of listings.
-   The typical listing accommodates 3 guests, has 2 bedrooms, 1
    bathroom, and 28 amenities.

### Price and quote length

-   Median short-stay prices differ by room type: entire homes **€269**,
    hotel rooms **€228**, private rooms **€158**, and shared rooms
    **€57**.
-   Monthly quotes are substantially cheaper per night than short-stay
    quotes. Combining them without adjustment would distort comparisons.
-   For entire homes, Eixample and Ciutat Vella have the highest
    district-level median short-stay prices in the notebook (€297 and
    €280 respectively).

### Property characteristics and price

-   Bathrooms (Spearman ρ = **0.51**), guest capacity (ρ = **0.50**),
    and bedrooms (ρ = **0.49**) show stronger positive associations with
    price than amenity count (ρ = **0.17**) or overall rating (ρ =
    **0.18**).
-   These are associations, not evidence that adding a feature will
    cause a particular price increase.

### Host concentration

-   Approximately **64.8%** of hosts have one listing, but they account
    for only **19.5%** of listings.
-   Hosts with 10 or more listings represent approximately **5.3%** of
    hosts and supply **49%** of listings.
-   The host-level Gini coefficient is **0.62**, indicating a
    concentrated distribution of listing supply.

### Reviews and quality

-   The median review rating is **4.73**, and 40% of rated listings
    score at least 4.8.
-   A perfect score based on one review is not directly comparable with
    a similar score based on many reviews. Review count should be
    considered when interpreting ratings.

### Licence information

-   The notebook classifies **36.8%** of listings as carrying a tourist
    licence (HUTB), **35.9%** as having missing licence information,
    **21.8%** as exempt, and **5.6%** as having other registrations.
-   Licence status is associated with booking patterns and minimum-stay
    requirements.
-   Missing licence information is not proof that a listing is illegal
    or unlicensed.

### Exploratory listing segments

K-Means selected **3 clusters** as the best of the tested solutions (k =
3 to 7) based on silhouette score. The selected solution had a
silhouette score of **0.269**. The notebook describes three broad
groups, including lower-priced monthly-stay listings and a small,
high-price/high-capacity segment.

## Important Interpretation Notes

-   **Snapshot, not a time series:** The data covers 17--19 September
    2026 and cannot establish seasonality or long-term trends.
-   **Quotes are not transactions:** The price field represents a
    sampled quote; actual paid prices are unknown.
-   **Estimated revenue is model-based:** It should not be interpreted
    as verified host income. The notebook notes that unreviewed listings
    may show near-zero estimates.
-   **Missing licence data is ambiguous:** It may reflect exemptions,
    data entry, or scrape timing; it is not evidence of illegality.
-   **Associations are not causation:** The statistical results describe
    relationships in this dataset.
-   **Clusters are exploratory:** A silhouette score of 0.269 indicates
    overlapping groups rather than sharply separated market segments.
-   **Small samples matter:** Some district and amenity comparisons
    involve relatively few listings and should be interpreted
    cautiously.

## Repository Structure

A suggested repository layout:

``` text
barcelona-airbnb-eda/
│
├── barcelona_airbnb_eda.ipynb   # Main analysis notebook
├── README.md                    # Project documentation
├── listings.csv.gz              # Download separately from Inside Airbnb
└── listings_clean.csv.gz        # Generated cleaned dataset (optional)
```

The notebook exports the cleaned dataset as `listings_clean.csv.gz`
after processing and validation.

## Run the Project

### 1. Clone the repository

``` bash
git clone https://github.com/<your-username>/barcelona-airbnb-eda.git
cd barcelona-airbnb-eda
```

### 2. Install dependencies

``` bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

### 3. Download the dataset

Download the Barcelona `listings.csv.gz` file from [Inside Airbnb -- Get
the Data](https://insideairbnb.com/get-the-data/) and place it beside
the notebook.

### 4. Launch Jupyter

``` bash
jupyter notebook
```

Open `barcelona_airbnb_eda.ipynb` and run the cells in order.

## Output

The notebook saves the cleaned data as:

### Price by Room Type and Quote Length
![Price by room type and quote length](images/price_is_a_quote.png)

### Price Missingness
![Price missingness](images/price_missingness.png)

### Outlier Analysis
![Outlier analysis](images/outliers.png)

### Host Concentration
![Host concentration](images/host_concentration.png)

### Geographic Analysis
![Geographic analysis](images/geography.png)

### Licence Analysis
![Licence analysis](images/licences.png)

### Listing Segments
![Listing segments](images/segments.png)

The final validation checks include unique listing IDs, positive
non-missing prices, valid capacity and room fields, plausible
minimum-stay values, review-score bounds, and consistency between review
availability and review scores.

## Future Improvements

Potential extensions identified in the notebook:

1.  Add `calendar.csv.gz` to investigate price seasonality and calendar
    availability.
2.  Add `reviews.csv.gz` for review-text analysis, language patterns,
    and topics in low-rated reviews.
3.  Develop a price prediction model using gradient boosting and explain
    model behavior with SHAP.
4.  Combine listings with neighbourhood GeoJSON boundaries to create a
    choropleth map.

## Author

**Muhammad Waseem**\
Assistant Professor \| Management Sciences \| Data Analytics & Machine
Learning

Research and analytical interests include data science, business
analytics, machine learning, and applied quantitative methods.

------------------------------------------------------------------------

## Acknowledgement

Dataset source: [Inside Airbnb](https://insideairbnb.com/). Please
consult the source website for dataset documentation, update dates, and
applicable terms of use.
