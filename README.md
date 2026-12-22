# E-commerce Trading Analytics


I built this project because I was curious about how product visibility and performance across the e-commerce shopping journey, particularly on Product Listing Pages (PLPs) and Product Detail Pages (PDPs), relate to customer engagement and product conversion rates.

I wanted to understand why some products attract a lot of attention but don't translate that interest into purchases, and whether analysing product-level performance could reveal opportunities to improve conversion and trading decisions.

To explore this, I analysed five weeks of product data from an online sportswear store. The brand, product, category and item names are fictional. The dataset includes weekly product page views, add-to-cart events, units sold and revenue for each product, alongside a snapshot of online stock levels.

The goal was to answer practical e-commerce trading questions: Which products and categories generate the most revenue? Which products attract the most views but have relatively low conversion rates or revenue per view? Where do potential drop-offs occur between product views, add-to-cart actions and purchases? Which products are at risk of running out of stock? And what might future sales performance look like based on historical trends?

Through this project, I combined conversion funnel analysis, product performance analysis, inventory monitoring and revenue forecasting to turn raw data into actionable trading insights. Ultimately, I wanted to understand how businesses can use data to make better decisions about product visibility, conversion opportunities, stock availability and overall e-commerce performance.

The full slide deck is in [slides/online-trading-review.pdf](slides/online-trading-review.pdf) and all the calculations are in the [notebook](notebooks/product_funnel_analysis.ipynb).

## What I found

Over five weeks the store made €4.74M from 7.49M product views, so every view earned about €0.63. I used that as the baseline and compared every segment against it.

![Baseline](slides/images/slide-03.png)

I then drilled down from product type to gender, category, sub-category, product family and colourway, checking each funnel step against the site average. Tennis converts best, while Racing and Urban Tech convert worst.

![Sub-categories](slides/images/slide-07.png)

Within the same shoe, the colour that gets the most views is often the one that earns the least per view, which matters for how the listing page is ordered.

![Colourways](slides/images/slide-11.png)

Putting it together, running brings most of the revenue, tennis converts best but is selling through its stock three times faster than the rest of the site, and some products are added to cart but not bought.

![Summary](slides/images/slide-12.png)

A simple linear trend says the next four weeks are worth about €4.4M. Protecting stock and fixing the weak spots in the funnel adds roughly €170k compared with doing nothing.

![Forecast](slides/images/slide-16.png)

To keep track of this every week, I put the KPIs into one Monday view in a fixed order.

![Monday view](slides/images/slide-18.png)

## Contents

- `slides` has the deck as a PDF and each slide as an image.
- `notebooks` has the Python notebook that recalculates every number from the raw export with pandas. The last cell checks 98 figures from the deck and the dashboard, and all of them match.
- `powerbi` has the Power BI report and model, saved as a Power BI project (PBIP) so the files can be read and versioned.
- `data` is empty. The original data is not mine to share, but `data/README.md` lists the columns needed to run everything on your own export.

## The dashboard

1. Summary of revenue, views, conversion and revenue per view
2. Funnel step by step, six linked tables going from product type down to gender, category, sub-category, product family and colourway, each compared with the site average
3. Funnel rates per sub-category
4. Product listing and stock, which products earn the most per view and how many weeks of stock they have left
5. Forecast, a simple linear trend with and without lost sales from stock outs
6. Weekly view, the numbers I would check every Monday
7. Data quality checks and what the data can not tell us
8. Growth and stock checks, revenue from the same products against new and discontinued ones, and a stock grid

## How I measured things

- Add to cart rate is adds to cart divided by product views
- Cart to purchase rate is units sold divided by adds to cart
- Conversion is units sold divided by product views
- Revenue per view is revenue divided by product views
- ASP (average selling price) is revenue divided by units sold
- Sell-through is units sold divided by units sold plus the online stock left
- Weeks of cover is online stock divided by average weekly units sold

To see why revenue changed from one week to another, I split it into views, add to cart rate, cart to purchase rate and price, so each part shows how much it added or took away.

## Running it

For the notebook, put the export in `data/product_sales_export.xlsx`, install pandas, numpy, openpyxl and matplotlib, and run it from the top.

For Power BI, open `powerbi/TradingDashboard.pbip` in Power BI Desktop, go to Transform data and then Edit parameters, set `DataFile` to the full path of your file and refresh.

## Limitations

The export counts units, not orders, so average order value and units per order are not possible. Five weeks is too short to see seasonality, so the forecast is only a direction. Sell-through here uses the stock left at the end of the period, and some teams use stock received instead.
