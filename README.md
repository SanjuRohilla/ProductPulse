# ProductPulse – Product Analytics & Intelligence

**SQL · Python · Power BI · Statistics · Generative AI**

An end-to-end product analytics project focused on understanding user behaviour, analysing conversion funnels, measuring retention, identifying drop-off points, and generating actionable business insights.

ProductPulse transforms raw product event data into meaningful analytics through SQL, Python and interactive Power BI dashboards. The project also aims to integrate an LLM-powered analytics assistant that enables users to explore product metrics using natural language.

> **Dataset:** This project uses synthetic product analytics data. It does not contain real user information or represent actual commercial performance.

---

## Project Overview

ProductPulse focuses on answering important product and business questions through data-driven analysis.

| Component | Description |
|---|---|
| SQL Analytics | KPI analysis, conversion funnels, retention and cohort analysis |
| Python | Exploratory data analysis, data processing and statistical analysis |
| Power BI | Interactive product performance dashboards |
| User Behaviour | Session analysis, engagement and drop-off patterns |
| A/B Testing | Experiment evaluation and statistical significance |
| AI Analytics Copilot | Planned natural-language interaction with product metrics |

---

## Business Questions

1. Where are users dropping off in the product journey?
2. Which acquisition channels bring the most valuable users?
3. How effectively does the product retain users over time?
4. Which user segments demonstrate higher engagement?
5. What factors contribute to cart abandonment and conversion drop-offs?
6. How do different login methods affect user conversion?
7. Which product changes can improve retention and engagement?
8. Can an LLM help generate actionable insights from product data?

---

## Dataset

The project uses synthetic product analytics data representing user interactions within a digital application.

| Table | Description |
|---|---|
| Users | User demographics, acquisition channels and platforms |
| Events | User activities and product interactions |
| Experiments | Experiment groups and outcomes |
| Sessions | Session start, end and duration |
| Screens | Screen-level navigation and interaction events |

The dataset will be generated with reproducible logic and documented data definitions.

---

## Key Analytics Modules

### 1. Product Performance Analysis
- Active users and engagement metrics
- Conversion rate
- Average revenue per user (ARPU)
- Monthly performance trends
- User segmentation

### 2. Funnel Analysis
- Signup-to-login conversion
- Login-to-product-view conversion
- Product-view-to-cart conversion
- Cart-to-purchase conversion
- Stage-wise drop-off analysis

### 3. Retention & Cohort Analysis
- Day 1, Day 7 and Day 30 retention
- Monthly cohort analysis
- User churn analysis
- Retention trends across segments
- Cohort retention heatmaps

### 4. User Behaviour & Session Analytics
- Average session duration
- Session frequency
- Last-viewed screen analysis
- Screen-level drop-off
- User navigation patterns

### 5. A/B Testing
- Control vs treatment analysis
- Conversion uplift
- Statistical significance testing
- Confidence intervals
- Experiment recommendations

### 6. LLM-Powered Product Analytics Copilot (Planned)
- Ask questions about product performance in natural language
- Generate summaries of important KPIs
- Identify unusual changes in metrics
- Explain conversion and retention trends
- Generate data-backed business recommendations

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Database | SQLite / SQL |
| Visualization | Power BI, Plotly |
| Statistics | SciPy |
| Dashboard | Power BI |
| LLM Integration | Gemini / OpenAI API |
| Backend | FastAPI |
| Version Control | Git & GitHub |

---

## Repository Structure

```text
ProductPulse/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── sql/
│   ├── business_overview.sql
│   ├── funnel_analysis.sql
│   ├── retention_analysis.sql
│   ├── cohort_analysis.sql
│   └── ab_testing.sql
│
├── notebooks/
│   ├── exploratory_analysis.ipynb
│   └── retention_analysis.ipynb
│
├── dashboard/
│   └── ProductPulse.pbix
│
├── src/
│   ├── data_processing.py
│   └── metrics.py
│
├── llm/
│   ├── analytics_agent.py
│   └── prompts.py
│
├── insights/
│
├── tests/
│
├── requirements.txt
└── README.md
```

---

## How to Run

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/ProductPulse.git
cd ProductPulse
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the data processing pipeline:

```bash
python src/data_processing.py
```

Open the SQL scripts and Jupyter notebooks to explore the analysis.

Open the Power BI report using Power BI Desktop.

---

## Project Goals

- Develop a comprehensive understanding of product analytics.
- Identify opportunities to improve user engagement and retention.
- Build interactive dashboards for product performance monitoring.
- Apply statistical techniques to evaluate product experiments.
- Explore LLM integration for intelligent product analytics.

---

**ProductPulse**  
*Turning user behaviour into actionable product intelligence.*
