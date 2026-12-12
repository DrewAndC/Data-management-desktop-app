
# RoastWorks | Business Analytics & Forecasting Dashboard

A Python-based desktop analytics dashboard developed for **RoastWorks Coffee Group**, designed to transform sales data into interactive business insights, performance metrics, and forecasting visualisations.

**Tech Stack:** Python · PyQt6 · Pandas · NumPy · Matplotlib · Statsmodels · Git · GitHub

**Development Approach:** Agile Methodology · Stakeholder Collaboration · Iterative Development · Technical Documentation

---

## Project Overview

RoastWorks Analytics Dashboard is a collaborative software engineering project developed to support a coffee roasting business in managing, analysing, and visualising its sales performance.

The project was designed around a practical business challenge: consolidating sales information from multiple business channels into a single, accessible analytics platform.

Previously reliant on manual spreadsheet processing, the proposed solution automates data preparation, calculates key performance indicators (KPIs), and provides visual insights into historical and forecasted business performance.

The dashboard integrates three sales channels:

- **Commercial** — Business-to-business sales.
- **Domestic** — Direct consumer sales.
- **Café** — Café-related sales transactions.

Developed as part of a university collaborative project, the application followed an Agile development approach with ongoing stakeholder communication, iterative refinement, and documented development progress.

The project provided practical experience in translating stakeholder requirements into a functional software product while balancing technical development, usability, and business objectives.

## Languages, Tools & Technologies

| Category | Technologies |
|----------|-------------|
| Programming Language | Python |
| GUI Framework | PyQt6 |
| Data Processing | Pandas, NumPy |
| Data Visualisation | Matplotlib |
| Forecasting & Statistical Analysis | Statsmodels, ARIMA |
| Data Formats | CSV |
| Development Environment | Visual Studio Code |
| Version Control | Git, GitHub |
| Development Methodology | Agile, Iterative Development |
| Project Practices | Stakeholder Feedback, Documentation, Collaborative Development |

## Business Problem & Objectives

RoastWorks required a more efficient approach to interpreting operational and financial data across its different sales channels.

Traditional spreadsheet-based workflows involved manually processing information, consolidating datasets, and interpreting historical performance.

### Project Objectives

1. Consolidate commercial, domestic, and café sales datasets into a unified system.
2. Automate data cleaning, processing, and financial calculations.
3. Provide interactive visualisations of historical business performance.
4. Calculate key performance indicators to support business analysis.
5. Introduce forecasting models to explore future performance trends.
6. Develop an accessible desktop interface suitable for business users.

The resulting prototype brings these capabilities together in a single analytics dashboard.

## Key Features

### 1. Automated Data Import & Processing

The application supports importing three CSV datasets representing separate business operations.

Data processing capabilities include:

- Importing multiple datasets through a graphical file-selection interface.
- Standardising inconsistent column names and data structures.
- Identifying and categorising different sales channels.
- Handling missing values and validating required fields.
- Converting transaction dates into consistent formats.
- Consolidating datasets for company-wide financial analysis.

This automated processing pipeline reduces the need to manually combine and prepare sales data.

### 2. Sales Performance Dashboard

The sales dashboard visualises historical financial performance through interactive charts and key business metrics.

Supported analysis includes:

- Monthly revenue and cost.
- Profit and profit margins.
- Revenue growth.
- Month-to-month performance comparisons.
- Historical sales trends.

Interactive controls allow users to navigate between reporting periods and explore changes in financial performance.

### 3. Business Performance Dashboard

The business dashboard provides more detailed insights into individual sales channels.

Users can switch between Commercial, Domestic, and Café data to examine:

- Revenue performance.
- Operating costs.
- Profitability.
- Monthly changes in financial indicators.
- Segment-specific performance trends.

This enables users to understand how different areas of the business contribute to overall financial performance.

### 4. Forecasting & Predictive Analytics

The dashboard implements three time-series forecasting approaches:

**Naive Forecasting**
- Uses the most recent historical observation as the prediction for future periods.
- Provides a baseline for comparing more advanced models.

**Moving Average Forecasting**
- Estimates future performance using averaged historical values.
- Helps explore short-term patterns and smooth fluctuations.

**ARIMA Forecasting**
- Uses an autoregressive integrated moving average model.
- Provides a statistical approach to analysing historical trends and forecasting future values.

Forecasting is available for:

- Revenue
- Costs
- Profit margins

Users can adjust the forecasting horizon and historical training window to explore different prediction scenarios.

### 5. Forecast Model Comparison

The application calculates model error metrics to support evaluation of forecasting performance.

Implemented metrics include:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

The application compares the forecasting models and identifies the model with the lowest calculated MAE.

These comparisons support experimentation with forecasting techniques and provide an indication of prediction accuracy.

Forecasts are estimates based on historical data and should not be interpreted as guaranteed business outcomes.

### 6. Interactive Desktop Interface

Developed using PyQt6, the application features:

- A multi-page desktop dashboard.
- Navigation between Sales, Business, and Forecasting views.
- Interactive Matplotlib charts.
- User-selectable business segments.
- Adjustable forecast parameters.
- File import and management controls.
- Custom interface styling and layouts.

The interface was designed to make financial data accessible without requiring users to interact directly with Python scripts or raw datasets.

## Software Architecture

The project separates user interface components, data processing, business logic, and forecasting functionality into dedicated Python modules.

```text id="3w2yom"
Data-management-desktop-app/
│
├── backend/
│   ├── main_window.py
│   ├── controller.py
│   ├── processing.py
│   ├── forecast.py
│   ├── performance_page.py
│   ├── business_page.py
│   ├── forecasting_page.py
│   └── icons/
│
├── data/
│   ├── Data_Commercial.csv
│   ├── Data_Domestic.csv
│   └── Data_Cafe.csv
│
├── requirements.txt
└── README.md
```

### Architecture Overview

```text id="7q9j2c"
       CSV Sales Data
             |
             v
      Data Processing
      - Import & Clean
      - Standardise
      - Aggregate
             |
             v
        Controller
        /        \
       v          v
Business KPIs   Forecasting
       |          |
       +-----+----+
             |
             v
     PyQt6 Dashboard
             |
             v
   Interactive Charts
   & Business Insights
```

### Module Responsibilities

| Module | Responsibility |
|--------|----------------|
| `main_window.py` | Application initialization, navigation, and file management |
| `controller.py` | Coordinates data processing and forecasting operations |
| `processing.py` | Data cleaning, aggregation, and KPI calculations |
| `forecast.py` | Forecasting algorithms and error metrics |
| `performance_page.py` | Sales performance visualisations |
| `business_page.py` | Business segment performance analysis |
| `forecasting_page.py` | Forecasting charts and interactive controls |

This modular approach helps separate application responsibilities and supports future maintenance and development.

## Agile Development & Stakeholder Collaboration

A significant focus of this project was applying software engineering practices in a collaborative, stakeholder-driven environment.

Rather than developing solely against a fixed technical specification, the team worked iteratively, incorporating ongoing stakeholder feedback throughout the development lifecycle.

### Requirements Gathering

The team engaged with the RoastWorks stakeholder to understand the business problem, existing data-management workflow, and desired dashboard functionality.

Stakeholder discussions helped establish priorities around financial metrics, dashboard usability, data processing, and forecasting.

### Iterative Development

The project followed an Agile approach, allowing functionality and interface designs to evolve throughout development.

Development activities included:

- Identifying and prioritising requirements.
- Dividing implementation responsibilities across team members.
- Developing and integrating dashboard functionality incrementally.
- Reviewing completed work and identifying improvements.
- Adjusting development priorities in response to stakeholder feedback.

### Continuous Stakeholder Feedback

Regular stakeholder engagement provided opportunities to evaluate progress and ensure that the application remained aligned with business needs.

Feedback informed the ongoing refinement of dashboard functionality, data presentation, and user experience.

This process emphasized the importance of validating software decisions with end users rather than relying solely on initial assumptions.

### Documentation & Progress Tracking

Documentation was maintained throughout development to record the project's progress and support team coordination.

The team's documentation practices helped capture:

- Requirements and stakeholder expectations.
- Development progress and feature implementation.
- Technical decisions and design considerations.
- Feedback received during development.
- Changes and refinements made throughout the project.

Maintaining documentation alongside development supported collaboration, traceability, and reflection on engineering decisions.

## Engineering Challenges & Learning

### Working With Different Data Structures

Each sales channel contained differently structured datasets.

Combining them required column standardisation, data validation, and consistent financial calculations.

This provided practical experience in building data-processing pipelines capable of handling multiple input formats.

### Translating Business Requirements Into Software

The team needed to interpret stakeholder requirements and translate business objectives into usable software features.

This involved considering both the technical feasibility of requested functionality and how effectively it could support business analysis.

### Integrating Data Processing With a GUI

The project required connecting backend calculations with interactive frontend components.

Separating the data-processing and interface layers helped organise development and support integration across the application.

### Implementing and Evaluating Forecasting Models

Integrating multiple forecasting approaches provided opportunities to explore statistical modelling, prediction errors, and the limitations of historical data.

Comparing model results helped develop an understanding of how forecasting techniques can be evaluated in practical applications.

### Working Collaboratively With Agile Practices

The project reinforced the importance of communication, documentation, stakeholder engagement, and flexibility during software development.

Regular feedback and iterative refinement helped the team adapt the application to evolving requirements.

## Getting Started

### Prerequisites

- Python
- pip
- Git
- A desktop operating system supporting PyQt6

### Installation

**1. Clone the repository**

```bash id="ckv5xx"
git clone https://github.com/DrewAndC/Data-management-desktop-app.git
```

**2. Navigate into the project**

```bash id="jo2kko"
cd Data-management-desktop-app
```

**3. Create a virtual environment**

```bash id="zqev0f"
python -m venv .venv
```

**4. Activate the virtual environment**

Windows:

```powershell id="k1x81b"
.venv\Scripts\activate
```

macOS / Linux:

```bash id="8h24i0"
source .venv/bin/activate
```

**5. Install dependencies**

```bash id="98skss"
pip install -r requirements.txt
```

**6. Launch the dashboard**

```bash id="scfg3u"
python backend/main_window.py
```

### Using the Dashboard

1. Launch the application.
2. Select **Import CSV Files**.
3. Import the three required datasets:
   - `Data_Commercial.csv`
   - `Data_Domestic.csv`
   - `Data_Cafe.csv`
4. Navigate between the Sales, Business, and Forecasting dashboards.
5. Explore financial metrics, compare sales channels, and adjust forecasting parameters.

Sample CSV datasets are available in the repository's `data/` directory.

## Future Improvements

Potential future extensions include:

- Connecting directly to live business databases.
- Implementing automated scheduled data imports.
- Adding report generation and export functionality.
- Expanding forecasting techniques and validation methods.
- Introducing custom dashboard layouts and user preferences.
- Improving support for larger datasets.
- Expanding automated testing and data validation.

## Project Information

| | |
|---|---|
| Project | RoastWorks Analytics Dashboard |
| Project Type | Stakeholder-Driven University Software Engineering Project |
| Industry | Coffee Roasting & Business Analytics |
| Application | Desktop Analytics Dashboard |
| Primary Language | Python |
| GUI Framework | PyQt6 |
| Development Method | Agile, Iterative Development |
| Collaboration | Team-Based Development & Stakeholder Engagement |
| Core Focus | Data Processing, Business Intelligence & Forecasting |

## Repository

[View Source Code](https://github.com/DrewAndC/Data-management-desktop-app)

---

Developed as a collaborative university software engineering project for RoastWorks Coffee Group, emphasizing practical business analytics, Agile development, continuous stakeholder engagement, and data-driven software solutions.
