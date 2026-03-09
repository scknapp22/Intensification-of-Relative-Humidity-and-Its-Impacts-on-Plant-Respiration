# Climate Change Analysis: Intensification of Relative Humidity and Its Impacts on Plant Respiration

# Objective 
The objective of this project was to investigate how changes in relative humidity associated with climate warming may influence plant photosynthesis and carbon exchange with the atmosphere. Specifically, we analyzed whether rising humidity levels impact CO₂ flux, a measure of carbon exchange between plants and the atmosphere.

Using environmental data from the AmeriFlux monitoring site at Niwot Ridge, Colorado, we examined the relationship between relative humidity (RH) and carbon flux over multiple years to determine whether climate-driven humidity changes affect plant productivity and carbon sequestration.

Understanding this relationship is important because plant photosynthesis plays a major role in regulating atmospheric carbon levels and maintaining ecosystem health.

# Skills Learned
- Environmental data analysis using R
- Climate data cleaning and preprocessing
- Exploratory data analysis and visualization
- Statistical hypothesis testing using p-values and R²
- Time-series analysis of environmental variables
- Interpreting ecological data in the context of climate change
- Translating environmental science questions into quantitative analysis

# Tools Used 
- R Programming Language
- Climate datasets from AmeriFlux
- Data cleaning in Excel
- Statistical analysis in R
- Data visualization using ggplot

# Steps 
Step 1: Data Collection
Environmental data was collected from the AmeriFlux monitoring network, specifically the Niwot Ridge forest site in Colorado.
Sensors measured:
- Relative Humidity (RH) at 8 meters above the ground
- Carbon dioxide flux (CO₂ flux) at 21.5 meters
Data was recorded every 30 minutes from 1998 onward. For this analysis, six representative years were selected:
  - 2000
  - 2005
  - 2010
  - 2015
  - 2020
  - 2023
    
To focus on the most active growing period for plants, the analysis only included:
- Months: May through August
- Time of day: 6 AM – 6 PM
This ensured the dataset captured periods when photosynthesis actively occurs.

Step 2: Data Cleaning and Preparation
Raw climate and flux data were downloaded from AmeriFlux and cleaned before analysis.
Cleaning steps included:
- Removing metadata and non-numeric values
- Renaming variables for clarity
- Converting datasets to CSV format
- Importing data into R
- Key variables used in the analysis:
- RH_8M – Relative humidity measured at 8 meters
- CO₂_flux – Carbon dioxide exchange rate
After cleaning, datasets from each year were combined into a unified dataset for analysis.

Step 3: Data Visualization
Several types of visualizations were created to analyze long-term environmental trends.
Cumulative Average Trends:
- Line graphs were created to track the cumulative average relative humidity and CO₂ flux over time.
- The chart shown in the presentation illustrates how relative humidity fluctuates early in the summer before stabilizing later in the season (see the cumulative RH chart on page 15 of the presentation). 
Additional visualizations included:
- Cumulative averages of CO₂ flux
- Aggregated sums of carbon flux
- Median yearly values for RH and CO₂ flux
These plots allowed us to compare environmental conditions across multiple years.

Step 4: Correlation Analysis
Scatter plots were used to examine the relationship between Average Relative Humidity vs. Average CO₂ Flux
- A regression line was fitted to each year's scatter plot, and statistical tests were performed to evaluate correlation strength.
Key statistical metrics calculated:
- p-values to test significance
- R² values to measure correlation strength
Only 2010 showed statistical significance, suggesting that an unusual environmental event may have influenced that year's results.

Results: 
1. Relative humidity remained relatively stable across years
   - Median humidity values fluctuated slightly between years but showed no clear long-term upward trend.
2. Niwot Ridge functions as a carbon sink
   - The aggregated CO₂ flux graph showed a consistent negative slope, indicating that the forest absorbs more carbon than it releases.
3. Weak relationship between humidity and carbon flux
   - Across most years, the statistical relationship between RH and CO₂ flux was not significant, indicating that humidity alone may not strongly control photosynthesis rates in this ecosystem.
  
Discussion: 
Because only one year showed statistical significance, the study failed to reject the null hypothesis.
Several potential explanations were identified:
- Missing data for the year 2000
- Humidity measured at only one canopy height
- Seasonal limitations of the dataset
- Possible weather events affecting specific years (such as delayed snowmelt in 2010)
These limitations suggest that further research is needed to fully understand how climate-driven humidity changes affect plant productivity.

# Presentation & Paper 
[Presentation Slides](https://github.com/user-attachments/files/25853180/GEOG.414.Research.Presentation.pdf)

[Paper](https://github.com/user-attachments/files/25853244/Research.Project.Paper.pdf)

