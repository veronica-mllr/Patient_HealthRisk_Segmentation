# Patient_HealthRisk_Segmentation
Patient health risk segmentation using Python and K-Means clustering

## Project Overview
This project segments hospital patients into **Low, Moderate, High, and Very High** risk groups using **Python** and **K-Means clustering**. The analysis is based on demographics, lifestyle factors, and major health conditions.

## Dataset
Data was obtained from [Hospital Admissions Data by Ashish Sahani on Kaggle](https://www.kaggle.com/datasets/ashishsahani/hospital-admissions-data).

## Key Findings
- Most patients are in the **Moderate risk** group.  
- **Very High risk** patients are mainly linked to **AKI, Heart Failure, and CAD**.  
- Higher risk is more common in **older adults, males, and urban patients**.  
- Risk levels vary through the year: Moderate peaks in March, High in May, Very High in November.

## Recommendations
- **Targeted screening for males** in urban areas, especially for AKI, Heart Failure, and CAD.  
- **Preventive lifestyle programs** in urban regions focusing on diet, exercise, and stress management.  
- **Enhanced monitoring** during peak months (March, May, November) to anticipate higher-risk admissions.  
- **Early interventions** for older patients with multiple comorbidities to prevent progression to High or Very High risk.  

## Tools Used
- Python, Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn (K-Means clustering)

## Conclusion
The project shows how **data-driven segmentation** can help hospitals identify high-risk patients, improve care planning, and support preventive healthcare.
