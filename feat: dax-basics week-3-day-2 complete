DAX Measures:
Table: supermarket_sales.
Columns used: Sales, Date, City, gross income.

1. CALCULATE: apply a filter to a measure
   
   Yangon Sales = CALCULATE([Total Sales], supermarket_sales[City] = "Yangon")

2. YTD sales with DATESYTD()
 
   Sales YTD = CALCULATE([Total Sales], DATESYTD(supermarket_sales[Date]))

3. Running total using EARLIER()

   Running Total (column) = SUMX(FILTER(supermarket_sales, supermarket_sales[Date] <= EARLIER(supermarket_sales[Date])), supermarket_sales[Sales])

4. Calculated column for profit margin %

   Row Margin % = DIVIDE(supermarket_sales[gross income], supermarket_sales[Sales])

5. Context transition between row context and filter context
 
   Sum Without Transition = SUM(supermarket_sales[Sales])
   Sum With Transition = [Total Sales]
