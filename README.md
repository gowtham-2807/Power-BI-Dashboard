NexusGoods E-commerce Power BI Dashboard

Project Overview

This project presents an interactive Power BI dashboard for analyzing NexusGoods e-commerce performance from 2016 to 2018.

The dashboard provides insights into revenue, orders, delivery performance, customer ratings, product categories, regional sales, and payment methods.

The project demonstrates how data analytics and business intelligence tools can be used to monitor e-commerce performance, identify business trends, and support data-driven decision-making.

Tools Used

Microsoft Power BI Desktop

Power Query

DAX (Data Analysis Expressions)

Data Modelling

Microsoft PowerPoint

Dashboard Preview



The dashboard preview is available in the project files.

Key Metrics

Total Revenue

Total Orders

Delayed Orders

Delay Rate

Average Customer Rating

Revenue Growth

Payment Method Distribution

Dashboard Features

Revenue and order KPI cards

Monthly revenue trends

Product-category performance analysis

On-time and delayed-order analysis

Customer-rating analysis

Regional sales comparison

Payment-method analysis

Interactive filters and slicers

Key Insights

The dashboard analysis identified the following findings:

Revenue increased significantly between 2016 and 2018.

Health and beauty was the highest-revenue product category.

Approximately 7.9% of orders experienced delivery delays.

The average customer rating was approximately 4.07 out of 5.

Some product categories recorded higher delivery delays and lower customer ratings.

Revenue Growth and Period Coverage

The dashboard covers the period from 2016 to 2018.

Before interpreting the revenue increase as annual growth, the reporting period for each year must be verified. If any year contains only partial-year data, the comparison may reflect differences in data coverage rather than actual business growth.

For a fair comparison, use equivalent reporting periods or compare monthly revenue trends across the available years.

Data Source and Attribution

Data source: NexusGoods e-commerce dataset.

The dataset is used for portfolio demonstration and business intelligence analysis.

Source attribution and dataset details:

Original dataset name: NexusGoods e-commerce dataset

Original source or provider: [Add the original dataset source and URL]

Dataset download date: [Add download date]

Data coverage: 2016–2018

Data transformation: Power Query

Data analysis and reporting: Power BI

The original dataset source and any applicable license or usage restrictions should be documented before publishing the project publicly.

Data Model

The Power BI dashboard uses a data model to support revenue, order, delivery, customer-rating, and product-category analysis.

The model should document the following:

Source tables and their purposes

Relationships between tables

Primary and foreign keys

Relationship cardinality and filter direction

Date table and reporting period

Any calculated columns and calculated tables

Model Structure

Add the actual Power BI model diagram here.

The model diagram should show the tables, relationships, and key fields used in the dashboard.

DAX Measures

The dashboard uses DAX measures to calculate the key business metrics.

The following are example definitions. Replace the table and column names with the actual names used in your Power BI model.

Total Revenue

Total Revenue =
SUM(Orders[Revenue])

Total Orders

Total Orders =
DISTINCTCOUNT(Orders[Order ID])

Delayed Orders

Delayed Orders =
CALCULATE(
    [Total Orders],
    Orders[Delivery Status] = "Delayed"
)

Delay Rate

Delay Rate =
DIVIDE(
    [Delayed Orders],
    [Total Orders],
    0
)

Average Customer Rating

Average Customer Rating =
AVERAGE(Orders[Customer Rating])

Revenue Growth

Revenue growth should be calculated using equivalent reporting periods.

Revenue Growth % =
DIVIDE(
    [Total Revenue] - [Previous Period Revenue],
    [Previous Period Revenue],
    0
)

The measure [Previous Period Revenue] should be defined according to the actual comparison period used in the dashboard.

KPI Definitions

Metric

Definition

Total Revenue

Sum of revenue from the available order records

Total Orders

Count of distinct order IDs

Delayed Orders

Distinct orders classified as delayed

Delay Rate

Delayed orders divided by total eligible orders

Average Customer Rating

Average of the available customer-rating values

Revenue Growth

Percentage change in revenue compared with the selected prior period

Payment Method Distribution

Distribution of orders or revenue across payment methods

Delay Rate Denominator

The reported delay rate of approximately 7.9% is calculated as:

Delay Rate = Delayed Orders ÷ Total Eligible Orders × 100

The denominator should include all orders with a valid delivery outcome, including on-time and delayed orders.

Orders that are cancelled, still in transit, or missing delivery-status information should be handled consistently and excluded from the denominator if they cannot be classified as on-time or delayed.

Customer Rating Scope

The average customer rating of approximately 4.07 out of 5 represents the average of available customer-rating values included in the analysis.

It should not be interpreted as an average across all customers unless every customer has a valid rating and the calculation is based on distinct customers.

How to Use

Power BI Dashboard

Download the Power BI dashboard file or open the published interactive demo.

Open the .pbix file using Microsoft Power BI Desktop.

Allow the data model to load.

Use the filters and slicers to explore the dashboard.

Select different years, regions, product categories, and payment methods to analyze performance.

Dashboard file status: The Power BI .pbix or .pbip file is not currently included in the project file list. Add the actual file or a working interactive demo link before publishing this project as a downloadable Power BI dashboard.

Data Refresh and Reproducibility

Required Inputs

Document the following inputs required to reproduce or refresh the dashboard:

Original dataset files and their formats

Source file names and locations

Any additional lookup or reference tables

Required date, revenue, order, delivery, rating, and category fields

Power Query transformation steps

Data model relationships and DAX measures

Refresh Steps

Open the Power BI project in Power BI Desktop.

Select Home → Transform data to review the Power Query transformations.

Verify that the source file paths and credentials are valid.

Confirm that the source data contains the required columns and data types.

Select Close & Apply to load the data model.

Select Refresh to update the report using the latest source data.

Validate the KPI results and reporting period after refresh.

Save the updated Power BI file.

If the dashboard is published to Power BI Service, configure the required data source credentials and scheduled refresh settings where applicable.

Project Files

PowerBI_Dashboard.pptx – Project presentation explaining the dashboard and analysis.

Dashboard picture.png – Dashboard preview image.

NexusGoods_Project_Presentation.pptx – Add only if this is a separate presentation file that is also included in the repository.

PowerBI_Dashboard.pbix – Add the actual Power BI Desktop file if available.

README.md – Project documentation.

Dashboard Access

Power BI Desktop file: [Add the actual .pbix file link]

Interactive demo: [Add a working Power BI demo link, if available]

Project presentation: PowerBI_Dashboard.pptx

Dashboard preview: Dashboard picture.png

Limitations

The dashboard uses sample data for learning and portfolio purposes.

Findings are limited to the available data and reporting period.

The 2016–2018 revenue comparison should account for differences in annual data coverage.

The reported 7.9% delay rate depends on the definition of eligible orders and delivery status.

The average customer rating reflects available rating records and may not represent all customers.

The dashboard does not establish the causes of delivery delays or changes in customer satisfaction.

Results may change when the underlying dataset or reporting filters are updated.

Data Disclaimer

This project uses sample data for learning and portfolio purposes.

The analysis is intended to demonstrate Power BI, Power Query, DAX, and data modelling skills. The findings should not be interpreted as verified business performance or financial results.

Author

Gowtham V

Data Analyst | Power BI | SQL | Excel | Quality Analytics
