# 📊 Employee Productivity & Workforce Analytics Dashboard

An interactive, 6-page **Power BI** reporting solution built to monitor workforce efficiency, task completion rates, and quality metrics across **83 employees**, **8 supervisors**, **5 departments**, and **4 office locations**.

---

## 1. Purpose
Operations and HR managers often rely on static spreadsheets that delay quality reviews, obscure workload imbalances across branches, and make it hard to track team-level accountability. This project transforms 1,000 raw operational task records into an intuitive, self-service analytics hub so leaders can:
* Monitor real-time task throughput and efficiency against company benchmarks.
* Pinpoint high-error roles, branches, and seasonal performance dips early.
* Empower stakeholders with clear, plain-English KPI definitions directly inside the report.

---

## 📈 Executive Findings & Strategic Recommendations

### Key Operational Findings
* **Solid Baseline Efficiency with Wide Performer Variance:** Overall organizational efficiency averages **78.71%** across **7.63 average hours per task**, with top-performing individuals reaching **95.55%** while lower-tier outliers dip into the `<60%` review zone.
* **Throughput & Pipeline Balance:** Out of **1,000** assigned tasks, **407 (40.70%)** are completed and **249 (24.90%)** are actively in progress, leaving roughly a third of tasks queued in pending or deferred stages.
* **Localized Error Concentration:** Across **168 total recorded errors**, mistakes cluster unevenly around specific job roles and high-volume hubs such as **Head Office**, rather than spreading evenly across all branches.
* **Seasonal & Departmental Shifts:** Monthly heatmap tracking reveals distinct departmental performance swings (such as peak efficiency surges in **Sales** during mid-year contrasted against mid-year dips in **Finance**).

### Strategic Recommendations for Leadership
1. **Rebalance Pending Backlogs Across Hubs:** Redistribute queued tasks from overloaded hubs (Head Office) to higher-capacity branches to lift the overall **40.70%** completion rate without increasing average working hours.
2. **Launch Targeted QA & Peer Coaching:** Pair high-error roles and underperforming team segments with top-decile performers (`90%+` efficiency) identified on the **Individual Performance** leaderboard to cut the **168-error** footprint.
3. **Establish Monthly Departmental Check-Ins:** Use the **Productivity Heatmap** during monthly supervisor reviews to address seasonal efficiency dips proactively before backlogs accumulate.

---

## 📸 Complete 6-Page Dashboard Gallery

| 1. Executive Overview | 2. Department & Job Role |
| :---: | :---: |
| ![Overview](overview.png) | ![Department & Job Role](department-role.png) |
| **3. Individual Performance** | **4. Supervisor Overview** |
| ![Individual Performance](individual-performance.png) | ![Supervisor Overview](supervisor-overview.png) |
| **5. Productivity Heatmap** | **6. Settings & Data Governance** |
| ![Productivity Heatmap](productivity-heatmap.png) | ![Settings & Governance](settings-governance.png) |

---

## 2. Implementation
Built end-to-end in **Power BI Desktop** using structured data modeling, custom DAX calculations, and a unified visual design system:
* **Data Modeling & DAX Engine:** Organized 10 custom measures into dedicated `KPI Measures` and `Chart & Gauge Measures` folders (`DISTINCTCOUNT`, `DIVIDE`, `CALCULATE` status filters) alongside a chronological `Month Number` sort column to order monthly trends accurately from January to December.
* **Six-Page Interactive Architecture:**
  1. **Overview:** Executive pulse combining 5 color-coded KPI cards, 7 multi-dimensional dropdown slicers, task status bars, completion/in-progress gauges, rating tiers, and branch workload splits.
  2. **Department & Job Role:** Cross-functional comparisons of efficiency, logged hours, error rates, and pending backlogs across `IT`, `Sales`, `HR`, `Finance`, and `Operations`.
  3. **Individual Performance:** Searchable employee drill-down featuring a sortable leaderboard alongside Top 10 rankings for highest efficiency and error volume.
  4. **Supervisor Overview:** Management scorecard evaluating team efficiency, working hours, and error totals across all 8 supervisors.
  5. **Productivity Heatmap:** Color-gradient monthly matrices highlighting seasonal efficiency peaks and location-level error concentrations.
  6. **Settings & Data Governance:** Embedded plain-English KPI dictionary (18 terms), rating benchmarks, and dataset refresh rules.
* **UX & Visual Polish:** Engineered a custom vertical `Page navigator` with active-page highlighting (`#10B981` emerald pill on a `#FFFFFF` sidebar), dark slate headers (`#1E293B`), and suppressed visual filter tooltips for a clean executive interface.

---

## 3. Business Impact
* **Immediate Bottleneck Visibility:** Pinpoints where the **168 errors** and pending tasks concentrate across roles and locations, giving managers clear targets for process improvement.
* **Faster Executive Decision-Making:** Replaces manual spreadsheet consolidation with instant cross-filtering across 7 dimensions (`Year`, `Month`, `Task Status`, `Supervisor`, `Location`, `Job Title`, `Department`), cutting reporting review time from hours to seconds.
* **Self-Service Transparency:** Eliminates metric ambiguity across departments through an integrated data dictionary and clear performance rating cutoffs (`<60%` Poor to `90%+` Excellent).

---

## 📂 Explore the Project
* **Interactive Power BI File:** Download [`EMPLOYEE_PRODUCTIVITY_DASHBOARD_HjWf_3.pbix`](EMPLOYEE_PRODUCTIVITY_DASHBOARD_HjWf_3.pbix) and open in Power BI Desktop.
* **Full 6-Page Visual Walkthrough:** View [`Employee_Productivity_Dashboard.pdf`](Employee_Productivity_Dashboard.pdf) directly in your browser without needing Power BI installed.
