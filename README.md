# Medicaldashboard# Medical Analysis Dashboard

An interactive **Power BI** dashboard (`Medical dashboard.pbix`) that turns hospital records (`medicaldataset`) into clear, actionable views of patient volume, clinical trends, doctor workloads, and billing performance.

## What's Inside

* **KPI (Home)** — Executive snapshot tracking total patients, average billing, average length of stay, medical condition mix, and monthly admission trends, with clickable KPI buttons that jump straight to each detail page.

* **Billing Amount** — Interactive Decomposition Tree and matrix views breaking down hospital revenue across facilities, medical conditions, admission types, insurance providers, and medications.

* **Patient Details** — Compares patient age against hospital stay length, admission type funnels, age-group shifts, and medication-to-condition patterns.

* **Patients & Doctors** — Tracks doctor caseloads, test result outcomes, blood group distribution, stay durations, and cumulative billing.

* **Hospital** — Ranks facilities by total billing and highlights the **Top 10 Hospitals** by patient volume.


<img width="1427" height="816" alt="image" src="https://github.com/user-attachments/assets/a9a789f0-8e27-4775-b3b7-4744dd9c9a28" />


## Interactive Highlights

* **Seamless Navigation**: Click any KPI button on the home page to drill into a detail view, and use the top-left **Back** button to return.

* **Global Slicers**: Filter any page by **Gender**, **Admission Type**, and **Blood Type**.

* **Native Visuals**: Built entirely with standard Power BI visuals on a 1920 × 1080 widescreen canvas (`Divergent` theme)—no custom visual downloads needed.

## Dataset (`medicaldataset`)

Built on a single unified healthcare table covering **15 fields**:

* **Patient**: `Name`, `Age`, `Age Group`, `Gender`, `Blood Type`

* **Clinical**: `Date of Admission`, `Admission Type`, `Medical Condition`, `Medication`, `Test Results`, `Stay`

* **Operations & Billing**: `Doctor`, `Hospital`, `Billing Amount`, `Insurance Provider`

## Quick Start

1. Download or clone this repository:

   ```
   git clone https://github.com/<your-username>/<your-repo-name>.git
   
   ```

2. Open `Medical dashboard.pbix` in **Microsoft Power BI Desktop** (`2026.09` or later).

3. Start on the **KPI** page and use the KPI buttons or right-hand slicers to explore.

## Author & License

* **Author**: `[Your Name]` — [GitHub](https://github.com/your-username) · [LinkedIn](https://linkedin.com/in/your-profile)

* **License**: [MIT](https://www.google.com/search?q=LICENSE)
