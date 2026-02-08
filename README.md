# 🚇 Urban Transport Analytics Project

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)[![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)](https://www.atlassian.com/software/jira)

> **A comprehensive data engineering and business intelligence solution analyzing the resilience and performance of major urban transit systems through the COVID-19 pandemic and recovery period (2019-2025).**

---

## 📊 Project Vision

This project delivers actionable insights into urban transportation resilience by comparing two major transit authorities:

* **Chicago Transit Authority (CTA)** - One of the largest public transportation systems in North America
* **Southeastern Pennsylvania Transportation Authority (SEPTA)** - Philadelphia's metropolitan transit network

### Why This Matters

Urban transit systems are the backbone of modern cities. Understanding how these networks respond to unprecedented challenges like the COVID-19 pandemic enables:

✅ **Data-driven urban planning** - Evidence-based infrastructure investment decisions
✅ **Operational optimization** - Identification of high-volatility routes requiring stabilization
✅ **Resilience benchmarking** - Comparative analysis of recovery strategies
✅ **Predictive modeling** - Real-time performance tracking and forecasting

---

## 🎯 Key Features

* **Multi-source data integration**: Seamless handling of heterogeneous formats (RDF/XML, JSON, CSV)
* **Real-time API ingestion**: Live tracking of bus punctuality and service frequency
* **Advanced statistical analysis**: Volatility measurement via Coefficient of Variation (CV%)
* **Recovery metrics**: Custom-built Recovery Index comparing current vs. pre-pandemic performance
* **Professional BI dashboards**: Interactive Power BI reports with star schema modeling
* **Production-ready ETL pipeline**: Automated daily data collection and processing

---

## 🏗️ Architecture Overview

```text
Urban-Transport-Analytics-Project/
│
├── 📁 data/
│   ├── 📓 notebooks/
│   │   ├── ETL_Pipeline.ipynb          # Data extraction, cleaning, normalization
│   │   ├── EDA_Analysis.ipynb          # Statistical analysis & trend detection
│   │
│   └── 📂 processed/                   # Final fact tables (CSV outputs)
│
└── 📈 Urban-Transport-Dashboards.pbix  # Power BI dashboard (Star schema model)
```

---

## 🔄 Data Workflow

### Phase 1: ETL (Extract, Transform, Load)

**Challenge**: Managing heterogeneous data sources with inconsistent formats

* **Chicago (CTA)**: Complex RDF/XML files requiring custom parsers
* **Philadelphia (SEPTA)**: Large-scale CSV aggregation with data quality issues

**Solutions Implemented**:

* Developed custom XML parsing routines using `rdflib` for semantic data extraction
* Standardized route naming conventions across both cities
* Created unified transportation mode taxonomy (Bus, Rail, Subway, Trolley)
* Built data quality validation pipeline with automated error correction

**Tools**: Python 3.12, Pandas, NumPy, rdflib

---

### Phase 2: EDA (Exploratory Data Analysis)

**Objective**: Quantify service stability and identify vulnerable routes

**Key Metrics Developed**:

1. **Coefficient of Variation (CV%)**
   * Measures service volatility across routes
   * Formula: `CV% = (Standard Deviation / Mean) × 100`
   * Use Case: Identifies routes with inconsistent service levels
2. **Recovery Index**
   * Compares current ridership to 2019 baseline
   * Formula: `Recovery Index = (Current Ridership / 2019 Baseline) × 100`
   * Benchmark: >90% = Strong recovery, <70% = Weak recovery
3. **Year-over-Year Growth Analysis**
   * Tracks momentum in service restoration
   * Identifies seasonal patterns and anomalies

**Tools**: Jupyter, Scipy, Matplotlib, Seaborn

---

### Phase 3: Real-Time Data Ingestion

**Implementation**: Python-based API collectors

```python
# api_collector.py - Key functionality
- CTA Bus Tracker API (REST/JSON)
- SEPTA TransitView API (REST/JSON)
- Calculates on_time_rate (punctuality metric)
- Tracks real-time vehicle positions
- Computes actual vs. scheduled frequency
```

**Update Frequency**: Every 15 minutes during operational hours
**Data Retention**: 90-day rolling window for trend analysis

**Tools**: Python `requests` library, JSON parsing, scheduled cron jobs

---

### Phase 4: Business Intelligence & Visualization

**Data Modeling Strategy**: Star Schema Architecture

**Fact Table**: `Fact_Ridership`

* Date\_Key (FK)
* City\_Key (FK)
* Mode\_Key (FK)
* Route\_ID
* Daily\_Ridership
* On\_Time\_Rate
* CV\_Percentage
* Recovery\_Index

**Dimension Tables**:

* `Dim_Date` (Calendar hierarchy: Year > Quarter > Month > Day)
* `Dim_City` (Geographic metadata)
* `Dim_Mode` (Transportation type classification)

**Advanced DAX Measures**:

```DAX
-- Example: Recovery Index Calculation
Recovery Index = 
DIVIDE(
    SUM(Fact_Ridership[Daily_Ridership]),
    CALCULATE(
        SUM(Fact_Ridership[Daily_Ridership]),
        YEAR(Dim_Date[Date]) = 2019
    ),
    0
) * 100

-- Performance Score (Hybrid KPI)
Performance Score = 
(0.4 * [Recovery Index]) + 
(0.3 * [On_Time_Rate]) + 
(0.3 * (100 - [CV_Percentage]))
```

**Tools**: Power BI Desktop, DAX Studio

---

## 🚀 Quick Start Guide

### Prerequisites

Ensure you have the following installed:

* Python 3.12 or higher
* pip (Python package manager)
* Power BI Desktop (for dashboard viewing)
* Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/Urban-Transport-Analytics-Project.git
cd Urban-Transport-Analytics-Project

# 2. Create virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# 3. Install required dependencies
pip install -r requirements.txt

# 4. Install Jupyter (if not already installed)
pip install jupyter
```

### Configuration

```bash
# 5. Create a .env file for API keys (not tracked in Git)
# Add your API credentials:
CTA_API_KEY=your_cta_api_key_here
SEPTA_API_KEY=your_septa_api_key_here
```

### Running the Pipeline

```bash
# 6. Execute the ETL notebooks in order
jupyter notebook data/notebooks/ETL_Pipeline.ipynb

# 7. Run exploratory data analysis
jupyter notebook data/notebooks/EDA_Analysis.ipynb

# 8. Merge historical and real-time data
jupyter notebook data/notebooks/data_merger.ipynb

# 9. (Optional) Automate daily ETL execution
python scripts/run_daily_etl.py
```

### Viewing the Dashboard

1. Open `Urban-Transport-Dashboards.pbix` in Power BI Desktop
2. Refresh data connections if needed
3. Explore the following reports:
   * Executive Summary (High-level KPIs)
   * Comparative Analysis (CTA vs. SEPTA)
   * Recovery Trends (Time-series analysis)
   * Route Performance (Drill-down analytics)

---

## 📈 Key Business KPIs

### 1. Recovery Index

**Definition**: Percentage of pre-pandemic ridership restored
**Calculation**: `(Current Ridership / 2019 Baseline) × 100`
**Target**: >85% by Q4 2025

### 2. Service Reliability (On-Time Rate)

**Definition**: Percentage of vehicles arriving within 5 minutes of schedule
**Benchmark**: Industry standard = 80%

### 3. Route Volatility (CV%)

**Definition**: Coefficient of Variation measuring service consistency
**Alert Threshold**: CV% > 30% indicates unstable service

### 4. Performance Score

**Definition**: Weighted composite metric combining recovery, reliability, and stability
**Formula**: `0.4×Recovery + 0.3×On-Time + 0.3×(100-CV)`
**Range**: 0-100 (Higher is better)

### 5. Year-over-Year Growth

**Definition**: Percentage change in ridership vs. same period previous year
**Use Case**: Identifies momentum and seasonal patterns

---

## 📦 Dependencies

### Core Libraries

```text
pandas==2.2.0           # Data manipulation
numpy==1.26.3           # Numerical computing
scipy==1.12.0           # Statistical analysis
rdflib==7.0.0           # RDF/XML parsing
requests==2.31.0        # API integration
jupyter==1.0.0          # Interactive notebooks
python-dotenv==1.0.0    # Environment variable management
```

### Optional Tools

* **Power BI Desktop** (Latest version) - Dashboard visualization
* **DAX Studio** - Advanced DAX debugging
* **Git** - Version control

---

## 📚 Project Documentation

### Full Technical Documentation

Comprehensive project documentation including data dictionaries, ETL specifications, and API reference guides is available on Confluence:

🔗 **[View Complete Documentation](https://briefanalyse.atlassian.net/wiki/external/MDdlZmY0NzY3NjFlNDNmZmJhYjNlOWYwNjI1MTNkYjA)**

### Project Management & Task Tracking

Active sprint planning, user stories, and development roadmap:

🔗 **[View Kanban Board](https://briefanalyse.atlassian.net/jira/software/projects/KAN/boards/1)**

---

## 🛠️ Technical Stack


| Category                    | Technology        | Purpose                  |
| --------------------------- | ----------------- | ------------------------ |
| **Language**                | Python 3.12       | Core development         |
| **Data Processing**         | Pandas, NumPy     | ETL & transformations    |
| **Statistical Analysis**    | SciPy             | Volatility calculations  |
| **API Integration**         | Requests, JSON    | Real-time data ingestion |
| **Data Parsing**            | rdflib            | XML/RDF handling         |
| **Interactive Development** | Jupyter Notebooks | Exploratory analysis     |
| **Business Intelligence**   | Power BI Desktop  | Dashboard & reporting    |
| **Data Modeling**           | DAX, Star Schema  | BI layer optimization    |
| **Project Management**      | Jira (Kanban)     | Agile workflow           |
| **Documentation**           | Confluence        | Knowledge management     |

---

## 📊 Sample Outputs

### Recovery Index Comparison (2024)

```
Chicago CTA:     78.3% ⬆️ (+12.1% YoY)
Philadelphia SEPTA: 72.6% ⬆️ (+8.4% YoY)
```

### Top 5 Most Volatile Routes (CV% > 35%)

```
1. SEPTA Route 23 (Trolley): 42.1% CV
2. CTA Route 50 (Damen):     38.7% CV
3. SEPTA Route 15 (Trolley): 36.9% CV
4. CTA Route 81 (Lawrence):  35.8% CV
5. SEPTA Route 33 (Bus):     35.2% CV
```

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

* Follow PEP 8 style guide for Python code
* Add docstrings to all functions
* Update documentation for any new features
* Write unit tests for critical functions
* Test Power BI changes across different screen resolutions

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE]() file for details.

---

## 👤 Author

**Lead Data Engineer** - Urban Analytics Team

For questions, suggestions, or collaboration opportunities:

* 📧 Email: contact@urbananalytics.example.com
* 💼 LinkedIn: [Your Profile]
* 🌐 Portfolio: [Your Website]

---

## 🙏 Acknowledgments

* **Chicago Transit Authority (CTA)** - For providing comprehensive open data APIs
* **Southeastern Pennsylvania Transportation Authority (SEPTA)** - For transit data access
* **Atlassian Community** - For project management best practices
* **Power BI Community** - For DAX optimization techniques

---

## 🔮 Future Roadmap

* [ ]  **Machine Learning Integration**: Predictive ridership forecasting using LSTM models
* [ ]  **Real-time Alerting**: Automated notifications for service disruptions
* [ ]  **Mobile Dashboard**: Power BI mobile app optimization
* [ ]  **Expanded Coverage**: Add MTA (New York), BART (San Francisco), WMATA (Washington DC)
* [ ]  **Weather Impact Analysis**: Correlation between weather events and ridership
* [ ]  **Cost-Benefit Analysis**: ROI calculations for infrastructure investments

---

## 📞 Support

Need help? Check these resources:

* 📖 [Technical Documentation](https://briefanalyse.atlassian.net/wiki/external/MDdlZmY0NzY3NjFlNDNmZmJhYjNlOWYwNjI1MTNkYjA)
* 🎫 [Report an Issue](https://briefanalyse.atlassian.net/jira/software/projects/KAN/boards/1)
* 💬 [Discussion Forum](https://github.com/yourusername/Urban-Transport-Analytics-Project/discussions)

---

<div align="center"> **⭐ If you find this project useful, please consider giving it a star! ⭐**

Made with ❤️ for urban data science

</div>

```

```
