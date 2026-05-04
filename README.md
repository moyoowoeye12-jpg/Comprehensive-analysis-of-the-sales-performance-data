# Comprehensive-analysis-of-the-sales-performance-data
This technical report serves as a strategic performance review of global sales operations. It bridges the gap between raw transactional data and executive decision-making by transforming over 350 individual line items into a structured narrative of business health.





<img width="1197" height="665" alt="Dashboard" src="https://github.com/user-attachments/assets/0ad140db-777b-4896-b03f-5beb85a17ae9" />









Introduction

Objective of the Project: The primary goal of this report is to analyze sales trends and regional performance for the first quarter (Q1) to identify growth drivers and underperforming segments. Problem Being Addressed: The business needs to understand which regions, salespersons, and products are contributing most to the total revenue of $435.07K to optimize resource allocation. Key Datasets and Methodologies: This analysis utilizes the raw_dataset_Used_2.xlsx file. Methodologies include data cleaning, pivot table summarization, and trend analysis using time-series data. 





Story of Data

• Data Source: Internal transaction records representing North American sales. 

• Data Structure: The dataset contains 369 entries with columns including Order Date, Customer ID, Region, Salesperson, Product Name, and Revenue. 

• Important Features: Key variables used for this analysis are Region (geographic performance), Revenue (financial impact), and Quantity (demand volume). 

• Data Limitations: Approximately 21% of "Shipped Date" entries and 28% of "Payment Type" entries were missing in the raw file, which may impact logistics and cash flow analysis. 






Data Splitting and Preprocessing

• Data Cleaning: Duplicates were checked, and product categories were standardized. Records with null product names (3 entries) were handled to ensure calculation accuracy.
 
• Data Transformations: Dates were grouped by month to facilitate the "Monthly Trend" view seen in the dashboard.
 
• Industry Context: This data pertains to the Retail/Wholesale industry, specifically focusing on beverages and dried goods. 

• Stakeholders: Senior Management, Regional Sales Leads, and the Inventory Procurement team. 






Pre-Analysis

• Key Trends: Initial observation shows a significant revenue peak in June and December, suggesting strong end-of-quarter performance or seasonal demand. 

• Potential Correlations: There appears to be a strong correlation between the North region and higher average order values compared to other territories. 



In-Analysis

• Analysis Techniques: Pivot Tables were used to aggregate revenue by salesperson and region. Advanced formulas were used to calculate the Total Quantity Purchased (20,592). 

• Findings:

o Nancy Freehafer is the leading salesperson with $104,252 in revenue. 

o The North Region is the top-performing territory, contributing $141,680 (32.57% of total revenue). 




Post-Analysis and Insights

• Key Findings: The analysis confirms that while the North leads in revenue, the West region has the highest transaction frequency but lower average revenue per sale. 

• Comparison: Initial expectations assumed even distribution across regions, but the North's dominance (nearly 1/3 of total sales) was a significant outlier. 





Data Visualizations & Charts

• Regional Trend (Donut Chart): Visualizes the revenue split: North (32.57%), East (24.89%), South (21.57%), and West (20.97%). 

• Monthly Revenue Trend (Line Graph): Shows fluctuations throughout the year, with a notable dip in July before recovery. 

• Product Showcase Table: Highlights Curry Sauce as a major revenue generator ($69,000) compared to lower-performing items like Boysenberry Spread. 





Recommendations and Observations

• Actionable Insight: Replicate the North region's sales strategy in the West to increase the average order value. 

• Business Decision: Increase inventory for high-revenue products like Coffee and Crab Meat during the Q4 peak observed in the monthly trend. 

• Unexpected Outcome: Mariya Sergienko has the lowest revenue among featured salespersons ($42K), despite high activity, suggesting a need for coaching on high-ticket sales. 






Conclusion

• Key Learnings: Q1 performance was robust, anchored by the North region and top-tier salespersons.

• Limitations: The lack of complete shipping and payment data limits the ability to analyze fulfillment efficiency. 

• Future Research: A deeper dive into customer-specific loyalty trends is recommended to understand why ‘Company AA’ and ‘Company D’ are recurring high-volume clients. 





References & Appendices

• References: raw_dataset_Used_2.xlsx, Sales Performance Dashboard (Q1). 

• Appendices: Includes the full SQL data cleaning script and Pivot Table raw outputs used to generate the 20,592-quantity metric. 
