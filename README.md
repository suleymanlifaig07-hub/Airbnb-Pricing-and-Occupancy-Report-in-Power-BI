# Airbnb Pricing and Occupancy Report in Power BI

## Project Overview

This project analyzes the Seattle Airbnb market to identify pricing patterns, estimated occupancy rates, revenue potential, neighbourhood performance, and potential investment opportunities.

I developed an interactive Power BI dashboard that enables users to compare neighbourhoods, explore property characteristics, analyze monthly trends, and evaluate different pricing scenarios.

## Project Objectives

- Analyze Airbnb pricing and occupancy patterns.
- Evaluate neighbourhood-level performance.
- Identify potential investment opportunities.
- Understand the relationship between property characteristics, pricing, and occupancy.
- Analyze monthly trends and potential seasonality.
- Evaluate the impact of price changes on estimated revenue.
- Provide actionable, data-driven recommendations for investors.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- Data Cleaning & Transformation
- Exploratory Data Analysis
- Data Visualization
- What-if Analysis

## Dataset Overview

The project uses historical Seattle Airbnb data covering January 4, 2016, to January 2, 2017.

| Dataset | Description |
|---|---|
| listings.csv | Property characteristics, prices, neighbourhoods, room types, reviews, and geographical coordinates |
| calendar.csv | Daily listing availability and pricing information |
| Date Table | Custom date dimension created for time-based analysis |

## Project Workflow

1. Data Import & Data Quality Assessment
2. Data Cleaning & Transformation
3. Data Modeling
4. DAX Measures & KPI Development
5. Dashboard Development
6. Interactive Features & What-if Analysis
7. Business & Investor Insights

## Data Cleaning & Transformation

During the data preparation process, I:

- Identified 459,028 missing values in the calendar price column, representing approximately 33% of its records.
- Cleaned and transformed price columns.
- Assigned appropriate data types.
- Removed unnecessary columns from the listings dataset, retaining 20 relevant columns.
- Created an `IsBooked` column based on daily availability.
- Created a dedicated Date Table for time-based analysis.
- Organized DAX measures into a separate Measures Table.

## Data Modeling

I developed a star schema-based data model using the following tables:

- Listings — Dimension Table
- Calendar — Fact Table
- Date — Dimension Table
- Measures — Dedicated Measures Table

The data model supports neighbourhood-level, property-level, and time-based analysis.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Estimated Revenue Potential | $59.42M |
| Median Listing Price | $100 |
| Estimated Occupancy Rate | 33% |
| Highest Neighbourhood Median Price | $174 |
| Highest Neighbourhood Occupancy Rate | 54.67% |

## Dashboard Features

### Neighbourhood Performance Analysis

- Neighbourhood-level pricing and occupancy comparison
- Active listings and estimated revenue analysis
- Top 5 and Bottom 5 neighbourhoods
- Conditional formatting
- Interactive slicers

### Monthly Trends Analysis

- Monthly median price trends
- Monthly estimated occupancy trends
- Monthly estimated revenue analysis
- Seasonal performance comparison

### Property Characteristics Analysis

- Price distribution by room type
- Occupancy analysis by room type
- Price band analysis
- Instant booking analysis
- Relationship between reviews and occupancy

### Investment Analysis

- High-value investment neighbourhood identification
- Median price and occupancy benchmarks
- What-if pricing analysis
- Dynamic TOPN analysis
- Geographical visualization

### Interactive Functionality

- Drill-through pages
- Cross-page slicers
- Bookmarks
- Conditional formatting
- Dynamic TOPN measures
- What-if parameters
- Interactive map visualization

The map uses geographical coordinates to display neighbourhoods, with bubble size representing listing count and color representing median listing price.

## Key Findings

### Broadway — High Revenue and Market Size

Broadway generated approximately $6.51M in estimated revenue, supported by 397 active listings and a 38% estimated occupancy rate.

Despite having a median listing price of $100, its large listing base contributes to its strong overall revenue performance.

### South Lake Union — Revenue per Listing

South Lake Union recorded the highest estimated occupancy rate at 54.67%.

Although its total estimated revenue was approximately $689K, its estimated revenue per listing was significantly higher than Broadway.

| Metric | Broadway | South Lake Union |
|---|---:|---:|
| Estimated Revenue | $6.51M | $689K |
| Active Listings | 397 | 27 |
| Revenue per Listing | $16,400 | $25,519 |

South Lake Union generated approximately 56% more estimated revenue per listing than Broadway.

### Price Segment Opportunities

North Beach/Blue Ridge recorded approximately 99% estimated occupancy in the Budget and Standard price categories.

Pinehurst recorded approximately 98% estimated occupancy in the Premium category.

These segments may represent potential investment opportunities, although listing counts and availability limitations should be evaluated before drawing stronger conclusions.

### Belltown — Pricing and Revenue Performance

Belltown recorded:

- Median Listing Price: $139
- Estimated Occupancy Rate: 37%
- Estimated Revenue Potential: $5.29M

### Wallingford — Revenue Despite Lower Occupancy

Despite an estimated occupancy rate of 29% and a median listing price of $100, Wallingford generated approximately $2.79M in estimated revenue.

This demonstrates why total revenue should be evaluated alongside listing count, pricing, and occupancy.

### Monthly Trends

July 2016 recorded peak performance across the analyzed monthly indicators:

- Median Price: $115
- Estimated Occupancy Rate: 37%
- Estimated Revenue Potential: $5.6M

Revenue and occupancy generally declined after July, suggesting potential seasonal patterns within the observed period.

## What-if Analysis

I developed a dynamic pricing simulation to evaluate how price changes could affect estimated revenue while keeping occupancy constant.

| Metric | Result |
|---|---:|
| Base Estimated Revenue | $59.42M |
| Price Adjustment | +20% |
| Adjusted Estimated Revenue | $71.30M |
| Estimated Revenue Impact | +$11.88M |

This analysis represents a hypothetical pricing scenario rather than a revenue forecast, as changes in customer demand and occupancy are not modeled.

## Investor Insights

### 1. Investment Location Selection

South Lake Union may be worth further investigation due to its high estimated occupancy rate and estimated revenue per listing.

### 2. Market Size vs. Revenue Efficiency

Investors should evaluate revenue per listing alongside total neighbourhood revenue rather than relying exclusively on overall market size.

### 3. Price Segment Opportunities

North Beach/Blue Ridge and Pinehurst may offer opportunities within specific price categories, subject to further validation of listing counts and availability patterns.

### 4. Seasonal Pricing Strategy

Property owners could investigate higher pricing strategies during stronger summer months and alternative strategies during lower-performing periods.

### 5. Pricing Optimization

Dynamic pricing scenarios can help investors evaluate potential revenue changes before implementing pricing strategies.

## Methodological Decisions & Limitations

- Approximately 33% of calendar price values are missing.
- Estimated revenue is calculated using listing prices rather than daily calendar prices.
- Unavailable dates are treated as booked nights for analytical purposes.
- Unavailable dates may also represent dates blocked by property owners.
- Median prices are used to reduce the influence of extreme values.
- The dataset covers approximately one year, limiting long-term seasonal analysis.
- Some property and price categories may contain a small number of listings.
- What-if analysis assumes constant occupancy.
- Property acquisition costs, operating expenses, and taxes are not included.
- Estimated revenue does not represent actual revenue, net profit, or ROI.
- Historical data should not be interpreted as current market conditions.

## Dashboard Preview

Dashboard screenshots and the data model are available in the `screenshots` directory.

## Repository Structure

```text
Airbnb-Pricing-and-Occupancy-Report-in-Power-BI/
│
├── dataset/
│   ├── listings.csv
│   └── calendar.csv
│
├── screenshots/
│   ├── Dashboard screenshots
│   └── Data model screenshot
│
├── Airbnb_Report.pbix
├── note.md
└── README.md
```

## Skills Demonstrated

- Data Quality Assessment
- Data Cleaning & Transformation
- Star Schema Modeling
- DAX Measure Development
- KPI Development
- Statistical Interpretation
- Exploratory Data Analysis
- Interactive Dashboard Development
- Geographical Analysis
- Scenario Analysis
- Business Insight Generation
- Data Storytelling
- Analytical Problem Solving

## Conclusion

This project demonstrates my ability to transform raw data into an interactive analytical solution using Power BI.

Through data preparation, modeling, DAX calculations, visualization, and analytical interpretation, I identified pricing patterns, neighbourhood performance differences, potential seasonal trends, and investment opportunities.

The dashboard provides a structured framework for comparing Airbnb market performance and supporting preliminary, data-driven investment decisions.
