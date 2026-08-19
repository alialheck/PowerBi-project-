# Weather Analyzer – Power BI Dashboard

## Overview

**Weather Analyzer** is an interactive Power BI dashboard designed to present weather conditions, forecast trends, and air-quality information in a clear and user-friendly format.

The report combines current weather indicators with forecast and pollution data, allowing users to explore environmental conditions by location through interactive filtering and dynamic visuals.

## Key Features

- **Location-based filtering** for exploring weather data by city.
- Displays current **temperature and weather condition**.
- Tracks important weather indicators including:
  - Humidity
  - Wind speed
  - Atmospheric pressure
  - Visibility
  - Precipitation
  - UV index
- Provides a **multi-day temperature forecast** using a line chart.
- Shows the **daily chance of rain** for forecast days.
- Displays **sunrise and sunset** information.
- Includes an **Air Quality Index (AQI)** section with:
  - PM2.5
  - PM10
  - CO
  - NO₂
  - O₃
  - SO₂
- Uses dynamic status and color indicators to make air-quality conditions easier to interpret.
- Shows the latest weather-data update information.

## Dashboard Components

The Power BI report is organized around four main data areas:

- `location` – location information used for filtering.
- `current` – current weather and air-quality measurements.
- `forcast-day` – forecast information such as average temperature, rain probability, weather condition, sunrise, and sunset.
- `measure` – calculated DAX measures used throughout the dashboard.

## DAX & Data Visualization

The dashboard uses **DAX measures** to create dynamic calculations and conditional formatting. Examples include:

- Current temperature
- Wind information
- Forecast temperature
- Current update date
- AQI status classification
- Conditional colors for PM2.5, PM10, CO, NO₂, O₃, and SO₂

The report uses KPI cards, slicers, a line chart, a stacked bar chart, a donut chart, icons, and conditional visual indicators to provide a clean and intuitive user experience.

## Technologies Used

- **Microsoft Power BI**
- **Power Query**
- **DAX (Data Analysis Expressions)**
- **Data Modeling**
- **Data Visualization**
- **Weather & Air Quality Data**

## Project File

The main Power BI report is:

```text
WeatherAnalyzer.pbix
```

## How to Use

1. Clone or download this repository.
2. Install **Microsoft Power BI Desktop**.
3. Open `WeatherAnalyzer.pbix`.
4. Use the location and forecast-day slicers to interact with the dashboard.
5. Refresh the data source when required to retrieve updated information.

## Skills Demonstrated

This project demonstrates practical experience with:

- Building interactive Power BI dashboards
- Data transformation and preparation
- Creating DAX measures
- Conditional formatting
- KPI and metric visualization
- Dashboard layout and UI design
- Weather and environmental data analysis

## Author

**Bushra Alheck**

Data & AI enthusiast with an interest in data analytics, machine learning, and building interactive data-driven solutions.
