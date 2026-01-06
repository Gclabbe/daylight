---
name: Sunrise Sunset Data Notebook
overview: Create a Jupyter notebook that fetches sunrise/sunset data from sunrise-sunset.org API and visualizes it with an interactive Plotly dual-axis chart showing daily sunrise/sunset times and total daylight duration, with user inputs for location (lat/long or place name) and date range. Uses existing conda environment "daylight" with Jupyter Lab and Plotly already installed.
todos:
  - id: setup-dependencies
    content: Create requirements.txt with only additional packages needed (requests, pandas, geopy, timezone utilities) - note that plotly and jupyter are already in conda environment
    status: completed
  - id: create-notebook
    content: Create sunrise_sunset_analysis.ipynb with cell structure for imports, location input, date input, data fetching, timezone conversion, and visualization
    status: completed
  - id: implement-location-handler
    content: Implement location input function that accepts both lat/long coordinates and place names (using geopy for geocoding)
    status: completed
  - id: implement-api-fetcher
    content: Implement function to fetch sunrise/sunset data from API for date range, handling errors and parsing responses into DataFrame
    status: completed
  - id: implement-timezone-conversion
    content: Add timezone conversion functionality to convert UTC times to local timezone based on location coordinates
    status: completed
  - id: implement-visualization
    content: Create interactive Plotly dual-axis chart function showing sunrise/sunset times on left axis and daylight duration on right axis
    status: completed
  - id: create-documentation
    content: Create README.md with setup instructions including conda environment activation, usage examples, and API attribution
    status: completed
  - id: add-gitignore
    content: Create .gitignore file for Python/Jupyter project
    status: completed
---

# Sunrise-Sunset Data Visualization Notebook

## Overview

Create an interactive Jupyter notebook that fetches sunrise and sunset data from the sunrise-sunset.org API and visualizes it with an interactive Plotly dual-axis chart. The notebook will support location input (coordinates or place name) and date range selection.

## Environment Setup

- Use existing conda environment: `daylight`
- Already installed: Jupyter Lab, Plotly, Python 3.13
- Need to install additional packages: requests, pandas, geopy, timezone utilities (pytz or zoneinfo)

## Implementation Plan

### 1. Project Setup

- Create `requirements.txt` with only additional dependencies needed:
- `requests` - API calls
- `pandas` - Data manipulation
- `geopy` - Location geocoding (Nominatim)
- `pytz` or `zoneinfo` - Timezone handling (zoneinfo is built-in for Python 3.9+, but pytz may be needed for timezonefinder)
- `timezonefinder` (optional) - For timezone lookup from coordinates
- Note: `plotly` and `jupyter` are already installed in the conda environment
- Update README with instructions to activate conda environment: `conda activate daylight`

### 2. Main Notebook Structure

Create `sunrise_sunset_analysis.ipynb` with the following sections:

#### 2.1 Imports and Setup

- Import required libraries (requests, pandas, plotly.graph_objects, geopy, datetime, timezone utilities)
- Set up plotly for interactive visualizations (use `plotly.graph_objects` for programmatic charts with secondary y-axis)

#### 2.2 Location Input Handler

- Function to accept location input (either "lat,long" format or place name string)
- If place name: use `geopy.geocoders.Nominatim` to geocode to coordinates
- Return latitude and longitude

#### 2.3 Date Range Input

- Simple input prompts for start_date and end_date (YYYY-MM-DD format)
- Validate date range

#### 2.4 API Data Fetcher

- Function `fetch_sun_data(lat, lng, start_date, end_date)`:
- Loop through date range
- Call `https://api.sunrise-sunset.org/json` with params: `lat`, `lng`, `date`, `formatted=0`
- Parse JSON response (sunrise, sunset, day_length in seconds)
- Store in pandas DataFrame with columns: Date, Sunrise_UTC, Sunset_UTC, Day_Length_Seconds
- Handle API errors gracefully

#### 2.5 Timezone Conversion

- Function to convert UTC times to local timezone:
- Use location coordinates to determine timezone (using `timezonefinder` or `pytz`)
- Convert sunrise/sunset times to local timezone
- Add columns: Sunrise_Local, Sunset_Local

#### 2.6 Data Visualization

- Function `plot_sun_data(df)` using Plotly with dual-axis chart:
- Use `plotly.graph_objects` to create figure with secondary y-axis
- **Left Y-axis**: Time of day (24-hour format)
    - Add trace for sunrise times (UTC and/or local) with orange color
    - Add trace for sunset times (UTC and/or local) with purple color
    - Format time display appropriately
- **Right Y-axis**: Daylight duration in hours
    - Add trace for day length (delta between sunrise and sunset)
    - Convert seconds to hours
    - Use different color (e.g., blue) and set `yaxis='y2'`
- **X-axis**: Date
- Configure layout with title, axis labels, legend
- Enable interactive features (zoom, pan, hover tooltips)
- Use `fig.show()` for Jupyter display

#### 2.7 Main Execution Flow

- Interactive cells for user input:
- Location input (with example format)
- Start date input
- End date input
- Execute data fetching
- Display data table preview
- Generate and display chart
- Show summary statistics (min/max daylight, etc.)

### 3. Additional Files

- `README.md`: Brief setup instructions including conda environment activation, API attribution, usage examples
- `.gitignore`: Standard Python/Jupyter ignores

## Technical Details

### API Endpoint

- Base URL: `https://api.sunrise-sunset.org/json`
- Parameters: `lat`, `lng`, `date` (YYYY-MM-DD), `formatted=0` (for ISO 8601)
- Response includes: `sunrise`, `sunset`, `day_length` (seconds), `solar_noon`, etc.

### Timezone Handling

- API returns UTC times
- Use location coordinates to determine local timezone
- Display both UTC and local times in the chart (different line styles or separate plots)

### Chart Design

- Primary focus: Daily sunrise/sunset times on left axis
- Secondary focus: Daylight duration (delta) on right axis
- Clear visual distinction between sunrise, sunset, and daylight duration
- Responsive date formatting on x-axis
- Interactive features: zoom, pan, hover tooltips with detailed information
- Plotly advantage: Interactive exploration of data points, better for exploring date ranges

## File Structure

```
daylight/
├── sunrise_sunset_analysis.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Dependencies Note

The `geopy` library uses Nominatim (OpenStreetMap) for geocoding, which requires a user agent. The sunrise-sunset.org API requires attribution when used. The conda environment "daylight" already contains Jupyter Lab and Plotly, so only additional packages need to be installed.

