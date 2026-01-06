# Sunrise-Sunset Data Analysis

A Jupyter notebook for fetching and visualizing sunrise/sunset data from the [sunrise-sunset.org API](https://sunrise-sunset.org/api).

## Features

- Input location as coordinates (latitude,longitude) or place name
- Select date range for analysis
- Interactive Plotly visualization with dual y-axes:
  - Left axis: Sunrise and sunset times (local time)
  - Right axis: Daylight duration in hours
- Display both UTC and local times
- Summary statistics

## Setup

### Prerequisites

- Conda environment named `daylight` with:
  - Python 3.13
  - Jupyter Lab
  - Plotly

### Installation

1. Activate the conda environment:
   ```bash
   conda activate daylight
   ```

2. Install additional dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Start Jupyter Lab:
   ```bash
   jupyter lab
   ```

2. Open `sunrise_sunset_analysis.ipynb`

3. Run the cells in order:
   - **Location Input**: Enter location as:
     - Coordinates: `40.7128,-74.0060` (New York)
     - Place name: `New York, NY` or `London, UK`
   - **Date Range Input**: Enter start and end dates in `YYYY-MM-DD` format
   - The notebook will fetch data, convert to local timezone, and display an interactive chart

## Example

```
Location: New York, NY
Start date: 2024-01-01
End date: 2024-12-31
```

This will fetch a full year of sunrise/sunset data for New York and display it in an interactive Plotly chart.

## Data Source

This project uses the [sunrise-sunset.org API](https://sunrise-sunset.org/api). Please refer to their API documentation for usage terms and attribution requirements.

## Dependencies

- `requests` - API calls
- `pandas` - Data manipulation
- `plotly` - Interactive charting (already in conda environment)
- `geopy` - Location geocoding
- `pytz` - Timezone handling
- `timezonefinder` - Timezone lookup from coordinates
- `jupyter` - Notebook environment (already in conda environment)

