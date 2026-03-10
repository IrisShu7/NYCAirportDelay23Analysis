# NYCAirportDelay23Analysis
# Airport departure delay rate investigation of NYC

Flight delays are a major concern for air travelers, affecting schedules, costs, and overall travel experience. This project analyzes flight departure and arrival delays for major New York City airports using 2023 flight data to identify patterns that influence delay likelihood.

Using a data-driven approach in R, this analysis explores how delay rates vary by airport, time of day, and other flight characteristics. The project combines data wrangling, exploratory data analysis, statistical modeling, and visualization to quantify delay risk and compare performance across NYC airports, including JFK, LGA, and EWR.

The results are presented through clear summary tables and visualizations, with the goal of translating statistical findings into practical insights for travelers and decision-makers. This repository emphasizes reproducible analysis and demonstrates applied skills in data manipulation, exploratory analysis, and statistical reasoning using real-world transportation data.

## Overview

As residents of the East Coast, many of us travel domestically and internationally through New York City airports, which makes understanding patterns in flight departure delays a practically useful thing for arranging travel plans and statistically interesting. In this project, flight data from 2023 is analyzed to study departure times and delay rates for NYC’s three major airports using data cleansing, data inferencing, and visualization techniques.

We begin by creating a clean, tidied version of the nycflights23 flights dataset preloaded in R, focusing on variables of airport origin, depature time, and departure delay. Using this refined dataset, summary tables that report delay rates and on-time departure percentages for each airport as well as for NYC overall are created. To explore further, barplots, histograms, and line graphs are created to visualize differences in delay rates across airports and trends in departure delays over time.

Through this analysis, the project aims to provide an accessible, data-driven overview of how frequently flights depart on time—particularly from JFK—while helping potential passengers in this class better understand historical delay patterns at NYC airports.

## Data Sources and Acknowledgements

Data comes from the nycflights23 package preloaded in R It contains several datasets, but only data from the flights dataset will be used. It is a public resource accessible without any permission.

## Interesting Findings:
1. Total number of flights shows a clear decreasing trend from morning to night, however, as the day goes along, flight taken off in a specific time period decreases, the depature delay rate shows a steady increasing trend.

2. Flying from LGA may reduce delay risk compared to JFK or EWR according to their 2023 performance, though the difference is not that large.

3. Delay risk peaks at summer months and touhes a low point during autumn, this might be related to weather of these two seasons.

## Plan

1. Data Analysis:
  a. data wrangling and cleaning, remove errors or missing values.
  b. transforming the data into a tidy version
  c. conduct a summary table to help better understanding of the overall situation and decide a more specific direction of future investigation

2. Prepare a reproducible data report and brief PPT.
   a. produce brief report of PPT explaining the project's purposes and recent progress
   b. integrate information and introduce idea  and context for the project
   c. collect audience's reflection and question for improvement and polish

3. Data Visualization: developing professional-looking tables that are readable to unprofessionals or passengers, helping them to understand the situation of flight delays over 20 minutes (might be subject to change in the future), and plots/graphs that make it clear for anybody to understand the information we extracted from this data.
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

5. Compile and review the full draft, and review if any improvements and polish can be made.

## Future Possibility for Further Investigation
More analysis and future research might be conducted when needed. Here are a few directions of interest:
1.  Creating prediction model involved with current variables and more factors contained in other data sets, such as weather and airline
2.  Investigating time period effect toward delay rate using time series analysis
3.  Answering more questions and concerns collected from the audience,including delay rates fluctuations during holiday and if a clear difference of delay rate appears between flight having domestic destinations and flying abroad
4.  Expanding objects of analysis to more airports/airports in different district to see if the delay pattern differs significantly among airports from different areas
5.  Finding explaination of known pattern, such as is weather the factor of causing varying delay rate of reasons
