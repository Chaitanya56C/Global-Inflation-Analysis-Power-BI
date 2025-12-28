# Global Inflation Analysis using Power BI

## Project Overview
This project analyzes global inflation trends across countries and regions using Power BI. The objective is to understand how inflation changes over time and how it varies across different countries and regions through interactive dashboards.

## Objectives
- Analyze global inflation trends across multiple years  
- Compare inflation rates between countries and regions  
- Categorize inflation into High, Moderate, and Low  
- Identify changes in inflation using calculated measures  

## Dataset
- Global inflation dataset in CSV format  
- Region dataset sourced from GitHub and merged using Country Name  

## Data Preparation
- Imported CSV data into Power BI  
- Cleaned and transformed data using Power Query  
- Unpivoted year-wise columns into **Year** and **InflationRate**  
- Created an index column for data consistency  
- Merged region data with the main dataset  

## Feature Engineering
- Adjusted Inflation Rate  
- Inflation Rate Difference  
- Inflation Rate Category (High, Moderate, Low)  

## Measure Creation
- Created a DAX measure **Inflation Rate Change** to analyze inflation variation over time  

## Dashboard Highlights
- KPI cards displaying Average and Maximum Inflation Rate  
- Region Count and Country slicer for interactive analysis  
- Area chart showing year-wise inflation trends  
- Bar and pie charts for country-wise and category-wise analysis  
- Map visualization for regional distribution  

## Key Insights
- Inflation varies significantly across countries and regions.  
- Venezuela has the highest inflation rate, standing out as an outlier.  
- High-inflation countries contribute the largest share of total inflation.  
- Inflation trends fluctuate over time, with noticeable spikes in certain years.  
- The Inflation Rate Change KPI shows a value of **-0.38**, indicating a slight decline.  

## Tools Used
- Power BI  
- Power Query  
- DAX  

## Project Demo
🎥 Demo Video: https://drive.google.com/file/d/1HWj6MiDe52a2N_0zR3o27HkBfBF-a4TZ/view?usp=drive_link

The video explains the end-to-end Power BI workflow, including data loading, transformation, dashboard design, and key insights.

## Conclusion
This project demonstrates an end-to-end Power BI workflow, from raw data preparation to interactive dashboard and report creation. It provides meaningful insights into global inflation patterns and supports data-driven analysis.
