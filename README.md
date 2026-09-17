# EDA Final Project — New Car Listings

Exploratory data analysis of new car listings scraped from
[ackodrive.com](https://ackodrive.com/cars/). The project scrapes the car
listing pages, cleans the raw text into typed columns, and explores the data
with univariate, bivariate, and multivariate visualisations.

## Contents

| Path | Description |
| --- | --- |
| `EDA_Final_Project.ipynb` | Scraping, cleaning, and analysis notebook |
| `requirements.txt` | Python dependencies |
| `Project_Dataset.csv` | Cleaned dataset written by the notebook (generated) |

## Dataset

One row per car model, with the columns:

| Column | Description |
| --- | --- |
| `BrandName` | Manufacturer, e.g. `Hyundai` |
| `ModelName` | Model name |
| `Car_model_body_type` | Body type, e.g. `SUV`, `Hatchback` |
| `Seater` | Seating capacity (int) |
| `Variants` | Number of available variants (int) |
| `CarType` | Transmission: `Manual` or `Automatic` |
| `Fuel_Type` | `Petrol`, `Diesel`, `CNG`, `Electric`, or `Hybrid` |
| `Colors` | Number of available colours (int) |
| `Price` | On-road price in rupees (int) |
| `variant_Code` | Variant title shown on the listing card |

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install jupyter
```

## Usage

```bash
jupyter notebook EDA_Final_Project.ipynb
```

Run the cells top to bottom. The notebook

1. scrapes up to `MAX_PAGES` listing pages, stopping early when a page has no
   cars, and sleeps `REQUEST_DELAY_SECONDS` between requests;
2. parses each car card as a unit so every column stays aligned;
3. cleans the raw text (numeric seats, variants, colours, and rupee prices);
4. writes `Project_Dataset.csv` and plots the analysis charts.

To work from the saved dataset instead of re-scraping, skip the scraping cell
and start from the `pd.read_csv("Project_Dataset.csv")` cell.

## Notes on scraping

- The listing site is behind Cloudflare and rejects unsophisticated clients
  with HTTP 403; the scraping cell may need to run from a network/browser
  session that the site accepts.
- The card CSS classes are build-generated hashes and are defined as the
  `CLS_*` constants at the top of the scraping cell. When the site is
  redesigned these constants are the only thing that needs updating.
- Please respect the site's `robots.txt` and terms of use, and keep the request
  delay in place.
