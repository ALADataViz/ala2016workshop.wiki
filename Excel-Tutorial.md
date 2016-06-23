# Excel Tutorial

This tutorial will walk through a few basic examples of data analysis and visualization in Excel.  Because the different charts in Excel expect different kinds of data structures, we use Pivot tables to rearrange the data on the fly.

## Formatting data for Excel

For Excel, and for other data analysis and visualization tools, it's important to have clean and complete data.  The best way to work in Excel is to make sure your data is in a good format for analysis, and then keep your data completely separate from your analysis.

1. Every column should have a header (only one row, though)
2. There should be no empty rows in the data block, and no extra text at the bottom of the worksheet
3. There should be no extra calculations at the bottom or side of the data block
4. Every row should have a copy of all of the appropriate data; don't have one label that is supposed to stand for multiple rows
5. There should be no totals or subtotals in the middle of the data block

The data we're using today already comes in a good format, but other data sets might require you to complete these steps.

## Ideal data structure for PivotTables

We're going to be using PivotTables to summarize and reorganize our data for visualizations.  PivotTables are very powerful, but they only work well if the data are in the right structure.

1. Each column must have a name, preferably a unique name

     The PivotTable places all column names in a list to help with the creation of the PivotTable.  Try to make your column names descriptive enough that you know what they are just by looking at the name.
2. The data in each column should be specific.

     This is often called data **granularity**.  For example, if you think you might want to filter your data down to a specific city, but all you have is a single column with a full mailing address, Excel will not be able to isolate the city on its own.  You have to do that work first and get city into its own column before Excel will be able to use it as a filter.
3. All calculations need to be done before you create the PivotTable.

     PivotTables are just about summarizing and reorganizing.  If you want to transform your data -- split a column into to, pull the year out of a full date, etc. -- you have to do that before you start working in a PivotTable.
4. Data should be "tall" or "narrow", rather than "wide".

     This is a bit harder to get used to.  Imagine a 3 year population estimate table, for example.  The data you download might have one location (e.g., State) per row, and then in three separate columns it will tell you the population estimate for that state for 3 successive years.  That's great for a human, but for Excel, it makes it a bit harder to do things like aggregate and compare.  

     Instead, the PivotTable will work better if you have Location, Year, and Estimate as the only three columns.  Then, instead of one row per state, you will have three rows - one for each combination of state and year.  State and year are basically the categories that describe each unique population estimate.  

     In general, a tall dataset has one row for each unique combination of category values.  Wide datasets, instead, might take one categorical variable (like year) and create a new column for each value in that variable.  In Excel it's easy to go back to a wide table when we start from a tall, but it's harder (sometimes impossible) to go from wide to tall.

## Analyzing and visualizing hurricane tract data in Excel

1. Download [hurricane data](https://github.com/ALADataViz/ala2016workshop/blob/master/Basin.NA.ibtracs_wmo.v03r08.xlsx?raw=true) from the GitHub repository
2. Wind speed vs. nature
     - Prepare data
          - Drag “Nature” to Rows to add Nature categories to rows of the table
          - Drag “Wind(knots)” to Values
          - Click on the information button on “Wind(knots)”
          - Change aggregation function from “Count” to “Average”
     - Prepare chart
          - Select the cells with nature categories and averages
          - Insert column chart (“clustered column”)
          - Sort Row Labels by Average Wind, descending
3. Pressure over time
     - Prepare data
          - Create new PivotTable
          - Drag “Season” to Rows
          - Drag “Pressure(millibars)” to Values
          - Examine the counts
          - Filter down to latest 50 years
          - Click on the “Row Labels” menu
          - Filter by label (Why?)
          - Select “Greater Than”
          - Type 1964
          - Change “Count” to “Average”
     - Prepare chart
          - Select Average Pressure values
          - Insert line chart
          - Click on “Select Data”
          - Click next to “Horizontal (Category) axis labels”
          - Select Season values from PivotTable
          - Click OK
          - Use “Add Chart Element” to add a linear trendline
4. Count storms in sub basins
     - Prepare data
          - Create new PivotTable
          - Drag “Sub_basin” to Rows
          - Drag “Serial_Num” to Values
          - Sort by count, descending
     - Prepare chart
          - Select category names and counts
          - Insert pie chart
5. Compare wind speed and air pressure
     - Prepare data
          - Create new PivotTable
          - Drag "Serial_Num" to Rows
          - Drag "Wind(knots)" to Values
          - Drag "Pressure(millibars)" to Values
          - Change both to Average
     - Prepare chart
          - Copy all values
          - Paste to another area of the sheet
          - Select wind and pressure averages
          - Insert scatter plot