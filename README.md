EEX Market Data Scraper

A Python application for downloading historical futures market prices from the European Energy Exchange (EEX) Market Data Hub and exporting the results into a structured Excel workbook.

Features
Download EEX market data directly from the Market Data Hub
Filter by:
Commodity
Power
Gas
Emissions
Other supported commodities
Pricing
Futures
Area
DE
GR
FR
IT
etc.
Product
Base
Peak
Maturity
Month
Quarter
Year
Delivery
Jul-26
Q4-26
Cal-26
etc.
Trading Date
Single date
Date range
Automatically retrieves weekly data
Supports downloading previous weeks
Exports results into Excel
Creates one worksheet per:
Commodity
+
Pricing
+
Product
+
Area

Example sheet names:

Power_Futures_Base_DE
Power_Futures_Peak_DE
Gas_Futures_DE

Each worksheet contains:

Trading Date	Delivery	Month	Quarter	Year	Settlement	Open	High	Low	Volume
Example

For

Commodity:
Power

Pricing:
Futures

Product:
Base

Area:
DE

Output sheet:

Power_Futures_Base_DE
Date	Jul-26	Aug-26	Sep-26	Q4-26	Cal-26
2026-06-01	54.21	54.85	55.17	57.33	59.42
2026-06-02	54.02	54.71	55.02	57.19	59.30

Installation
git clone https://github.com/yourname/eex-market-scraper

cd eex-market-scraper

python -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt
Configuration

The scraper uses a configuration file.

Example:

commodity: Power

pricing: Futures

areas:
  - DE
  - GR

product:
  - Base

maturity:
  - Month
  - Quarter
  - Year

start_date: 2026-01-01

end_date: 2026-06-30
Output
output/
    EEX_Prices.xlsx

Each worksheet represents a unique combination of:

Commodity
Pricing
Product
Area

Rows represent trading dates.

Columns represent delivery contracts.

Future Improvements
Parallel downloads
Incremental updates
Command-line interface
Scheduled execution
Database support (SQLite/PostgreSQL)
Power BI integration
Automatic retry handling
Logging
Docker support
Technologies
Python
Requests
Pandas
OpenPyXL
BeautifulSoup (only if required)
Selenium / Playwright (fallback if API changes)
Disclaimer

This project is intended for educational and analytical purposes. Users should ensure their usage complies with the EEX website Terms of Use.