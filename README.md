# B2B Marketplace Data Gathering + EDA Challenge

This project is a mini end-to-end **Data Engineering + Exploratory Data Analysis** solution for collecting and analyzing product/supplier information from public B2B marketplace-style pages.

The implementation focuses on a similar B2B marketplace approach and is designed to be ethical, reproducible, and easy to run locally.

## Objective

The goal is to collect relevant product listing data from B2B marketplaces such as IndiaMART, Alibaba, ExportersIndia, or similar platforms, clean the raw data, and perform EDA to generate useful business insights.

## Selected Product Categories

The project targets three meaningful B2B product categories:

1. Industrial machinery
2. Electronics components
3. Textiles / fabrics

## Data Fields Collected

The crawler attempts to collect:

- Product name
- Category
- Supplier name
- Supplier location
- Price / price range when available
- Minimum order quantity when available
- Product URL
- Data source
- Scraped timestamp

## Project Structure

```text
slooze-data-engineer-challenge/
│
├── README.md
├── requirements.txt
├── data/
│   ├── raw_products.json
│   └── cleaned_products.csv
│
├── src/
│   ├── config.py
│   ├── scraper.py
│   ├── cleaner.py
│   ├── eda.py
│   └── sample_data.py
│
├── notebooks/
│   └── eda.ipynb
│
└── outputs/
    ├── category_distribution.png
    ├── top_regions.png
    ├── price_distribution.png
    └── top_keywords.png
```

## Ethical Crawling Approach

This crawler is intentionally conservative:

- It collects only publicly visible listing data.
- It uses limited page depth.
- It adds delays between requests.
- It does not bypass login pages, CAPTCHA, anti-bot protections, or private APIs.
- It includes fallback sample data so the pipeline remains reproducible if the live site blocks automated requests or changes structure.

## Setup Instructions

### 1. Clone or download the project

```bash
git clone <your-github-repo-link>
cd slooze-data-engineer-challenge
```

Or extract the ZIP file and open the folder.

### 2. Create virtual environment

```bash
python -m venv venv
```

Activate it:

Windows PowerShell:

```bash
venv\Scripts\activate
```

Mac/Linux:

```bash
source venv/bin/activate
```

### 3. Install requirements

```bash
pip install -r requirements.txt
```

### 4. Run the crawler

```bash
python src/scraper.py
```

This creates:

```text
data/raw_products.json
```

### 5. Run ETL / cleaning

```bash
python src/cleaner.py
```

This creates:

```text
data/cleaned_products.csv
```

### 6. Run EDA

```bash
python src/eda.py
```

This creates charts inside:

```text
outputs/
```

## EDA Performed

The EDA covers:

- Dataset size and schema
- Missing value report
- Product count by category
- Top supplier regions
- Price distribution
- Common product keywords
- Basic data quality observations

## Key Insights

1. Supplier/product listings can be grouped by category to understand which product segments are more active.
2. Supplier regions reveal geographical sourcing clusters.
3. Missing price and MOQ values are common quality gaps in B2B marketplace listings.
4. Price values require normalization because marketplaces often use mixed units such as piece, unit, kg, meter, and pack.
5. Keyword analysis helps identify repeated product themes and demand/supply concentration.

## Notes

The crawler selectors are broad and modular because B2B marketplace website structures change frequently. If a target site changes its HTML layout, only the parsing logic in `src/scraper.py` needs to be updated.

## Author

Karthik Varma
