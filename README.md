# 🏥 Hospital Integrated Data Analysis System (Power BI)

An end-to-end Power BI analytics project integrating **15 hospital datasets** across clinical, financial, HR, resource, inventory, lab, and patient-feedback domains—built on a **Star Schema** with **30+ KPIs** and **8 interactive dashboard pages**.

---

## 📌 Project Overview

Hospital leadership often deals with fragmented Excel/CSV exports, slow manual reporting, blind spots in patient journeys, untracked billing/discounts, and reactive inventory management. This project unifies those sources into a single decision-support model to track:

- **Patient Management:** Appointments, admissions, discharges, length of stay, and surgeries.
- **Financial Analysis:** Revenue streams (room, surgery, medicine, lab tests, doctor fees), discounts, paid vs. pending amounts, and payment methods[cite: 1].
- **Resource Management:** Bed occupancy rates, room capacity, and department utilisation[cite: 1].
- **Inventory & Supply:** Stock levels, reorder alerts, expiry tracking, and supplier coverage[cite: 1].
- **Clinical & Feedback:** Diagnostic test patterns, doctor workload, and patient satisfaction ratings[cite: 1].

---

## 🖼️ Dashboard Screenshots

> Save your 7 images inside a `screenshots/` folder in the repository root using the filenames below (or update the `src` paths to match your files).

### 1. Home Page
<img src="D:\Raghav\SpeedUpInfo Tech\PowerBI\Project_1\photos\Home Page.png" alt="Home Page" width="100%" />

### 2. Overview Page
<img src="D:\Raghav\SpeedUpInfo Tech\PowerBI\Project_1\photos\Overview Page.png" alt="Overview Page" width="100%" />

### 3. Patient Page
<img src="D:\Raghav\SpeedUpInfo Tech\PowerBI\Project_1\photos\Patient Page.png" alt="Patient Page" width="100%" />

### 4. Doctor Page
<img src="D:\Raghav\SpeedUpInfo Tech\PowerBI\Project_1\photos\Doctor Page.png" alt="Doctor Page" width="100%" />

### 5. Hospital Page
<img src="D:\Raghav\SpeedUpInfo Tech\PowerBI\Project_1\photos\Hospital Page.png" alt="Hospital Page" width="100%" />

### 6. Finance Page
<img src="D:\Raghav\SpeedUpInfo Tech\PowerBI\Project_1\photos\Finance Page.png" alt="Finance Page" width="100%" />

### 7. Staff Page
<img src="D:\Raghav\SpeedUpInfo Tech\PowerBI\Project_1\photos\Staff Page.png" alt="Staff Page" width="100%" />

---

## 🔄 End-to-End Architecture & Workflow

1. **Data Collection:** Imported 15 raw hospital tables (`Patients`, `Appointments`, `Hospital Bills`, `Surgery`, `Doctors`, `Departments`, `Staff`, `Beds`, `Rooms`, `Medical Stock`, `Suppliers`, `Medicine_Patients`, `Medical Test`, `Patient_Test`, `Satisfaction Score`)[cite: 1].
2. **Data Cleaning (Power Query):** Removed duplicates, standardized dates and casing/gender values, preserved `NULL` discharge dates for active inpatients, flagged low-stock/expired medicines, and added derived fields (`Length of Stay`, `Age Group`, `Month-Year`, `Net Payable`)[cite: 1].
3. **Data Modelling (Star Schema):** Separated transaction fact tables from master dimension tables with single-direction 1-to-many relationships and a dedicated `Dim_Date` calendar table[cite: 1].
4. **Visualisation (Power BI):** Built 8 report pages with global/page slicers (`Date Range`, `Department`, `Doctor`, `Patient Status`, `Payment Method`, `Gender`, `Blood Group`)[cite: 1].
5. **Reporting & Insights:** Packaged executive findings and operational recommendations[cite: 1].

---

## 🗄️ Data Model (15 Tables)

| Table | Domain | Key / Role |
| :--- | :--- | :--- |
| `Patients` | Clinical | Dimension (`patient_id`) |
| `Appointments` | Clinical | Fact (`appointment_id`) |
| `Surgery` | Clinical | Fact (`appointment_id`) |
| `Hospital Bills` | Finance | Fact (`bill_id`) |
| `Doctors` | HR | Dimension (`doctor_id`) |
| `Departments` | HR | Dimension (`department_id`) |
| `Staff` | HR | Dimension (`staff_id`) |
| `Beds` | Resource | Resource / Occupancy (`bed_id`) |
| `Rooms` | Resource | Dimension (`room_id`) |
| `Medical Stock` | Inventory | Dimension (`medicine_id`) |
| `Suppliers` | Inventory | Dimension (`name`) |
| `Medicine_Patients` | Inventory | Fact (`patient_id` + `medicine_id`) |
| `Medical Test` | Lab | Dimension (`test_id`) |
| `Patient_Test` | Lab | Fact |
| `Satisfaction Score` | Feedback | Fact (`satisfaction_id`) |

---

## 📐 Key DAX Measures

```DAX
Total Patients = COUNTROWS(Patients)

Active Patients = COUNTROWS(FILTER(Patients, Patients[status] = "Admitted"))

Total Revenue = SUM('Hospital Bills'[total_amount])

Paid Revenue = SUM('Hospital Bills'[paid_amount])

Pending Revenue = [Total Revenue] - [Paid Revenue]

Bed Occupancy % =
DIVIDE(
    COUNTROWS(FILTER(Beds, Beds[status] = "Occupied")),
    COUNTROWS(Beds)
) * 100

Avg Length of Stay =
AVERAGEX(
    Patients,
    DATEDIFF(Patients[admission_date], Patients[discharge_date], DAY)
)

Avg Satisfaction = AVERAGE('Satisfaction Score'[rating])

Low Stock Items =
COUNTROWS(FILTER('Medical Stock', 'Medical Stock'[stock_qty] < 'Medical Stock'[reorder_level]))

Monthly Revenue = CALCULATE([Total Revenue], DATESMTD('Dim_Date'[Date]))
