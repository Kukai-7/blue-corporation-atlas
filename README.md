# Blue Corporation: from regions to a Board decision

*A Power BI sales review that walks a Board from the group total down to the region, the city and back to three decisions.*

**One case, end to end.** Japan's revenue rose 3.7% in FY2018 while units fell 2.5%. One prefecture carries more than its share: Fukushima made 30% of Japan's revenue growth from 23% of its revenue, and inside it three municipalities (Shirakawa, Date and Fukushima City) make 92% of the prefecture's revenue. The Japan page selects Fukushima; its focus page breaks it down by municipality.

![Japan page with Fukushima selected: revenue by prefecture, the volume, mix and price bridge, and the seasonal peak](captures/03_japan.png)

![Fukushima focus page: revenue and growth by municipality](captures/03b_fukushima.png)

**Question.** Blue Corporation sells in the United States, Japan, Germany and Canada. Where did FY2018 growth come from, which regions explain it, and what should the Board approve for FY2019?

**My role.** A team project of four in the MSc Data & Corporate Finance at Audencia (Finance Performance & Predictive Analytics). Each of us presented one country; I built the whole dashboard: the data model, the DAX measures, the page design and the navigation. I presented Japan.

> Blue Corporation is a fictional company. The case data was supplied by the course; the report file is not published here, only captures of it.

## How the report reads: region to country, then back up

| Level | Page | What it answers |
|---|---|---|
| Group | **Overview** | How much did we grow, and which country carried it? |
| Country | **USA, Japan, Germany, Canada** | Was growth volume, mix or price? Which regions sold, which did not? |
| Region | **Focus pages** (Texas, Fukushima, North Rhine-Westphalia, Alberta) | Inside the region that matters most, which cities grow and which fall? |
| Plan | **Forecast** | What does a statistical baseline give for FY2019, and how far is the budget above it? |
| Decision | **Board** | Three decisions, each with its uplift, evidence, main risk and the KPI to track |

Every headline on a page is a DAX measure, so the sentence changes with the data instead of being typed by hand.

## What the data says

All figures in USD, FY2018 against FY2017, computed by the report's own measures.

- **Growth came from the United States, and from mix rather than volume.** Group revenue rose 6.5% to $336.2M while units fell 2.2%. The US contributed 5.9 of the 6.5 points. Across the group, a richer product mix added 7.1 points and price 1.6 points, against −2.2 points of volume.
- **Each country has one region that explains it.** Texas made 15% of US growth from 10% of US revenue. North Rhine-Westphalia holds 62% of German revenue but only 13% of its growth. Alberta delivered 45% of Canada's growth from 29% of its revenue.
- **Japan, my country: thin coverage, concentrated revenue.** Revenue rose 3.7% while units fell 2.5%. Sales are recorded in only 5 of the 43 prefectures in the dataset, and Tokyo, proposed for a pilot, has none. In Fukushima, three municipalities (Shirakawa, Date and Fukushima City) make 92% of the prefecture's revenue.
- **The budget asks for more than the trend.** The statistical baseline gives $350.5M for FY2019 (+4.2%); the sales budget is $356.2M (+5.9%). The $5.7M gap depends on commercial execution, and the Board page splits it into three decisions (US, Japan, Germany) and Canada, which keeps its course.
- **The forecast beats a seasonal-naive benchmark in all four countries** on the 2018 test year, with an average monthly error of 7% to 10% depending on the country.

![Overview page: group growth by country and the volume, mix and price bridge](captures/01_overview.png)

![Board page: three decisions with their uplift, evidence, main risk and KPI](captures/07_board.png)

## Method

- **Data.** 7.2 million sales lines, 4.9 million of them in the four markets, aggregated in Python to 48,832 rows at month × region × brand; totals reconcile to the cent.
- **Model.** A star schema: one sales fact table at month × region × brand, dimensions for date, country, region, city and brand, plus separate tables for the forecast and the backtest. 116 DAX measures in a dedicated table.
- **Volume, mix and price.** Revenue change is split into a volume effect (units at last year's average revenue per unit), a mix effect (list value at constant units) and a price effect (realised revenue against list value). The three add up exactly to the change.
- **Forecast.** The average of a SARIMA model on log revenue and a damped Holt-Winters, trained on 2011 to 2017 and tested month by month on 2018 for each market. The band around it is each market's 2018 error, a typical miss rather than a confidence interval.
- **Design.** A dark theme built for the case, one fixed grid on every page, a single accent colour, and buttons that move from a country to its focus region and back.

## Limits

- **Fictional data.** No conclusion carries over to a real company.
- **The budget is a choice.** FY2019 is the model baseline plus initiative uplifts set by the team; the uplifts are not a model output.
- **List prices are static** in the master data, so list-price increases cannot be separated from discounts.
- **Twelve test months per country.** The backtest says the baseline is better than a naive rule, not that it is accurate for any single month.

## Stack

`Power BI` `Power Query` `DAX`
