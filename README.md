# NYCAirportDelay23Analysis
# Airport departure delay rate investigation of NYC

Flight delays are a major concern for air travelers, affecting schedules, costs, and overall travel experience. This project analyzes flight departure and arrival delays for major New York City airports using 2023 flight data to identify patterns that influence delay likelihood.

Using a data-driven approach in R, this analysis explores how delay rates vary by airport, time of day, and other flight characteristics. The project combines data wrangling, exploratory data analysis, statistical modeling, and visualization to quantify delay risk and compare performance across NYC airports, including JFK, LGA, and EWR.

The results are presented through clear summary tables and visualizations, with the goal of translating statistical findings into practical insights for travelers and decision-makers. This repository emphasizes reproducible analysis and demonstrates applied skills in data manipulation, exploratory analysis, and statistical reasoning using real-world transportation data.

## Overview

As residents on the East Coast, many of us travel domestically and internationally through New York City airports, and we agree that understanding patterns in flight departure delays is both practically useful for arranging travel plans and statistically interesting. In this project, we analyze flight data from 2023 to study departure times and delay rates for NYC’s three major airports using data cleansing, summarization, and visualization techniques learned throughout the course.

We begin by creating a clean, tidied version of the nycflights23 flights dataset preloaded in R, focusing on variables such as airport origin and departure delay. Using this refined dataset, we construct summary tables that report delay rates and on-time departure percentages for each airport as well as for NYC overall. To further explore these patterns, we plan to create a well-annotated bar plot and scatter plot that visualize differences in delay rates across airports and trends in departure delays over time.

Through this analysis, the project aims to provide an accessible, data-driven overview of how frequently flights depart on time—particularly from JFK—while helping potential passengers in this class better understand historical delay patterns at NYC airports.

## Data Sources and Acknowledgements

Data comes from the nycflights23 package preloaded in R It contains several datasets, but only data from the flights dataset will be used. It is a public resource accessible without any permission.

## Plan

1. Data Analysis:
  a. data wrangling and cleaning, remove errors or missing values.
  b. transforming the data into a tidy version
  c. conduct a summary table to help better understanding of the overall situation and decide a more specific direction of future investigation

2. Data Visualization: developing professional-looking tables that are readable to unprofessionals or passengers, helping them to understand the situation of flight delays over 20 minutes (might be subject to change in the future), and plots/graphs that make it clear for anybody to understand the information we extracted from this data.
   a. delay rates table of airports as a whole and individuals
   b. Correlation between dep and arr delay
   c. regression model with 
   d. barplot investigating correlation between time period and delay rate
   e. ANOVA analysis of the variable airport
   f. dist of dep/arr delay barplot

4. Review and polish the process after the main body is done.
  a. Add notation, caption, and glyphs to the graph to make it brief and readable.
  b. Point out if CARE or FAIR principles of data is used.
  c. Reduce decimal points, fix lab of graphs or columns of table, add alt text when needed
  d. Add description and interpretation combined with real situation
  e. Improve code and repeat process

6. Compile and review the full draft together, and review if any improvements and polish can be made.

7. Prepare a reproducible data report and brief PPT.
