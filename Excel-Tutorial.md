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

## Analyzing and visualizing hurricane tract data in Excel

1. Download [hurricane data](https://github.com/ALADataViz/ala2016workshop/blob/master/Basin.NA.ibtracs_wmo.v03r08.xlsx?raw=true) from the GitHub repository
1. Wind speed vs. nature
     - Prepare data
          - Drag “Nature” to Rows to add Nature categories to rows of the table
          - Drag “Wind(knots)” to Values
          - Click on the information button on “Wind(knots)”
          - Change aggregation function from “Count” to “Average”
     - Prepare chart
          - Select the cells with nature categories and averages
          - Insert column chart (“clustered column”)
          - Sort Row Labels by Average Wind, descending
2. Pressure over time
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
3. Count storms in sub basins
     - Prepare data
          - Create new PivotTable
          - Drag “Sub_basin” to Rows
          - Drag “Serial_Num” to Values
          - Sort by count, descending
     - Prepare chart
          - Select category names and counts
          - Insert pie chart
4. Compare wind speed and air pressure
     - Prepare data
          - Create new PivotTable
          - Drag "Serial_Num" to Rows
          - Drag "Wind(knots)" to Values
          - Drag "Pressure(millibars)" to Values
          - Change both to Average
     - Prepare chart
          - Select wind and pressure averages
          - Insert scatterplot