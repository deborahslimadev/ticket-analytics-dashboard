# Ticket Analytics | Power BI Dashboard

## Project Overview

Ticket Analytics is an interactive Power BI dashboard developed to analyze ticket volume, operational backlog, resolution status, and recurring issues.

The project focuses on transforming raw data into actionable insights through data visualization and operational analysis.

## Dashboard Preview

### Cover
![Dashboard Cover](images/capa.png)

### Overview
![Overview Dashboard](images/visao-geral.png)

### Diagnosis
![Diagnostic Dashboard](images/diagnostico.png)

## Key findings (synthetic data, 2025)

- **Repair drives demand:** 170 of 282 tickets (60%).
- **A significant share is unresolved:** 109 tickets (39%) are still open, in progress or waiting on the customer.
- **Offenders are concentrated:** the top 5 account for 78% of the 111 tickets with a mapped offender. Signal instability during voice calls ranks first, with 32. The other 171 tickets have no mapped offender yet.

## Key Analyses

- **Ticket Volume:** Monthly distribution and overall ticket trends.
- **Operational Backlog:** Monitoring of unresolved tickets.
- **Resolution Status:** Analysis of closed and cancelled tickets.
- **Geographic Distribution:** Ticket volume by Brazilian state.
- **Offender Analysis:** Ranking of the main ticket offenders by volume and backlog.
- **Top 5 Concentration:** Percentage share of tickets associated with the five main offenders.

## Tools & Technologies

- Power BI
- DAX
- Python (synthetic data generation)
- Data Visualization
- Data Analysis

## Repository Structure

```text
ticket-analytics-dashboard/
├── dashboard/
│   ├── Ticket-Analytics.pbix
│   └── Ticket_Analytics.pdf
├── data/
├── images/
└── README.md
```

## Data

This project uses synthetic data generated with Python for portfolio and educational purposes. No real customer information is included.

## Author

**Déborah Lima**

[LinkedIn](https://www.linkedin.com/in/deborahslima) | [GitHub](https://github.com/deborahslimadev)
