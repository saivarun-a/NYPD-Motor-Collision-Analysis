# NYPD Motor Vehicle Collisions Analysis

An exploratory data analysis project examining motor vehicle collision patterns in New York City using Python and interactive dashboards.

## Project Overview

This project analyzes NYPD Motor Vehicle Collisions data to identify:
- Leading factors contributing to vehicle collisions
- Casualty patterns across different victim types (pedestrians, cyclists, motorists)
- Temporal trends and borough-specific insights
- Interactive dashboard for exploring collision data

## Key Features

- **Data Analysis**: Comprehensive EDA using Pandas and NumPy
- **Visualizations**: Interactive charts with Plotly Express
- **Dashboard**: Real-time filtering by borough, victim type, and casualty status
- **Insights**: Statistical analysis of collision factors and trends

## Technologies Used

- Python 3.8+
- Pandas, NumPy
- Plotly Express, Matplotlib, Seaborn
- Dash, JupyterDash
- Jupyter Notebooks

## Analysis Results

### 1. Contributing Factors Distribution

The analysis reveals that "Unspecified" factors account for approximately 40% of all collisions, indicating significant data quality issues. Driver inattention/distraction emerges as the leading specified cause.

![Contributing Factors Pie Chart](images/image1.png)

### 2. Injury Analysis by Contributing Factors

Unspecified accidents cause the highest number of injuries, directly correlating with the frequency of occurrence and emphasizing the need for proper incident categorization.

![Injuries by Contributing Factor](images/image2.png)

### 3. Fatality Analysis by Contributing Factors

The fatality analysis shows a consistent pattern where unspecified accidents lead to the most deaths. The injury-to-death ratio is approximately 10:1 across most categories.

![Fatalities by Contributing Factor](images/image3.png)

### 4. Victim Type Injury Trends Over Time

Monthly time series analysis shows that motorists suffer the most injuries, while cyclists experience the fewest among the three victim categories.

![Injury Trends by Victim Type](images/image4.png)

### 5. Victim Type Fatality Trends Over Time

Pedestrians show higher vulnerability to fatal accidents compared to cyclists and motorists, likely due to lack of protective equipment.

![Fatality Trends by Victim Type](images/image5.png)

## Interactive Dashboard

The dashboard provides dynamic filtering capabilities with three dropdown controls:

### Dashboard Features
- **Borough Selection**: Manhattan, Brooklyn, Queens, Bronx, Staten Island
- **Victim Type**: Persons, Pedestrians, Cyclists, Motorists  
- **Casualty Status**: Injured, Killed

### Sample Analysis Results

**Manhattan Pedestrian Injuries**: Shows declining trend over time, potentially indicating improved crowd management by NYPD.

![Manhattan Pedestrian Injuries Dashboard](images/image6.png)

**Brooklyn Motorist Injuries**: As the most populated borough, Brooklyn shows significant motorist injury trends with overall improvement over time.

![Brooklyn Motorist Injuries Dashboard](images/image7.png)

## Key Findings

1. **Data Quality Issues**: 40% of collisions categorized as "unspecified" highlights need for better incident classification
2. **Driver Behavior**: Inattention/distraction is the leading specified cause of accidents
3. **Victim Vulnerability**: Pedestrians face higher fatality rates; motorists experience more total injuries
4. **Temporal Trends**: Overall improvement in casualty numbers over the analysis period
5. **Geographic Patterns**: Borough-specific trends reveal targeted areas for safety interventions

## Files Structure

- `notebooks/` - Jupyter notebook with complete analysis
- `reports/` - Project report with detailed findings
- `data/` - Sample dataset (1000 records)
- `images/` - Dashboard screenshots and visualizations

## Installation & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/saivarun-a/NYPD-Motor-Collision-Analysis.git