# Papollo-Hospital-Leads-Flow-dashboard
This project details the development and analysis of an interactive Power BI healthcare analytics dashboard focusing on **Papollo Hospital's patient lead flow**, bed occupancy, doctor feedback volume, diagnosis-wise patient distribution, and diagnostic payment performance (**Billing Amount vs. Health Insurance Amount**). The dataset, covering **December 5, 2022 to March 6, 2024** (**7,157 total patient records** totaling **$190.43M** in billing amount), was cleaned, modeled, and aggregated in Power BI to track operational throughput and financial KPIs. The dashboard provides hospital administrators, clinical department heads, and healthcare financial analysts with actionable insights to optimize ward capacity, balance doctor workloads, and manage insurance reimbursement gaps.

Insights and recommendations are provided on the following key areas:

* Category 1: Patient Journey Timeline & Overall Billing KPIs
* Category 2: Ward & Bed Occupancy Utilization
* Category 3: Diagnosis-Wise Patient Volume Distribution
* Category 4: Doctor Feedback Volume & Workload Balance
* Category 5: Diagnostic Procedure Billing vs. Insurance Coverage

The dataset was transformed using Power Query before being visualized in Power BI, featuring a custom Papollo Hospital magenta-and-navy healthcare theme, interactive `Patient_ID` dropdown filtering, and a dynamic `Date Range` slicer.

## Dataset Description
The data model centers on Papollo Hospital's patient admission, clinical diagnosis, feedback, and diagnostic billing records (`12/5/2022` to `3/6/2024`), capturing end-to-end patient flow from admission through discharge and follow-up.

### Tables & Fields
* **Patient Journey & Admissions:** `Patient_ID`, `Admit Date`, `Discharge Date`, `Follow up Date`, and `Bed Occupancy` ward type (`Private`, `General`, `ICU`).
* **Clinical & Doctor Records:** `Diagnosis` (`Viral Infection`, `Flu`, `Malaria`, `Typhoid`, `Pneumonia`, `Fracture`) and `Doctor` (`Tejas Saxena`, `Jay Sinha`, `Jaya Yaadav`, `Mark Joy`, `Naresh Go...`, `Niki Sharma`, `Ravi D`).
* **Diagnostic & Billing Financials:** `Test / Procedure Type` (`CT Scan`, `Ultrasound`, `MRI`, `Blood Test`, `X-Ray`), `Billing Amount ($)`, and `Health Insurance Amount ($)`.

### Calculated Measures
* **Total Patient / Feedback Volume:** Count of patient records (`7.157K` / `7,157` patients across the selected reporting window).
* **Total Billing Amount:** Cumulative hospital billing revenue (`$190.43M` across all admissions and diagnostic services).
* **Milestone Date Cards:** Dynamic KPI cards tracking key patient flow dates (`Admit Date`: `05-Dec-2022`, `Discharge Date`: `12-Jan-2023`, `Follow up Date`: `15-Jan-2023`) responsive to `Patient_ID` and date-range slicers.
* **Billing vs. Health Insurance Amount:** tracking gross billed charges against health insurance coverage across diagnostic procedures.

![Papollo Hospital Lead Flow Dashboard](visuals/papollo_lead_flow_dashboard.png)

## Executive Summary

### Overview of Findings
Between December 5, 2022 and March 6, 2024, Papollo Hospital recorded **7,157 patient visits** generating **$190.43M** in total billing, with clear patterns across ward demand, infectious disease prevalence, and high-value imaging revenue:

* **$190.43M Total Hospital Billing:** High-cost imaging procedures (**CT Scan**, **Ultrasound**, and **MRI**) generated over **85%** of diagnostic billing revenue compared to routine **Blood Tests** and **X-Rays**.
* **Private Wards Lead Bed Occupancy:** **Private beds** accounted for the highest patient count (**~3.6K** admissions), followed by **General wards (~2.4K)** and **ICU (~1.1K)**.
* **Infectious Diseases Dominate Patient Volume:** **Viral Infection (2.00K)**, **Flu (1.72K)**, **Malaria (1.43K)**, and **Typhoid (1.15K)** together represent **88%** of all diagnosed cases, far exceeding **Pneumonia (0.57K)** and **Fracture (0.29K)**.
* **Evenly Balanced Doctor Feedback Distribution:** Total patient feedback (**7.157K**) was distributed uniformly at **1.02K (~14.3%)** across all seven attending doctors, indicating balanced outpatient/inpatient case allocation.
* **Out-of-Pocket Gap on Mid-Tier Imaging:** While **CT Scan** and **Blood Test** insurance coverage closely matched billed charges, **Ultrasound ($58M billed vs. $52M insurance)** and **MRI ($53M billed vs. $48M insurance)** showed noticeable self-pay / uncovered gaps.

### Insights Deep Dive

**Category 1: Patient Journey Timeline & Overall Billing KPIs**
* **End-to-End Lead Tracking:** Combining `Admit Date`, `Discharge Date`, and `Follow up Date` cards with a `Patient_ID` slicer enables care coordinators to audit individual length-of-stay and post-discharge follow-up adherence alongside aggregate volume (`$190.43M`).

**Category 2: Ward & Bed Occupancy Utilization**
* **Tiered Ward Demand:** **Private rooms (~3.6K)** lead hospital occupancy at roughly **50%** of total admissions, **General wards (~2.4K)** represent **~34%**, and **ICU beds (~1.1K)** account for **~16%**, reflecting strong patient preference for private inpatient accommodation.

**Category 3: Diagnosis-Wise Patient Volume Distribution**
* **Seasonal & Infectious Case Load:** Funnel breakdown across the six primary diagnoses highlights **Viral Infection (2.00K)** as the #1 admission driver—nearly **7x** the volume of **Fracture (0.29K)**—followed by **Flu (1.72K)**, **Malaria (1.43K)**, **Typhoid (1.15K)**, and **Pneumonia (0.57K)**.

**Category 4: Doctor Feedback Volume & Workload Balance**
* **Uniform Clinical Load (`7.157K` Total):** Each of the seven doctors—**Tejas Saxena**, **Jay Sinha**, **Jaya Yaadav**, **Mark Joy**, **Naresh Go...**, **Niki Sharma**, and **Ravi D**—recorded **1.02K** feedback entries, demonstrating equitable patient routing across the medical team.

**Category 5: Diagnostic Procedure Billing vs. Insurance Coverage**
* **Imaging Revenue Concentration:** **CT Scan (~$57M–$60M)**, **Ultrasound ($58M)**, and **MRI ($53M)** drive the overwhelming majority of diagnostic billing, whereas **Blood Test ($11M billed / $10M insurance)** and **X-Ray ($5M billed / $5M insurance)** represent high-frequency, lower-ticket diagnostics.

### Recommendations

Based on these insights, the following recommendations are put forth:

* **Expand Private Ward Capacity & Dynamic Bed Turnover:** Because **Private beds (~3.6K)** carry the highest occupancy load, streamline discharge-to-cleaning turnaround workflows to prevent admission bottlenecks during peak viral and flu months.
* **Pre-Authorization Support for MRI & Ultrasound Patients:** Address the **$5M–$6M uncovered gaps** between `Billing Amount` and `Health Insurance Amount` on **Ultrasound ($58M vs. $52M)** and **MRI ($53M vs. $48M)** by introducing upfront insurance pre-verification and transparent co-pay estimates.
* **Seasonal Stockpiling & Rapid Triage for Infectious Cases:** Align pharmacy inventory, rapid diagnostic kits, and nursing shifts ahead of peak **Viral Infection (2.00K)**, **Flu (1.72K)**, and **Malaria (1.43K)** surges.
* **Preventative Maintenance on High-Revenue Imaging Equipment:** Schedule off-peak preventative maintenance for **CT**, **Ultrasound**, and **MRI** scanners to protect uptime on procedures generating over **$165M** in combined billing.

### Assumptions

* Data completeness and accuracy from Papollo Hospital's admission, diagnosis, and billing tables are assumed post-cleaning.
* All Key Performance Indicators (KPIs) reflect the **December 5, 2022 – March 6, 2024** reporting period selected in the dashboard slicer without external imputation.
* Financial figures (`Billing Amount` and `Health Insurance Amount`) are reported in USD (`$`) as formatted in the source Power BI model.
