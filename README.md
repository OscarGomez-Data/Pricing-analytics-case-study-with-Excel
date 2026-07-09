# Pricing-analytics-case-study-with-Excel

## 📌 Overview
This end-to-end pricing analytics project uses Excel to evaluate shipping costs, compare vendor pricing models, identify cost-saving opportunities, and support business decisions.

-Main objective: support business decisions by selecting the most cost-effective Vendor.  

## 📂 Dataset
- **Source:** Data based on Vendors Cost Models’ information.
- **Key variables:** Vendor Cost, Shipment Weight, Destination.
- **Processing:** Review the data in Excel, Apply Cost, QA/Validation Checks, Results Summary & Insights on Excel.

Opcion 1:
![ Access dataset](  https://github.com/OscarGomez-Data/Pricing-analytics-case-study-with-Excel/blob/main/Vendor_Pricing_Analysis.xlsx)  

Opcion 2:
-**Access dataset:** [Download dataset]( Vendor_Pricing_Analysis.xlsx)  


##❓Main Questions
-**In Excel**:
- Apply costs for each vendor to the shipment data.
- Overview of vendor price by product and country.
- Review and document any assumptions, gaps, or validation checks you used.

## 🛠️ Methodology
- **Tools used:** Excel and Power Point.
- **Steps:**  
  Step 1: Understand the data.
  Step 2: Data Cleaning and Validation. 
  Step 3: Apply costs (Tab Shipment Analysis). 
  Step 4: QA/validation Checks.
  Step 5: Results Summary & Insights.

![ Access all the steps detailed here]( https://github.com/OscarGomez-Data/Pricing-analytics-case-study-with-Excel/blob/main/Vendor_Pricing_Analysis.pdf )  


**Access all the steps detailed here: ** [Download file]( Vendor_Pricing_Analysis.pdf)  


## 📈 Calculations and formulas:
**Vendor 1**
•	Round shipment weights up to the nearest whole pound. 
•	Applied INDEX/MATCH lookup by weight tier and destination country.
**Vendor 2**
•	Use INDEX/MATCH to retrieve rates: Rate Per Piece and Rate Per Pound. 
•	Applied pricing formula: Rate Per Piece + (Weight × Rate Per Pound) 
**Vendor 3**
•	Converted LB to KG. 
•	Use INDEX/MATCH to retrieve rates: Rate per piece and Rate per KG. 
•	Applied pricing formula: Rate Per Piece + (Weight KG × Rate Per KG)

## 📊 Key Results
-**In Excel**:
--Analyzed **450 international shipments** across **5 destination countries**. 
- Compared **three vendor pricing models** with different charging structures. 
- Identified the lowest-cost vendor for each shipment and destination. 
- Calculated average shipping cost per vendor. 

## 📊 Visualization
-Here you can see the Excel Visualizations:  
**Average Cost By Vendor**
Objective: Compare average costs between vendors. 
 
![Imagen 1](Imagen1.png)

**Shipment Count by Country**
 Objective: Understand Geographic differences.
 
![Imagen 3](Imagen3.png)

**Average Cost by Country and Vendor**
 Objective: Understand the volume of distribution.
 
![Imagen 2](Imagen2.png)

**Max/Min shipment costs**
 Objective: Identify extremes, possible outliers, and expensive shipments.   
 
![Imagen 4](Imagen4.png)

-Here you can see the full dashboard:  

![ Access full dashboard](  https://github.com/OscarGomez-Data/Pricing-analytics-case-study-with-Excel/blob/main/Vendor_Pricing_Analysis.xlsx)  

## ✅ Conclusions and Recommendations
# Vendor Cost Analysis Report

## 📊 Conclusions

**Conclusion 1 — Vendor 1 was the most cost-efficient vendor**
Vendor 1 showed the lowest overall average shipping cost at $7.44 per shipment, significantly lower than Vendor 2 ($30.19) and Vendor 3 ($15.31). This suggests that Vendor 1 provided the most cost-efficient pricing structure across the analyzed shipment data.
________________________________________
**Conclusion 2 — Vendor 2 showed the highest pricing variability**
Vendor 2 demonstrated the highest pricing variability across countries and shipment weights, with shipment costs ranging from $3.72 to $101.85. This indicates that Vendor 2’s pricing model is highly sensitive to shipment weight, particularly for destinations with elevated rate-per-pound pricing such as AU.
________________________________________
**Conclusion 3 — Vendor 3 provided moderate pricing performance**
Vendor 3 maintained a mid-range pricing structure, with an overall average cost of $15.31 per shipment. While generally more expensive than Vendor 1, Vendor 3 appeared more stable than Vendor 2 in most shipment scenarios.
________________________________________
**Conclusion 4 — DE represented the highest shipment volume**
Germany (DE) represented the highest shipment volume with 164 shipments, followed by AF and GB. High-volume destinations may represent the largest opportunity for cost optimization and vendor negotiation strategies.
________________________________________
**Conclusion 5 — Unsupported country limitation**
Shipments to AF could not be priced due to unavailable vendor rate information across all vendor pricing tables. These records were excluded from cost calculations and identified as a data limitation within the analysis.
## ✅ Recommendations

**Recommendation 1 — Prioritize Vendor 1 for cost efficiency**
Based on the analysis, Vendor 1 appears to be the strongest candidate for overall cost efficiency due to its consistently lower pricing structure across supported destinations.
________________________________________
**Recommendation 2 — Review Vendor 2 pricing strategy for AU shipments**
Vendor 2 pricing should be carefully reviewed for AU shipments, as the high rate-per-pound structure generated significantly higher shipment costs compared to the other vendors.
________________________________________
**Recommendation 3 — Evaluate vendor selection by destination and shipment profile**
A destination-based vendor strategy may help optimize shipping costs. Different vendors may perform better depending on shipment weight distribution and regional pricing structures.
________________________________________
**Recommendation 4 — Obtain AF pricing coverage**
Additional pricing information should be obtained for AF shipments to ensure full shipment coverage and avoid gaps in future pricing analyses.

## 👤 Credits and License
- **Author:** Oscar – Industrial Engineer with experience in medical quality and data analytics  
- **License:** MIT  
- **Acknowledgments:** Inspired by quality standards and data analytics best practices  
