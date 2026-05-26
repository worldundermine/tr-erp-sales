# ERP Sales — Semantic Model Documentation

**Generated:** 2026-05-26  
**Source:** ERP Sales.pbip  
**Company:** TalkingRain Beverage Company

---

## Overview

This semantic model powers ERP sales reporting for TalkingRain Beverage Company. It supports analysis of sales orders, budget vs. actuals performance, customer and product dimensions, warehouse locations, and on-time-in-full (OTIF) delivery metrics.

The model uses a hub-and-spoke architecture with **Sales** and **OTIF** as the two primary fact tables, connected to shared dimension tables for customers, items, locations, dates, and sales territories.

---

## Model Statistics

| Object | Count |
|---|---|
| Tables | 19 |
| Columns | 233 |
| Measures | 105 |
| Relationships | 21 |
| Active relationships | 20 |
| Inactive relationships | 1 |
| Bidirectional filters | 1 |

---

## Table of Contents

1. [Tables](#tables)
2. [Measures](#measures)
3. [Relationships](#relationships)
4. [Model Architecture Notes](#model-architecture-notes)

---

## Tables

### Fact Tables

#### Sales

**Columns:** 45 total — 17 visible, 28 hidden  
**Measures:** 0

**Visible columns:**

| Column | Data type |
|---|---|
| Order Number | string |
| Address Location ID | string |
| Country Region ID | string |
| State | string |
| City | string |
| Zip Code | string |
| Costco Region | string |
| Order Pool | string |
| Is Completely Shipped | boolean |
| Order Shipment Status' = ``` | string |
| Ship-to Location' = | string |
| PRO Number | string |
| Confirmed Shipment Date | dateTime |
| Customer Location Key | string |
| 1C_ReceivedFilter = ``` | string |
| Sales Origin | string |
| Inventory Transaction ID | string |

**Hidden columns (28):** `Company`, `Sales Order Status Description`, `Customer Account Number`, `Document Number`, `Order Date`, `Requested Delivery Date`, `Shipment Date`, `Accounting Date`, `Delivery Mode`, `Warehouse ID`, `Sales Order Personnel Number`, `Product Number`, `Quantity Ordered`, `Quantity Invoiced`, `Pallet Quantity`, `Gross Weight`, `Sales Amount`, `Cost Amount`, `External Document Number`, `Company Customer`, `Customer State`, `City State`, `SOURCE`, `Sales Quantity 12pk`, `Sales Quantity`, `Sales Source`, `Open Order Amount`, `Open Order Cost Amount`


#### OTIF

**Columns:** 31 total — 16 visible, 15 hidden  
**Measures:** 23

**Visible columns:**

| Column | Data type |
|---|---|
| Carrier Name | string |
| Delivery Date | dateTime |
| Sales Order Number | string |
| City | string |
| State | string |
| Country Region ID | string |
| Shipping Destination | string |
| Requested Receipt Date | dateTime |
| Confirmed Receipt Date | dateTime |
| Shipment Date | dateTime |
| Shorted Order Text Flag | string |
| On Time Flag | int64 |
| TR Nav Location ID | string |
| Delivery Mode | string |
| Confirmed Shipment Date | dateTime |
| Company Customer | string |

**Hidden columns (15):** `Actual Delivery Date`, `Line Gross Weight`, `Order Gross Weight`, `Delivery Date Delta`, `Accounting Date`, `Customer Account Number`, `Warehouse ID`, `Product Number`, `Original Ordered Quantity`, `Ordered Quantity`, `Sales Quantity`, `Delta`, `Shorted Order Flag`, `Shipped Quantity`, `Customer State`


#### Budget

**Columns:** 7 total — 0 visible, 7 hidden  
**Measures:** 0

**Hidden columns (7):** `Date`, `Company Customer`, `Budget_Quantity`, `Customer State`, `Ship-to State`, `Customer Number`, `Budget_Gross_Sales`


### Date Tables

#### Dates

**Columns:** 31 total — 30 visible, 1 hidden  
**Measures:** 0

**Visible columns:**

| Column | Data type |
|---|---|
| Date | dateTime |
| Day of Week Name | string |
| Day of Week | int64 |
| Is Current Year | boolean |
| Is Current Month | boolean |
| Month Short Name | string |
| Month Number | int64 |
| Month Name | string |
| Year Month Number | int64 |
| Quarter Number | int64 |
| Quarter Name | string |
| Year Quarter Number | int64 |
| Year Quarter Name | string |
| Week Number | int64 |
| Week Name | string |
| Week Key | string |
| Year Filter | string |
| Year Month Name | string |
| Year Number | int64 |
| Month Start | dateTime |
| Year Week Name | string |
| Month End Closed Status | string |
| Is Weekday | boolean |
| Weekdays in Month | int64 |
| Month End | dateTime |
| Current Month Filter' = ``` | string |
| Month Filter | string |
| Date Filter | string |
| Day = DAY(Dates[Date]) | string |
| Day name short' = LEFT(Dates[Day of Week Name],3) | string |

**Hidden columns (1):** `Period`


#### Dates-Entry

**Columns:** 10 total — 0 visible, 10 hidden  
**Measures:** 0

**Hidden columns (10):** `Entry_Date`, `Month`, `Day of Month`, `Entry_Date_Dupe`, `Is Weekday`, `Weekdays in Month`, `Month Start`, `Month End`, `Month Number`, `Year`


#### Dates-Shipment

**Columns:** 3 total — 0 visible, 3 hidden  
**Measures:** 0

**Hidden columns (3):** `Year = year('Dates-Shipment'[Shipment Date])`, `Month = format('Dates-Shipment'[Shipment Date],"mmm")`, `Shipment Date`


#### Dates-Requested Delivery

**Columns:** 3 total — 0 visible, 3 hidden  
**Measures:** 0

**Hidden columns (3):** `Year`, `Month`, `Requested Delivery Date`


### Dimension Tables

#### Customers

**Columns:** 29 total — 28 visible, 1 hidden  
**Measures:** 0

**Visible columns:**

| Column | Data type |
|---|---|
| Domestic/International | string |
| Company | string |
| Country Code | string |
| Customer Name | string |
| Company Customer | string |
| Customer Account Number | string |
| Customer | string |
| Department | string |
| Cost Tracking | string |
| Delivery Mode | string |
| Customer Group | string |
| Sales Currency Code | string |
| On Hold Status | string |
| Customer Since | dateTime |
| Payment Terms | string |
| Payment Method | string |
| Email | string |
| Phone Number | string |
| Website | string |
| Order Priority | int64 |
| Address | string |
| Address Building Complement | string |
| Zip Code | string |
| City | string |
| State | string |
| Region | string |
| Payment Cash Discount | string |
| Employee Responsible | string |

**Hidden columns (1):** `Customer Search' =`


#### Items

**Columns:** 37 total — 37 visible, 0 hidden  
**Measures:** 0

**Visible columns:**

| Column | Data type |
|---|---|
| UPC | string |
| Cases per Pallet | double |
| Is Club Item | boolean |
| Is Variety Pack | boolean |
| Pack Type | string |
| Product Number | string |
| Product Description | string |
| Product Name | string |
| Search Name | string |
| Case UPC | string |
| Base UPC | string |
| Item Group | string |
| Item Group Description | string |
| Cost Group Description | string |
| Unit Volume | double |
| Gross Weight | double |
| Units Per Pack | double |
| Case Equivalent | double |
| Product Line | string |
| Product Line Description | string |
| Flavor Name | string |
| Flavor ID | string |
| Unit Of Measure | string |
| Country Of Origin Code | string |
| Best Before (Days) | int64 |
| Shelf life Period (Days) | int64 |
| Purchase Price | double |
| Purchase Lead Time Period (Days) | int64 |
| Sales Lead Time Period (Days) | int64 |
| Inventory Lead Time (Days) | int64 |
| Minimum Purchase Order Quantity | double |
| Minimum Sales Order Quantity | double |
| Minimum Inventory Order Quantity | double |
| Product Lifecycle Status | string |
| Sub-Product Line | string |
| Item Search' = | string |
| Category | string |


#### Locations

**Columns:** 12 total — 10 visible, 2 hidden  
**Measures:** 0

**Visible columns:**

| Column | Data type |
|---|---|
| State | string |
| City | string |
| Warehouse ID | string |
| Warehouse Name | string |
| Location Type | string |
| Street | string |
| Parent Warehouse ID | string |
| Parent Warehouse Name | string |
| Parent Warehouse | string |
| Warehouse | string |

**Hidden columns (2):** `Zip Code`, `Warehouse ID Sort`


#### Sales Zones

**Columns:** 9 total — 6 visible, 3 hidden  
**Measures:** 0

**Visible columns:**

| Column | Data type |
|---|---|
| Sales Zone | string |
| Sales Subregion | string |
| Sales Sub-area | string |
| Business Unit | string |
| Customer Account Number | string |
| Customer Group | string |

**Hidden columns (3):** `Customer State`, `BU for Map`, `Ship-to State`


#### Ship To Address

**Columns:** 8 total — 7 visible, 1 hidden  
**Measures:** 0

**Visible columns:**

| Column | Data type |
|---|---|
| Ship-to Name | string |
| Street | string |
| City | string |
| State | string |
| Zip Code | string |
| Country Code | string |
| Ship-to Code | string |

**Hidden columns (1):** `Customer Location Key`


### Bridge Tables

#### Month Start Bridge

**Columns:** 1 total — 0 visible, 1 hidden  
**Measures:** 0

**Hidden columns (1):** `Month Start`


#### Sales Order Bridge

**Columns:** 1 total — 0 visible, 1 hidden  
**Measures:** 0

**Hidden columns (1):** `Order Number`


### Support / UI Tables

#### Measure Selector

**Columns:** 2 total — 1 visible, 1 hidden  
**Measures:** 0

**Visible columns:**

| Column | Data type |
|---|---|
| Option | string |

**Hidden columns (1):** `Sort`


#### Time Series Selector

**Columns:** 1 total — 0 visible, 1 hidden  
**Measures:** 0

**Hidden columns (1):** `Option`


#### VisualControl

**Columns:** 1 total — 0 visible, 1 hidden  
**Measures:** 0

**Hidden columns (1):** `HideBudget`


#### Last Refresh

**Columns:** 1 total — 0 visible, 1 hidden  
**Measures:** 0

**Hidden columns (1):** `Date Last Refreshed`


#### _Measures

**Columns:** 1 total — 0 visible, 1 hidden  
**Measures:** 82

**Hidden columns (1):** `Dummy`


---

## Measures

**Total:** 105 measures across `_Measures` (82) and `OTIF` (23).

### Sales Metrics

#### `Avg Revenue per 12pk Equivalent` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0.00;(\$#,0.00);\$#,0.00`  

```dax
DIVIDE(
CALCULATE(
SUM(Sales[Sales Amount]),
Sales[Sales Order Status Description] <> "Open order"
),
CALCULATE(
SUM(Sales[Sales Quantity 12pk]),
Sales[Sales Order Status Description] <> "Open order"
)
)
dataType: string
summarizeBy: none
sourceColumn: [Column]
mode: import
source = Row("Column", BLANK())
```


#### `Avg Revenue per Case`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0.00;(\$#,0.00);\$#,0.00`  

```dax
DIVIDE(
CALCULATE(
SUM(Sales[Sales Amount]),
Sales[Sales Order Status Description] <> "Open order"
),
CALCULATE(
SUM(Sales[Sales Quantity]),
Sales[Sales Order Status Description] <> "Open order"
)
)
```


#### `On Order` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0`  

```dax
CALCULATE (
[Total Sales Quantity],
ALL(Dates),
'Sales'[Sales Order Status Description] = "Open order"
)
```


#### `Order Count`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0`  

```dax
DISTINCTCOUNT('Sales'[Order Number])
```


#### `Order Count Open`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0`  

```dax
CALCULATE(
[Order Count],
Sales[Sales Order Status Description] = "Open order"
)
```


#### `Order Count Shipped`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0`  

```dax
DISTINCTCOUNT('Sales'[Document Number])
```


#### `Total Cost Amount`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0;(\$#,0);\$#,0`  

```dax
CALCULATE(
SUM(Sales[Cost Amount]),
Sales[Sales Order Status Description] <> "Open order"
)
```


#### `Total Cost Amount Entered Today`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0;(\$#,0);\$#,0`  

```dax
VAR today = [PST_Today]
VAR result =
CALCULATE(
[Total Cost Amount],
USERELATIONSHIP(Sales[Order Date], Dates[Date]),
'Sales'[Order Date] = today
)
RETURN result
```


#### `Total Cost Amount Open`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0;(\$#,0);\$#,0`  

```dax
CALCULATE(
SUM('Sales'[Open Order Cost Amount]),
Sales[Sales Order Status Description] = "Open order"
)
```


#### `Total Cost Amount Ship this Month`

**Table:** `_Measures`  **Complexity:** Complex  

```dax
VAR today = [PST_Today]
VAR startShip = CALCULATE(MIN('Dates'[Month Start]), 'Dates'[Date] = today)
VAR endShip = CALCULATE(MAX('Dates'[Month End]), 'Dates'[Date] = today)
VAR result =
CALCULATE([Total Cost Amount], 'Sales'[Order Date] = today && 'Sales'[Shipment Date] >= startShip && 'Sales'[Shipment Date] <= endShip)
//    + CALCULATE([Total Cost Amount Open], 'Sales'[Order Date] = today && 'Sales'[Shipment Date] >= startShip && 'Sales'[Shipment Date] <= endShip)
RETURN result
```


#### `Total Gross Weight`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0`  

```dax
SUM(Sales[Gross Weight])
```


#### `Total Pallet Quantity`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0`  

```dax
SUM(Sales[Pallet Quantity])
```


#### `Total Profit Amount`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `\$#,0;(\$#,0);\$#,0`  

```dax
[Total Sales Amount]-[Total Cost Amount]
```


#### `Total Quantity Invoiced`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0`  

```dax
SUM(Sales[Quantity Invoiced])
```


#### `Total Sales Amount`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0;(\$#,0);\$#,0`  

```dax
CALCULATE(
SUM(Sales[Sales Amount]),
Sales[Sales Order Status Description] <> "Open order"
)
```


#### `Total Sales Amount Entered Today`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0;(\$#,0);\$#,0`  

```dax
VAR today = [PST_Today]
VAR result =
CALCULATE(
[Total Sales Amount],
USERELATIONSHIP(Sales[Order Date], Dates[Date]),
'Sales'[Order Date] = today
)
RETURN result
```


#### `Total Sales Amount Open`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0;(\$#,0);\$#,0`  

```dax
CALCULATE(
SUM('Sales'[Open Order Amount]),
Sales[Sales Order Status Description] = "Open order"
)
```


#### `Total Sales Amount Ship this Month`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0;(\$#,0);\$#,0`  

```dax
VAR today = [PST_Today]
VAR startShip = CALCULATE(MIN('Dates'[Month Start]), 'Dates'[Date] = today)
VAR endShip = CALCULATE(MAX('Dates'[Month End]), 'Dates'[Date] = today)
VAR result =
CALCULATE(
[Total Sales Amount],
'Sales'[Order Date] = today
&& 'Sales'[Shipment Date] >= startShip
&& 'Sales'[Shipment Date] <= endShip
)
RETURN result
```


#### `Total Sales Quantity`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0`  

```dax
SUM(Sales[Sales Quantity])
```


#### `Total Sales Quantity 12pk Equivalent`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0`  

```dax
SUM(Sales[Sales Quantity 12pk])
```


#### `Total Sales Quantity 12pk Equivalent Entered Today`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0.0`  

```dax
VAR today = [PST_Today]
VAR result =
CALCULATE(
[Total Sales Quantity 12pk Equivalent],
USERELATIONSHIP(Sales[Order Date], Dates[Date]),
'Sales'[Order Date] = today
)
RETURN result
```


#### `Total Sales Quantity 12pk Equivalent Open`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0`  

```dax
CALCULATE(
[Total Sales Quantity 12pk Equivalent],
Sales[Sales Order Status Description] = "Open order"
)
```


#### `Total Sales Quantity 12pk Equivalent Ship this Month`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0`  

```dax
VAR today = [PST_Today]
VAR startShip = CALCULATE(MIN('Dates'[Month Start]), 'Dates'[Date] = today)
VAR endShip = CALCULATE(MAX('Dates'[Month End]), 'Dates'[Date] = today)
VAR result =
CALCULATE(
[Total Sales Quantity 12pk Equivalent],
'Sales'[Order Date] = today
&& 'Sales'[Shipment Date] >= startShip
&& 'Sales'[Shipment Date] <= endShip
)
RETURN result
```


#### `Total Sales Quantity Entered Today`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0`  

```dax
VAR today = [PST_Today]
VAR result =
CALCULATE(
[Total Sales Quantity],
USERELATIONSHIP(Sales[Order Date], Dates[Date]),
'Sales'[Order Date] = today
)
RETURN result
```


#### `Total Sales Quantity Open`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
CALCULATE(
[Total Sales Quantity],
Sales[Sales Order Status Description] = "Open order"
)
```


#### `Total Sales Quantity Ship this Month`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0`  

```dax
VAR _today = [PST_Today]
VAR startShip = CALCULATE(MIN('Dates'[Month Start]), 'Dates'[Date] = _today)
VAR endShip = CALCULATE(MAX('Dates'[Month End]), 'Dates'[Date] = _today)
VAR result =
CALCULATE(
[Total Sales Quantity],
'Sales'[Order Date] = _today
&& 'Sales'[Shipment Date] >= startShip
&& 'Sales'[Shipment Date] <= endShip
)
RETURN result
```


### Budget Metrics

#### `Budget Quantity`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0`  

```dax
CALCULATE ( SUM ( 'Budget'[Budget_Quantity] ), 'Sales'[Company Customer] )
```


#### `Budget Sales`

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `\$#,0.###############;(\$#,0.###############);\$#,0.###############`  

```dax
VAR CurrentYear =
SELECTEDVALUE('Dates'[Year Number])
VAR IsMonthLevel =
ISINSCOPE('Dates'[Month Number])
-- One row per date (month), with its monthly budget once
VAR MonthTable =
SUMMARIZE(
FILTER(
ALL(Budget),
YEAR(Budget[Date]) = CurrentYear
),
Budget[Date],
"MonthBudget", MAX(Budget[Budget_Gross_Sales])
)
RETURN
IF(
IsMonthLevel,
-- Month-level: avoid double counting within the month
MAX(Budget[Budget_Gross_Sales]),
-- Total-level: sum each month once
SUMX(MonthTable, [MonthBudget])
)
```


### Measure Toggle (dynamic switching)

#### `Budget`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
IF(
SELECTEDVALUE(VisualControl[HideBudget]) = TRUE()
&& [Selected Measure] = "Revenue",
BLANK(),
SWITCH(
[Selected Measure],
"Case Qty", [Budget Quantity],
"12-Pk Equiv", BLANK(),
"Revenue", [Budget Sales]
)
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Budget (LY)`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
CALCULATE ([Budget], SAMEPERIODLASTYEAR('Dates'[Date]))
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Budget Gauge Max` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
CALCULATE([Budget], 'Dates'[Is Current Year]) *1.15
```


#### `Sales`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH([Selected Measure],
"Case Qty", [Total Sales Quantity],
"12-Pk Equiv", [Total Sales Quantity 12pk Equivalent],
"Revenue", [Total Sales Amount]
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales (Calendar Visual)`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH([Selected Measure],
"Case Qty", COALESCE([Total Sales Quantity],0),
"12-Pk Equiv", COALESCE([Total Sales Quantity 12pk Equivalent],0),
"Revenue", COALESCE([Total Sales Amount],0)
)
```


#### `Sales (LY)`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
CALCULATE ([Sales], SAMEPERIODLASTYEAR('Dates'[Date]))
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales Entered Today`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
VAR result =
SWITCH([Selected Measure],
"Case Qty", [Total Sales Quantity Entered Today],
"12-Pk Equiv", [Total Sales Quantity 12pk Equivalent Entered Today],
"Revenue", [Total Sales Amount Entered Today]
)
RETURN IF(ISBLANK(result), 0, result)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales Formatted`

**Table:** `_Measures`  **Complexity:** Simple  

```dax
FORMAT([Day],0) & UNICHAR(10) & UNICHAR(10) & FORMAT([Sales (Calendar Visual)], "#,##0")
```


#### `Sales Open`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH([Selected Measure],
"Case Qty", [Total Sales Quantity Open],
"12-Pk Equiv", [Total Sales Quantity 12pk Equivalent Open],
"Revenue", [Total Sales Amount Open]
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales Ship this Month`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
VAR result =
SWITCH([Selected Measure],
"Case Qty", [Total Sales Quantity Ship this Month],
"12-Pk Equiv", [Total Sales Quantity 12pk Equivalent Ship this Month],
"Revenue", [Total Sales Amount Ship this Month]
)
RETURN IF(ISBLANK(result), 0, result)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales YoY Delta`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
[Sales] - [Sales (LY)]
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales YoY Pct`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
DIVIDE([Sales YoY Delta], [Sales (LY)])
```


#### `Sales to Budget Ratio`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
DIVIDE([Sales], [Budget])
```


#### `Sales to Budget Variance`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
[Sales] - [Budget]
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Selected Measure` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
IF(HASONEVALUE('Measure Selector'[Option]), SELECTEDVALUE('Measure Selector'[Option]), "Case Qty")
```


### Cumulative / YTD

#### `Budget (LY) (cumulative)`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
VAR yearStart = STARTOFYEAR('Dates'[Date])
RETURN
CALCULATE (
[Budget (LY)],
ALLSELECTED('Dates'),
'Dates'[Date] >= yearStart,
'Dates'[Date] <= MAX ('Dates'[Date])
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Budget (cumulative)`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
VAR yearStart = STARTOFYEAR('Dates'[Date])
RETURN
CALCULATE (
[Budget],
ALLSELECTED('Dates'),
'Dates'[Date] >= yearStart,
'Dates'[Date] <= MAX ('Dates'[Date])
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales (LY) (cumulative)`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
VAR yearStart = STARTOFYEAR('Dates'[Date])
RETURN
CALCULATE (
[Sales (LY)],
ALLSELECTED('Dates'),
'Dates'[Date] >= yearStart,
'Dates'[Date] <= MAX ('Dates'[Date])
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales (cumulative)`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
VAR yearStart = STARTOFYEAR('Dates'[Date])
RETURN
CALCULATE (
[Sales],
ALLSELECTED('Dates'),
'Dates'[Date] >= yearStart,
'Dates'[Date] <= MAX ('Dates'[Date])
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales YoY Delta (cumulative)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
[Sales (cumulative)] - [Sales (LY) (cumulative)]
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales YoY Pct (cumulative)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
DIVIDE([Sales YoY Delta (cumulative)], [Sales (LY) (cumulative)])
```


#### `Sales to Budget Ratio (cumulative)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
DIVIDE([Sales (cumulative)], [Budget (cumulative)])
```


#### `Sales to Budget Variance (cumulative)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
[Sales (cumulative)] - [Budget (cumulative)]
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


### Time Series Toggle

#### `Budget (TS)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH([Selected Time Series],
"Cumulative", [Budget (cumulative)],
"Monthly", [Budget]
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales (LY) (TS)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH([Selected Time Series],
"Cumulative", [Sales (LY) (cumulative)],
"Monthly", [Sales (LY)]
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales (TS)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH(
[Selected Time Series],
"Cumulative", [Sales (cumulative)],
"Monthly", [Sales]
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales YoY Delta (TS)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH([Selected Time Series],
"Cumulative", [Sales YoY Delta (cumulative)],
"Monthly", [Sales YoY Delta]
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Sales YoY Pct (TS)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
SWITCH([Selected Time Series],
"Cumulative", [Sales YoY Pct (cumulative)],
"Monthly", [Sales YoY Pct]
)
```


#### `Sales to Budget Ratio (TS)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
SWITCH([Selected Time Series],
"Cumulative", [Sales to Budget Ratio (cumulative)],
"Monthly", [Sales to Budget Ratio]
)
```


#### `Sales to Budget Variance (TS)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH([Selected Time Series],
"Cumulative", [Sales to Budget Variance (cumulative)],
"Monthly", [Sales to Budget Variance]
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Selected Time Series` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
IF(HASONEVALUE('Time Series Selector'[Option]), SELECTEDVALUE('Time Series Selector'[Option]), "Monthly")
```


### Entered Sales (order entry tracking)

#### `Entered Sales` *(hidden)*

**Table:** `_Measures`  **Complexity:** Complex  

```dax
IF(ISFILTERED('Dates-Entry'[Entry_Date]) = FALSE,
CALCULATE([Sales], FILTER('Dates-Entry', 'Dates-Entry'[Entry_Date] = [PST_Today])),
[Sales]
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Entered Sales (LM)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Complex  

```dax
VAR monthEnd = EOMONTH([PST_Today], -1)
VAR monthStart = CALCULATE(MIN('Dates-Entry'[Month Start]), 'Dates-Entry'[Entry_Date] = monthEnd)
RETURN
CALCULATE(
[Entered Sales],
ALLSELECTED('Dates-Entry'),
'Dates-Entry'[Entry_Date] >= monthStart
&& 'Dates-Entry'[Entry_Date] <= monthEnd
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Entered Sales (LY)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
CALCULATE([Entered Sales],  SAMEPERIODLASTYEAR('Dates-Entry'[Entry_Date]))
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Entered Sales (TM)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Complex  

```dax
VAR monthEnd = [PST_Today]
VAR monthStart = CALCULATE(MIN('Dates-Entry'[Month Start]), 'Dates-Entry'[Entry_Date] = monthEnd)
RETURN
CALCULATE(
[Entered Sales],
ALLSELECTED('Dates-Entry'),
'Dates-Entry'[Entry_Date] >= monthStart
&& 'Dates-Entry'[Entry_Date] <= monthEnd
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Entered Sales Avg (LM)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
DIVIDE([Entered Sales (LM)], [Weekdays (LM)])
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Entered Sales Avg (TM)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
DIVIDE([Entered Sales (TM)], [Weekdays (TM)])
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Entered Sales Card Title` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
IF(ISFILTERED('Dates-Entry'[Entry_Date]) = FALSE,
"Entered Today",
IF(HASONEVALUE('Dates-Entry'[Entry_Date]) = FALSE,
"Entered Multiple Days",
"Entered " & FORMAT(SELECTEDVALUE('Dates-Entry'[Entry_Date]), "mm/dd/yy")
)
)
```


#### `Entered Sales Cumulative` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
CALCULATE(
[Entered Sales],
ALLSELECTED('Dates-Entry'),
'Dates-Entry'[Entry_Date] >= DATE(2025,1,1) && 'Dates-Entry'[Entry_Date] <= MAX('Dates-Entry'[Entry_Date])
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Entered Sales Cumulative (LY)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
CALCULATE(
[Entered Sales (LY)],
ALLSELECTED('Dates-Entry'),
'Dates-Entry'[Entry_Date] >= DATE(2025,1,1) && 'Dates-Entry'[Entry_Date] <= MAX('Dates-Entry'[Entry_Date])
)
SWITCH([Selected Measure],
"Case Qty", "#,0",
"12-Pk Equiv", "#,0",
"Revenue", "$,0"
)
```


#### `Entered Sales Page Title` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
IF(ISFILTERED('Dates-Entry'[Entry_Date]) = FALSE,
"Orders Entered Today",
IF(HASONEVALUE('Dates-Entry'[Entry_Date]) = FALSE,
"Orders Entered Multiple Days",
"Orders Entered " & FORMAT(SELECTEDVALUE('Dates-Entry'[Entry_Date]), "mm/dd/yy")
)
)
```


#### `Weekdays (LM)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `0`  

```dax
VAR monthEnd = EOMONTH([PST_Today], -1)
VAR monthStart = CALCULATE(MIN('Dates-Entry'[Month Start]), 'Dates-Entry'[Entry_Date] = monthEnd)
RETURN
CALCULATE(
COUNTROWS('Dates-Entry'),
FILTER(
'Dates-Entry',
'Dates-Entry'[Is Weekday] = TRUE
&& 'Dates-Entry'[Entry_Date] >= monthStart
&& 'Dates-Entry'[Entry_Date] <= monthEnd
)
)
```


#### `Weekdays (TM)` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  **Format:** `0`  

```dax
VAR monthEnd = [PST_Today]
VAR monthStart = CALCULATE(MIN('Dates-Entry'[Month Start]), 'Dates-Entry'[Entry_Date] = monthEnd)
RETURN
CALCULATE(
COUNTROWS('Dates-Entry'),
FILTER(
'Dates-Entry',
'Dates-Entry'[Is Weekday] = TRUE
&& 'Dates-Entry'[Entry_Date] >= monthStart
&& 'Dates-Entry'[Entry_Date] <= monthEnd
)
)
```


### Selected Values (slicer context)

#### `Selected Business Unit` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
VAR SelectedZone =
SELECTEDVALUE('Sales Zones'[Business Unit])
RETURN
IF ( ISBLANK ( SelectedZone ), "(Multiple)", SelectedZone )
```


#### `Selected Customer Group` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
VAR SelectedChannel =
SELECTEDVALUE( 'Customers'[Customer Group] )
RETURN
IF ( ISBLANK ( SelectedChannel ), "(Multiple)", SelectedChannel )
```


#### `Selected Sales Zone` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
VAR SelectedZone =
SELECTEDVALUE('Sales Zones'[Sales Zone])
RETURN
IF ( ISBLANK ( SelectedZone ), "(Multiple)", SelectedZone )
```


#### `Selected State` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
VAR SelectedZone =
SELECTEDVALUE('Sales'[State])
RETURN
IF ( ISBLANK ( SelectedZone ), "(Multiple)", SelectedZone )
```


### Utility Measures

#### `Dynamic Header`

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH(
[Selected Measure],
"Case Qty", "Total Case Qty",
"12-Pk Equiv", "Total 12‑Pk Equivalent",
"Revenue", "Total Revenue",
"Value"
)
```


#### `Info Icon` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
unichar(128712)
```


#### `Last Refresh:` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
FORMAT(MAX('Last Refresh'[Date Last Refreshed]), "mm/dd/yy hh:nn AM/PM") & " PST"
```


#### `PST_Today` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `mm/dd/yyyy`  

```dax
DATE(YEAR(UTCNOW() - 8 / 24), MONTH(UTCNOW() - 8 / 24), DAY(UTCNOW() - 8 / 24))
```


#### `Refresh Schedule:` *(hidden)*

**Table:** `_Measures`  **Complexity:** Simple  

```dax
"Report is refreshed hourly between 5AM - 8PM PST"
```


#### `Sales TS Label` *(hidden)*

**Table:** `_Measures`  **Complexity:** Moderate  

```dax
SWITCH(
[Selected Measure],
"Revenue", "Sales Pending",
"Case Qty", "Sales",
"12-Pk Equiv", "Sales",
"Sales"
)
```


### OTIF Measures

#### `Case Fulfillment`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
EXTERNALMEASURE("Case Fulfillment", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: 36570b4a-2349-40ff-bef6-d4c319dc8902
dataCategory: Uncategorized
```


#### `Day`

**Table:** `_Measures`  **Complexity:** Simple  **Format:** `#,0`  

```dax
SUM(Dates[Day])
```


#### `Final Quantity`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Final Quantity", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: 663f1a8d-00a3-4bbd-93e0-69430ccfe023
dataCategory: Uncategorized
```


#### `Gross Weight`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0.0`  

```dax
EXTERNALMEASURE("Gross Weight", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: bb191848-2771-4b03-8084-9c5ceea60ec1
dataCategory: Uncategorized
```


#### `In Full %`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
EXTERNALMEASURE("In Full %", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: 8c6072a5-b48b-4374-a2d8-f1fb38fa3530
dataCategory: Uncategorized
```


#### `In Full Quantity` *(hidden)*

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("In Full Quantity", INTEGER, "DirectQuery to AS - OTIF")
sourceLineageTag: b6aea5d5-901b-4fb4-afc9-ba3aad91c167
dataCategory: Uncategorized
```


#### `Initial Order Quantity` *(hidden)*

**Table:** `OTIF`  **Complexity:** Complex  **Format:** `mm/dd/yyyy`  

```dax
if (isblank([Initial Quantity]), [Total Sales Quantity],[Initial Quantity])
dataType: dateTime
sourceLineageTag: 09375224-d8bd-4c0c-a942-83c87516a72c
dataCategory: Uncategorized
summarizeBy: none
sourceColumn: Actual Delivery Date
dataType: string
sourceLineageTag: 0c2fa6fb-29fa-4804-916a-f9989b45d64b
dataCategory: Uncategorized
summarizeBy: none
sourceColumn: Carrier Name
dataType: dateTime
sourceLineageTag: 73b18791-ca8a-4f1f-94ae-e5a70372b7df
dataCategory: Uncategorized
summarizeBy: none
sourceColumn: Delivery Date
dataType: double
sourceLineageTag: a344b6c1-2ff9-42b7-9897-18953bf6c886
dataCategory: Uncategorized
summarizeBy: none
sourceColumn: Line Gross Weight
dataType: double
sourceLineageTag: d701a809-0eb4-4f73-a3cc-52f8f73cb62c
dataCategory: Uncategorized
summarizeBy: none
sourceColumn: Order Gross Weight
dataType: int64
sourceLineageTag: 0df2ef9d-8c8f-4781-8447-f1a67c874776
data
// ... (truncated)
```


#### `Initial Quantity` *(hidden)*

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Initial Quantity", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: a9adf31d-1afb-45b9-8741-ffde64ac1acb
dataCategory: Uncategorized
```


#### `Initial-Final Qty Delta` *(hidden)*

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Initial-Final Qty Delta", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: 731b4a3f-6984-4486-a940-58ad3d86431c
dataCategory: Uncategorized
```


#### `Not On Time Quantity`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Not On Time Quantity", INTEGER, "DirectQuery to AS - OTIF")
sourceLineageTag: 8592e0f4-0e15-421c-9cc9-73d775560815
dataCategory: Uncategorized
```


#### `OTIF %`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
EXTERNALMEASURE("OTIF %", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: 28ad4628-674d-4b35-a3a6-717e4d12382e
dataCategory: Uncategorized
```


#### `OTIF Count` *(hidden)*

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("OTIF Count", INTEGER, "DirectQuery to AS - OTIF")
sourceLineageTag: d01e69a0-5906-4d8e-9700-00bd60b56511
dataCategory: Uncategorized
```


#### `OTIF Order Count`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Order Count", INTEGER, "DirectQuery to AS - OTIF")
sourceLineageTag: db0e9aaa-e8ba-4929-886f-1ddd8d852009
dataCategory: Uncategorized
```


#### `On Time %`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0.0%;-#,0.0%;#,0.0%`  

```dax
EXTERNALMEASURE("On Time %", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: 474c84e9-8f45-4874-9fa5-569d0c77d879
dataCategory: Uncategorized
```


#### `On Time Quantity` *(hidden)*

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("On Time Quantity", INTEGER, "DirectQuery to AS - OTIF")
sourceLineageTag: c3200ef7-b770-4a4e-a434-bba5884ad71a
dataCategory: Uncategorized
```


#### `Orders In Full`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Orders In Full", INTEGER, "DirectQuery to AS - OTIF")
sourceLineageTag: 695bfb67-27cb-431d-bce1-10a69963a3fa
dataCategory: Uncategorized
```


#### `Orders Not In Full`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Orders Not In Full", INTEGER, "DirectQuery to AS - OTIF")
sourceLineageTag: 636fc8bb-301d-48ac-88a9-ce0dd31c6317
dataCategory: Uncategorized
```


#### `Short Quantity`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Short Quantity", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: 8271b4a9-b9e2-4bcb-9941-f1247ff00361
dataCategory: Uncategorized
```


#### `Short Quantity Flag` *(hidden)*

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `"""TRUE"";""TRUE"";""FALSE"""`  

```dax
EXTERNALMEASURE("Short Quantity Flag", BOOLEAN, "DirectQuery to AS - OTIF")
sourceLineageTag: 815f2bc2-1527-48b5-9e7e-7448ef78318f
dataCategory: Uncategorized
```


#### `Substitute Quantity`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Substitute Quantity", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: ee8660a8-e149-420c-b1d7-828aa8b90d0a
dataCategory: Uncategorized
```


#### `Total Line Gross Weight`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0.0`  

```dax
EXTERNALMEASURE("Total Line Gross Weight", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: df053b26-a70c-4361-ba67-2a9e23f9e087
dataCategory: Uncategorized
```


#### `Total Ordered Quantity`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Total Ordered Quantity", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: b0bf283c-9fb1-450d-b19f-ce8315eadc46
dataCategory: Uncategorized
```


#### `Total Sales Quantity 2` *(hidden)*

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Total Sales Quantity", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: e38aa958-ac75-4666-9cf3-2b87cb7ace7a
dataCategory: Uncategorized
```


#### `Total Shipped Quantity`

**Table:** `OTIF`  **Complexity:** Simple  **Format:** `#,0`  

```dax
EXTERNALMEASURE("Total Shipped Quantity", DOUBLE, "DirectQuery to AS - OTIF")
sourceLineageTag: 15c30427-5e3a-42c8-8d00-946ff7cabd24
dataCategory: Uncategorized
```


---

## Relationships

| From Table | From Column | → | To Table | To Column | Active | Direction |
|---|---|---|---|---|---|---|
| Sales | Accounting Date | → | Dates | Date | ✓ | Single → |
| Sales | Product Number | → | Items | Product Number | ✓ | Single → |
| Sales | Warehouse ID | → | Locations | Warehouse ID | ✓ | Single → |
| Sales | Order Date | → | Dates-Entry | Entry_Date | ✓ | Single → |
| Budget | Company Customer | → | Customers | Company Customer | ✓ | Single → |
| Sales | Company Customer | → | Customers | Company Customer | ✓ | Single → |
| Sales | Order Date | → | Dates | Date | ✗ | Single → |
| Sales | Shipment Date | → | Dates-Shipment | Shipment Date | ✓ | Single → |
| Sales | Requested Delivery Date | → | Dates-Requested Delivery | Requested Delivery Date | ✓ | Single → |
| Budget | Customer State | → | Sales Zones | Customer State | ✓ | Single → |
| Sales | Customer State | → | Sales Zones | Customer State | ✓ | Single → |
| Dates | Month Start | → | Month Start Bridge | Month Start | ✓ | Both ↔ |
| Budget | Date | → | Month Start Bridge | Month Start | ✓ | Single → |
| OTIF | Accounting Date | → | Dates | Date | ✓ | Single → |
| OTIF | Product Number | → | Items | Product Number | ✓ | Single → |
| OTIF | Sales Order Number | → | Sales Order Bridge | Order Number | ✓ | Single → |
| Sales | Order Number | → | Sales Order Bridge | Order Number | ✓ | Single → |
| OTIF | Warehouse ID | → | Locations | Warehouse ID | ✓ | Single → |
| OTIF | Customer State | → | Sales Zones | Customer State | ✓ | Single → |
| OTIF | Company Customer | → | Customers | Company Customer | ✓ | Single → |
| Sales | Customer Location Key | → | Ship To Address | Customer Location Key | ✓ | Single → |

---

## Model Architecture Notes

### Dual fact tables
`Sales` and `OTIF` are independent fact tables sharing dimension tables (Customers, Items, Locations, Sales Zones). They are linked via `Sales Order Bridge`, enabling cross-table analysis by order number.

### Multiple date tables
Four date dimensions support different date types on sales orders:

| Date Table | Linked to | Via Column | Notes |
|---|---|---|---|
| `Dates` | Sales | Accounting Date (active) | Primary date table |
| `Dates` | Sales | Order Date (inactive) | Use USERELATIONSHIP() to activate |
| `Dates-Entry` | Sales | Order Date | Order entry / entered sales analysis |
| `Dates-Shipment` | Sales | Shipment Date | Shipment date analysis |
| `Dates-Requested Delivery` | Sales | Requested Delivery Date | Requested delivery analysis |

### Budget bridge
`Month Start Bridge` connects `Dates` to `Budget` using a **bidirectional** filter on `Month Start`. This is required because Budget stores one row per month while Dates is a daily grain table. The bidirectional filter allows Budget to be filtered by date slicers.

### Measure toggle pattern
`Measure Selector` is a disconnected slicer table with options: *Case Qty*, *12-Pk Equivalent*, *Revenue*. The `Selected Measure` measure reads the slicer value, and most top-level measures (Sales, Budget, Sales Open, etc.) use `SWITCH([Selected Measure], ...)` to return the appropriate metric. This allows one visual to serve all three KPI types.

### Time series toggle pattern
`Time Series Selector` offers *Monthly* vs *Cumulative* views. Measures suffixed `(TS)` switch between their monthly and cumulative variants based on `Selected Time Series`.

### PST timezone handling
`PST_Today` computes the current date in Pacific Standard Time:
```dax
DATE(YEAR(UTCNOW() - 8/24), MONTH(UTCNOW() - 8/24), DAY(UTCNOW() - 8/24))
```
All "today" and "this month" measures depend on this rather than `TODAY()` to avoid UTC offset issues in Fabric cloud refresh.

### Refresh schedule
The model refreshes hourly between 5 AM and 8 PM PST (per the `Refresh Schedule:` utility measure).

---

*Documentation generated from ERP Sales.pbip TMDL definition files.*
