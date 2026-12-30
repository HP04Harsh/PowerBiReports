# Power BI Analytics & Executive Dashboards (`PowerBiReports`)

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Modeling](https://img.shields.io/badge/Modeling-Power%20Query%20%2B%20DAX-24292F?style=flat-square)](https://learn.microsoft.com/en-us/dax/)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=flat-square)](LICENSE)

Interactive **Microsoft Power BI** reports and executive dashboards covering **Loan Default Analysis**, **Insurance Data Analysis**, and **UPI Transaction Analysis** — built with Power Query transformations, dimensional data modeling, and calculated DAX measures for business decision-making.

---

## Analytics & Reporting Pipeline

```mermaid
flowchart LR
    SRC["Raw Financial Datasets (Loan · Insurance · UPI)"] --> PQ["Power Query (Clean · Transform · Standardize)"]
    PQ --> DM["Data Model & Relationships"]
    DM --> DAX["Calculated DAX Measures & KPIs"]
    DAX --> RPT["Interactive Power BI Reports (.pbix)"]
    RPT --> INS["Executive Insights & Risk Breakdown"]
```

---

## Included Dashboards

| Report File | Domain | Highlights |
| :--- | :--- | :--- |
| **`LoanDefaultAnalysis.pbix`** | Credit & Risk Analytics | Interactive multi-page loan default dashboard with risk drivers and visual KPIs |
| **`Insurance Analysis.pbix`** | Insurance Operations | Claim & policy analytics dashboard with dynamic filtering and summary visuals |
| **`UPI Transaction Analysis.pbix`** | Digital Payments | Transaction volume, trend, and payment-behavior analytics |

---

## Dashboard Previews

### Insurance Data Analysis
![Insurance Data Analysis Dashboard](https://github.com/user-attachments/assets/5aa62bfa-1692-4db8-b51f-46104642d26c)

### Loan Default Analysis
![Loan Default Analysis — Page 1](https://github.com/user-attachments/assets/15c2df08-1213-4611-9547-5017e7f23d38)
![Loan Default Analysis — Page 2](https://github.com/user-attachments/assets/d77c5c66-6138-4751-8ded-0a10dce2e9b2)
![Loan Default Analysis — Page 3](https://github.com/user-attachments/assets/3c44b158-beab-4a0d-9dd0-6234aa0fef1b)

---

## Repository Structure

```text
PowerBiReports/
├── LoanDefaultAnalysis.pbix       # Loan default analysis workbook
├── Insurance Analysis.pbix        # Insurance data analysis workbook
├── UPI Transaction Analysis.pbix  # UPI transaction analysis workbook
├── LoanDefaultImage1..3           # Saved preview images
├── LICENSE                        # MIT License
└── README.md
```

---

## How to Open Locally

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Clone this repository or download any `.pbix` file directly:
   ```bash
   git clone https://github.com/HP04Harsh/PowerBiReports.git
   ```
3. Double-click any `.pbix` workbook to explore visuals, Power Query steps, data relationships, and DAX measures.

---

## License

Released under the [MIT License](LICENSE).