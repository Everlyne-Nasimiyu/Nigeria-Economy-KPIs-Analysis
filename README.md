# Nigeria-Economy-KPIs-Analysis
## Project Overview
This project involves an exploratory data analysis (EDA) of key economic indicators (KPIs) for Nigeria from 1990 to 2023. The aim is to understand trends in inflation, unemployment, government debt, and the contributions of different economic sectors (Agriculture, Industry, Services) to the GDP. The analysis also compares the economic performance under different presidential administrations.

## Data Source
The dataset Nigeria economy kpis.csv contains the following economic indicators for Nigeria:

## Year: The year of the record.
Inflation rate: Annual inflation rate.
Unemployment: Annual unemployment rate.
Government debt: Government debt as a percentage of GDP.
Agriculture: Agriculture sector's contribution to GDP (in Naira).
Industry: Industry sector's contribution to GDP (in Naira).
Services: Services sector's contribution to GDP (in Naira).
Leadership: The president in office for that year.

## Methodology
The analysis followed these steps:

Data Loading and Initial Inspection: Loaded the CSV file into a pandas DataFrame and inspected the first and last rows, along with general information (df.info()) and descriptive statistics (df.describe()).

Data Profiling: Generated a comprehensive HTML profiling report using ydata_profiling to get a deeper understanding of the data quality, distributions, and relationships.

Missing Values Check: Confirmed there were no missing values in the dataset.

Column Renaming: Renamed columns for clarity and consistency (e.g., 'Inflation rate' to 'Inflation Rate %').

Data Transformation: Converted 'Inflation Rate', 'Unemployment Rate', and 'Government Debt Rate' from decimal values to percentages.

Data Export: Saved the cleaned and transformed data to a new CSV file cleaned_nigeria_kpis.csv.

Exploratory Data Analysis (EDA):
Identified the unique presidential administrations in the dataset.
Analyzed and displayed economic records for each president.
Identified the years with the highest and lowest inflation rates.
Calculated the mean 'Unemployment Rate %', 'Government Debt Rate %', and 'Inflation Rate %' for each president to assess their impact.

Data Visualization: Used matplotlib and plotly.express to visualize:
Trends in unemployment rate over the years.
Average unemployment rate by president (horizontal bar chart).
Overall trends of Inflation, Unemployment, and Government Debt rates over the years.
Annual percentage change in Nigeria's Inflation Rate.
Key Findings (Example - based on provided outputs)

Missing Values: No missing values were found in the dataset.
Highest Inflation: The highest inflation rate (72.84%) occurred in 1995 under Sani Abacha's administration.
Lowest Inflation: The lowest inflation rate (5.4%) occurred in 2007 under Olusegun Obasanjo's administration.
Presidential Impact on KPIs:
Unemployment: Buhari's administration shows the highest average unemployment rate (26.08%), while Olusegun Obasanjo and Musa Yar'Adua had the lowest (around 3.9% - 4.2%).

Government Debt: Sani Abacha's administration had the highest average government debt rate (49.93%), followed by Olusegun Obasanjo (36.99%). Musa Yar'Adua's administration had the lowest (8.43%).
Inflation: Sani Abacha's administration also had the highest average inflation rate (33.33%), followed by Buhari (15.26%). Goodluck Ebele Jonathan had the lowest average inflation rate (9.70%).
Overall Trends: The visualizations provide clear insights into how these key economic indicators have fluctuated over the decades and under different leaderships, indicating periods of significant economic challenges and relative stability.

## How to Run the Notebook
Clone the Repository: Clone this repository to your local machine.
Open in Google Colab: Upload the .ipynb notebook file to Google Colab.
Upload Data: Ensure Nigeria economy kpis.csv is uploaded to the Colab environment (e.g., in /content/).
Install Dependencies: Run the cell containing !pip install ydata_profiling to install necessary libraries.
Execute Cells: Run all cells sequentially. The cleaned data will be saved as cleaned_nigeria_kpis.csv, and a detailed profiling report will be generated as output_report.html.

## Libraries Used
pandas
numpy
matplotlib.pyplot
ydata_profiling
plotly.express


[ ]
df.head(10) #default returns the first ten rows, df.head()
