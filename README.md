# Hospital Patient Experience & Operations Analytics

## Project Overview

This project analyses a synthetic hospital patient interaction dataset to identify patient experience signals, operational issues, department performance, and opportunities for improvement.

The project aims to support hospital management through data analysis, machine learning, and interactive dashboard visualisation.

**Dataset:** Hospital_100_Patients_ML_Dataset.csv

**Records:** 100

**Columns:** 29

**Scenarios:** 20

**Variants:** 5 per scenario

> Note: This is a synthetic educational dataset and does not represent real patients or actual hospital performance.

## Project Files

| File | Description |
|---|---|
| Hospital_100_Patients_ML_Dataset.csv | Hospital patient interaction dataset |
| lab.docx | Project requirements and analysis |
| README.md | Project documentation |

## Dataset Description

The dataset contains 100 synthetic hospital interaction records covering 20 different hospital operational scenarios.

### Column Information

1. Patient_ID
2. Record_ID
3. Record_Origin
4. Interaction_Date
5. Month_Num
6. Quarter
7. Day_of_Week
8. Is_Weekend
9. Interaction_Hour
10. Shift
11. Scenario
12. Variant
13. Main_Domain
14. Sub_Category_1
15. Sub_Category_2
16. Responsible_Department
17. Priority_Level
18. Priority_Score
19. Target_SLA_Minutes
20. Nurse_Opening_Style
21. Doctor_Opening_Style
22. Dialogue_Word_Count
23. Issue_Word_Count
24. Patient_Informed_Flag
25. Structured_Handover_Flag
26. Issue_Summary_Text
27. Suggested_Follow_Up_Text
28. Patient_Experience_Signal
29. Target_Is_Negative

## Hospital Scenarios

1. Delayed medication administration
2. Patient call-bell response
3. Discharge instructions clarification
4. Missing allergy documentation
5. Fall-risk precautions
6. Delayed test result communication
7. Room cleanliness concern
8. Pain reassessment documentation
9. Handover information gap
10. Visitor policy confusion
11. Equipment availability
12. Dietary request mismatch
13. Specimen collection delay
14. Patient identity check
15. Interpreter support request
16. Noise complaint overnight
17. Follow-up appointment confusion
18. Ward transfer coordination
19. Patient privacy concern
20. Supply stock-out

## Dataset Statistics

| Metric | Value |
|---|---:|
| Total Records | 100 |
| Total Columns | 29 |
| Negative Experience Signals | 55 |
| Neutral / Operational Signals | 45 |
| High Priority Records | 55 |
| Medium Priority Records | 45 |
| Duplicate Patient IDs | 0 |
| Duplicate Record IDs | 0 |
| Missing Values | 90 |

All missing values occur in the Sub_Category_2 column.

## Department Distribution

| Department | Records |
|---|---:|
| Nursing Operations | 20 |
| Patient Relations & Admin | 15 |
| Clinical Governance & HIM | 15 |
| Diagnostics & Lab | 10 |
| Care Coordination | 10 |
| Biomedical & Supply Chain | 10 |
| Environmental Services | 10 |
| Pharmacy & Nursing | 5 |
| Food & Nutrition Services | 5 |

## Dashboard Features

The proposed interactive dashboard includes:

- Total patient interaction KPI
- Negative and neutral experience percentages
- High-priority issue monitoring
- Patient experience analysis
- Department-wise performance analysis
- Monthly and quarterly trends
- Shift-wise operational analysis
- Scenario-wise issue analysis
- Priority distribution
- Management recommendations

## Data Validation

The dataset was checked for:

- Exactly 100 records.
- Exactly 29 columns.
- Unique Patient_ID and Record_ID values.
- Five variants for each of the 20 scenarios.
- Correct date-related calculations.
- Consistent priority scores.
- Correct machine learning target labels.
- Missing values.

## Technologies Used

- Microsoft Excel
- Python
- Pandas
- Machine Learning
- Data Analytics
- Data Visualization
- Prompt Engineering

## Python Usage

```python
import pandas as pd

df = pd.read_csv("Hospital_100_Patients_ML_Dataset.csv")

print(df.head())

print(df.shape)

print(df.info())

print(df.isnull().sum())

print(df["Patient_Experience_Signal"].value_counts())

print(df["Responsible_Department"].value_counts())
