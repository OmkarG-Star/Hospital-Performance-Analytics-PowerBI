🏥 Hospital Performance Analytics Dashboard
Power BI | DAX | Power Query | Healthcare Analytics
<img width="1144" height="655" alt="Dashboard" src="https://github.com/user-attachments/assets/6c006478-9002-4576-9631-2454ee296137" />
📋 Project Overview
An end-to-end Power BI dashboard for hospital performance analytics. Analyses 800 patient records and 120 field executive entries to generate real-time KPIs, identify revenue patterns, track doctor performance, and monitor field team productivity — directly aligned with healthcare business analytics requirements.

🎯 Business Objective
Help hospital management make data-driven decisions on:

Revenue optimisation across departments
Doctor performance and patient volume tracking
Referral channel investment priorities
Field executive target achievement monitoring
OPD vs IPD service mix planning


📊 Live Dashboard Preview
KPIValue💰 Total Revenue₹18.73M🧍 Total Patients800📈 Referral Conversion Rate63.25%🎯 Field Team Target Achievement93.23%

🛠️ Tools & Technologies
ToolUsagePower BI DesktopDashboard development & visualisationDAXKPI measures & calculated columnsPower QueryData transformation & cleaningExcel / CSVSource data preparation

📁 Dataset Details
📄 hospital_patient_data.csv — 800 Records
ColumnDescriptionPatient_IDUnique identifierMonthVisit month (Jan–Dec 2024)DoctorAssigned doctor nameDepartmentCardiology, Orthopaedics, Neurology, etc.Patient_TypeOPD or IPDReferral_ChannelDoctor Referral, Walk-In, Corporate, etc.Revenue_INRRevenue generated per visitConvertedYes / No — referral conversionRegionPune area (Baner, Kothrud, etc.)
📄 field_executive_data.csv — 120 Records
ColumnDescriptionMonthJan–Dec 2024ExecutiveField executive nameRegionArea assignedTarget_VisitsMonthly targetActual_VisitsActual visits completedReferrals_GeneratedReferrals submittedConversion_Rate_Pct% converted to patients

📈 Dashboard Visuals
VisualTypeInsightKPI Cards (4)CardRevenue, Patients, Conversion%, Target%Monthly TrendLine ChartPatient volume trend Jan–Dec 2024Referral ChannelsDonut ChartPatient distribution by acquisition channelDepartment RevenueBar ChartRevenue comparison across 8 departmentsDoctor PerformanceColumn ChartRevenue & patients per doctorExecutive PerformanceBar ChartTarget vs Actual visits per executive

🔍 DAX Measures Used
dax-- Total Revenue
Total Revenue = SUM(hospital_patient_data[Revenue_INR])

-- Total Patients
Total Patients = COUNTROWS(hospital_patient_data)

-- Referral Conversion Rate
Conversion Rate = 
DIVIDE(
    COUNTROWS(FILTER(hospital_patient_data, 
    hospital_patient_data[Converted] = "Yes")),
    COUNTROWS(hospital_patient_data), 0
) * 100

-- Field Team Target Achievement
Target Ach % = 
DIVIDE(
    SUM(field_executive_data[Actual_Visits]),
    SUM(field_executive_data[Target_Visits]), 0
) * 100

💡 Key Business Insights

📌 Doctor Referral channel achieves ~68% conversion rate vs Walk-In at ~45% — invest in doctor relationship programs for better ROI


📌 IPD revenue per patient is 15–20x higher than OPD — tracking IPD conversion separately is critical for revenue planning


📌 Oncology & Cardiology are top revenue-generating departments — strategic focus needed for growth


📌 Field executives below 80% target are highlighted in red via conditional formatting — enabling immediate management action


📌 Monthly trend shows patient volume seasonality — helps in staff and resource planning


🔮 Filters & Slicers
The dashboard has 3 interactive slicers:

📅 Month — Filter by any month (Jan–Dec 2024)
🏥 Patient Type — Toggle between OPD / IPD
🏢 Department — Filter by specific department

Hospital-Performance-Analytics-PowerBI/
│
├── 📊 Hospital_Performance_Dashboard.pbix   ← Power BI file
├── 📄 hospital_patient_data.csv             ← Patient records
├── 📄 field_executive_data.csv              ← Field exec records
├── 🖼️ dashboard_screenshot.png              ← Dashboard preview
└── 📋 README.md                             ← Project documentation

1. Download Power BI Desktop (free):
   https://aka.ms/pbidesktopstore

2. Clone or download this repository

3. Open Hospital_Performance_Dashboard.pbix
   in Power BI Desktop

4. All visuals load automatically
   with the CSV data files

   🎓 Skills Demonstrated

✅ Power BI dashboard development
✅ DAX measures & calculations
✅ Power Query data transformation
✅ KPI definition & tracking
✅ Healthcare domain analytics
✅ MIS reporting & visualisation
✅ Conditional formatting
✅ Business insight generation


🔮 Future Enhancements

 Add SQL backend for real-time data
 Build predictive model for patient volume
 Add bed occupancy & OT utilisation KPIs
 Deploy as web app using Streamlit + Python
 Add GenAI chatbot for dashboard Q&A (RAG)


👤 About the Author
Omkar Gadhave
Data Analyst | Pune, India
3+ years of experience in MIS reporting, Power BI dashboards, Python, SQL, and Machine Learning. Pursuing MBA in Finance (594/600 — 98.9%).

