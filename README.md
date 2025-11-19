# London Travel Network Analysis

> **📌 NO DATABASE CONNECTION REQUIRED!** This project uses DuckDB to run SQL queries directly on the CSV file. Just install Python packages and run the notebook!

## Project Overview

This project analyzes public transport journey volumes in London using data from Transport for London (TfL). The goal is to gain insights into travel patterns, popular transport modes, and trends over time using SQL queries to extract meaningful insights from real-world transportation data.

## Key Findings

1. **Most Popular Transport Types**: The Underground (Tube) and Bus services dominate London's public transport, handling millions of journeys annually.
2. **Emirates Airline Trends**: The cable car service shows distinct seasonal patterns with peak usage during summer months.
3. **Tube Usage Patterns**: Analysis reveals interesting trends in Underground usage across different years, with notable changes during major events.

## Technologies Used

- **SQL**: For querying and analyzing the data
- **Python**: Data processing and notebook environment
- **Jupyter Notebook**: Interactive analysis and documentation
- **Pandas**: Data manipulation (when running locally)
- **Snowflake**: Cloud data warehouse (DataCamp environment)

## Skills Demonstrated

- Writing complex SQL queries (aggregations, filtering, sorting)
- Data analysis and pattern recognition
- Working with date/time data
- SQL best practices (aliasing, formatting)
- Documentation and data storytelling

## Project Structure

```
londonstravelnetwork/
│
├── notebook.ipynb              # Main analysis notebook
├── tfl_journeys_final.csv      # Journey data
├── london.jpg                  # Tower Bridge image
├── tube.jpg                    # Underground train image
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation

```

## Dataset

The dataset contains Transport for London journey volume data with the following columns:

- `month`: Month number (1-12)
- `year`: Year of the data
- `days`: Number of days in that month
- `report_date`: Date the data was reported
- `journey_type`: Type of transport (Underground, Bus, Overground, etc.)
- `journeys_millions`: Number of journeys in millions

**Source**: [London Datastore](https://data.london.gov.uk/dataset)

## Setup and Usage

### Quick Start (Local Environment)

1. **Clone the repository**:
   ```bash
   git clone https://github.com/YOUR-USERNAME/london-travel-analysis.git
   cd london-travel-analysis
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**:
   ```bash
   jupyter notebook notebook.ipynb
   ```

4. **Execute the cells** from top to bottom. The notebook uses **DuckDB** to run SQL queries on the CSV file - no database setup required!


### Running in PyCharm

1. Open the project in PyCharm
2. Install dependencies from `requirements.txt`
3. Right-click `notebook.ipynb` → "Open in Jupyter"
4. Run cells sequentially

### Alternative: DataCamp Environment
This project was originally created on DataCamp with Snowflake access, but has been adapted to run locally using DuckDB for portability.

## Analysis Questions

This project answers three key questions:

1. **Most Popular Transport Types**: Which transport methods have the highest total journey volumes?
2. **Emirates Airline Popularity**: When did the Emirates Airline (cable car) see its peak usage?
3. **Least Popular Years for Tube**: Which years had the lowest Underground ridership?

## Results Preview

The analysis reveals interesting patterns in London's public transport usage, including seasonal variations, long-term trends, and the relative popularity of different transport modes.

## Future Enhancements

- Add data visualizations with matplotlib/seaborn
- Time series analysis of trends
- Comparison analysis between transport types
- Impact analysis of major events on ridership

## License

Data provided by Transport for London under the Open Government License.
