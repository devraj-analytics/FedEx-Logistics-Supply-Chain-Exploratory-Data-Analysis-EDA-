FedEx Logistics Supply Chain — Exploratory Data Analysis (EDA)

## Video Presentation
- Walkthrough (5–7 min): [Watch on Google Drive](https://drive.google.com/file/d/14_6g38E4o6hOefJ6C04yZ_SirKkj0dxt/view?usp=sharing)

An end-to-end exploratory data analysis of the SCMS Delivery History Dataset (10,324 shipment records across 33 attributes and 43 destination countries). This project follows the UBM (Univariate → Bivariate → Multivariate) visualization framework to uncover delivery delay drivers, freight cost patterns, contracting bottlenecks, and data-hygiene risks.

Project Overview

Author: Devraj Adhikary

Project Type: Exploratory Data Analysis (EDA) — Individual Capstone

Dataset: SCMS_Delivery_History_Dataset.csv (10,324 rows, 33 columns, 0 exact duplicates)

Tools & Libraries: Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly

Business Objective

Identify key drivers behind shipment delays and improve on-time delivery above 90%.

Surface freight-cost outliers, insurance coverage gaps, and contracting (INCO Term) inefficiencies.

Establish clean, reproducible data-hygiene standards for executive reporting.

Key Baseline Findings

On-Time / Early Delivery Rate: 88.51% (9,138 on-time/early vs. 1,186 delayed shipments)

Total Line Item Value: $1,627,584,457.29 USD

Numeric-Parseable Freight Cost: $68,817,849.41 USD

Top Destination Markets: South Africa (1,406), Nigeria (1,194), and Côte d'Ivoire (1,083)

Transport Mode SLA: Air leads (90.40%), followed by Air Charter (88.46%), while Truck (83.92%) and Ocean (82.48%) lag by 6–8 percentage points.

Contracting / Fulfillment Gap: FCA (98.99%) and EXW (95.03%) outperform N/A - From RDC (82.85%). In the mode × INCO matrix, Ocean + DDP (71.6%) and Truck + N/A - From RDC (76.8%) show the weakest adherence.

Weight & Insurance: Moderate positive correlation (r = 0.6172) between shipment weight and Line Item Insurance (USD).

Data Hygiene & Traps Addressed

Missing Values: Dosage (1,736), Shipment Mode (360), and Line Item Insurance (USD) (287).

String-Encoded Numerics: Weight (Kilograms) (3,952 non-numeric rows) and Freight Cost (USD) (4,126 non-numeric rows) contain text labels such as status notes; coerced safely with pd.to_numeric(..., errors="coerce").

Sentinel Date Strings: PO Sent to Vendor Date includes 'Date Not Captured' (3.18%) and 'Pre-PQ Process', parsed safely with errors="coerce".

Actionable Recommendations

Data Governance: Enforce numeric validation on weight/freight at ingestion, separate 'Freight Included in Commodity Cost' from nulls, and replace 'Date Not Captured' with structured audit flags.

Mode & RDC Optimization: Audit N/A - From RDC handoffs and add schedule buffers or pre-clearance checkpoints on Ocean and Truck lanes.

Corridor & Risk Controls: Deploy exception alerts on top delay backlogs (Nigeria, Côte d'Ivoire, Mozambique, South Africa) and reconcile the 287 missing insurance entries against shipment value thresholds.

Repository Contents

FedEx_Logistics_Supply_Chain_EDA_Capstone.ipynb — Executed Google Colab notebook containing data wrangling, 20 UBM visualizations (including an interactive Plotly scatter), three-part business reflections for every chart, and final recommendations.

README.md — Project documentation and executive summary.

Note: If SCMS_Delivery_History_Dataset.csv is not included in the repository due to portal/file-size guidelines, upload it to /content/ in Colab before running.

How to Run (Google Colab)

Open FedEx_Logistics_Supply_Chain_EDA_Capstone.ipynb in Google Colab.

Upload SCMS_Delivery_History_Dataset.csv into the /content/ directory (or update the file path in the loading cell).

Click Runtime → Restart and run all to reproduce all tables and 20 charts end-to-end without errors.
