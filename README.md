# HEALTHCARE-ANALYSIS-REPORT
This healthcare dataset contains detailed patient-level information used to analyze hospital operations, patient demographics, medical conditions, treatment patterns, and financial performance. It reflects how patients move through the healthcare system from admission to discharge and includes both clinical and administrative data points.

# Dataset Used
<a href="https://github.com/Imayorrr/HEALTHCARE-ANALYSIS-REPORT/blob/main/healthcare_dataset.xls">Dataset used</a>

## Objectives
1.	Know the number of patients by medical condition.
2.	Blood type distribution.
3.	Gender count
4.	Medication distribution.
5.	Doctors who treated the most patients.
6.	Admissions over time.

<img width="720" height="353" alt="Screenshot 2025-12-04 224731" src="https://github.com/user-attachments/assets/cbee2fd0-7550-4117-a6c3-d3308ae4efc9" />

## Data Cleaning process
1. The dataset has 55,501 rows and 15 columns.
2. The name column has inconsistencies in the text formats so I changed it to proper formats.
3. I checked for blanks but there were no blanks.
4. Then I checked for duplicate values and there were 534 duplicate values, and I removed them, I after removing duplicates values, there were 54,967 rows and 15 columns left.
5. The “billing amount” column had inconsistencies with the numbering format, I converted it to just numbers. Then I rounded it up to two decimal places, then I added the dollar sign to it.
6. The year of admission was from 2019 to 2024
7. Discharge date was also from 2019 to 2024

# Analysis insights and recommendation   

# 1. Medical Conditions
All listed medical conditions Arthritis, Diabetes, Hypertension, Cancer, Obesity, Asthma have similar patient counts (around 7.8K–8.0K each).
## Insights
*	Distribution is very evenly spread; no single condition dominates the patient population.
*	This suggests a broad case mix, indicating the hospital deals with a wide range of chronic diseases.
## Recommendations
*	Allocate medical resources (doctors, medications, facilities) evenly across these conditions.
*	Monitor changes over time to identify rising or declining disease trends.

# 2.	Patients Blood Type Distribution
*The chart shows that almost all blood types B+, AB+, A−, B−, A+, AB−, O+ each have a count of approximately 6.0K patients. The only exception is O−, which is slightly lower at 5.9K.
*Overall, the distribution is even and balanced, with no blood type significantly over- or under-represented.
## Insights
*	The near-equal distribution indicates a diverse patient population with good representation across all blood groups.
*	O−, the universal donor, is the least common blood type in the dataset, which aligns with real-world blood type distribution patterns.
*	Balanced representation means demand for blood products is likely consistently distributed across all types.
## Recommendations
*	Increase O− blood donation efforts because it is crucial for emergency use but naturally less common.
*	Maintain balanced inventory levels for all other blood types since demand appears evenly spread.
*	Consider tracking usage patterns (e.g., which blood types are used most in transfusions) to optimize blood bank supply chains.
*	Implement forecasting models to predict future blood supply needs based on patient volume and seasonal trends.

# 3.	Gender Count
*	Male: 27.5K (50.02%)
*	Female: 27.47K (49.98%)
## Insights
*	Patient gender distribution is perfectly balanced.
*	This removes gender bias in healthcare resource allocation.
## Recommendations
*	Maintain gender-neutral health policies since both genders use services equally.
*	Investigate if certain medical conditions differ by gender to improve targeted preventions.

# 4.	Medication Distribution
All medications (Lipitor, Ibuprofen, Aspirin, Paracetamol, Penicillin) show identical usage (9.4K each).
## Insights
*	High and evenly distributed medication usage suggests common conditions like pain, infection, cholesterol management.
*	Indicates stable demand for essential drugs.
## Recommendations
*	Maintain consistent stock levels for all essential drugs.
*	Explore whether high usage of certain medications relates to chronic disease patterns.

# 5.	Doctors Who Treated The Most Patients.
*	Michael Smith treated the most patients (27).
*	Other doctors treated between 17–22 patients.
## Insights
*	Some doctors (e.g., Michael Smith) are handling higher workloads.
*	Maybe due to popularity, specialization, or uneven scheduling.
## Recommendations
*	Investigate workload distribution and consider shifting patient assignments for fairness and burnout prevention.
*	Identify what drives higher patient loads (expertise, reputation, or scheduling).

# 6.	Admissions Over Time
*	2019: 7.3K
*	2020: 11.2K (peak)
*	2021: 10.8K
*	2022: 10.9K
*	2023: 10.9K
*	2024: 3.8K (sharp decline)
## Insights
*	Spike in 2020 likely due to pandemic-related admissions.
*	Admissions stabilized around 10.8K–10.9K afterwards.
*	2024 shows a sudden drop, which may indicate:
1.	Reduced hospital visits
2.	New policy changes
3.	Shift toward outpatient care
## Recommendations
* investigate reasons for the decline in 2024 (e.g., alternative care models, seasonal patterns).
*	Plan capacity and staffing based on long-term stable trend (11K per year).

# Conclusions
The report shows a well-balanced patient population across gender, conditions, and medications, with stable admissions except for a drop in 2024 that needs review. Financial performance is strong, supported by high patient volume, and the average age of 51 highlights the importance of chronic disease care. Doctor workload is mostly even, though a few handle more patients and may need support. Overall, operations are stable with opportunities to improve staffing balance and strengthen preventive healthcare.

















