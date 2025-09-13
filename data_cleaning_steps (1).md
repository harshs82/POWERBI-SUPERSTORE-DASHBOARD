# 🧹 Data Cleaning & Preprocessing Steps (Power BI)

All data cleaning for this project was performed directly in **Power BI Model View** using Power Query and data modeling techniques.  
Below are the steps followed:

---

## 🔎 Steps Performed

1. **Data Import**
   - Loaded raw sales data into Power BI.  
   - Connected multiple tables (Sales, Products, Customers, Regions, etc.).  

2. **Handling Missing Values**
   - Replaced null values with appropriate defaults (0 for numerical fields, "Unknown" for categorical fields).  
   - Removed rows with incomplete essential fields.  

3. **Removing Duplicates**
   - Checked for and removed duplicate rows in sales transactions.  
   - Ensured unique identifiers (CustomerID, ProductID, OrderID).  

4. **Data Transformation**
   - Split and merged columns where necessary.  
   - Converted data types (e.g., dates, numbers, text).  
   - Created calculated columns and measures for KPIs.  

5. **Table Relationships**
   - Established relationships between Sales, Products, Customers, and Region tables.  
   - Defined primary and foreign keys for smooth cross-filtering.  

6. **Normalization**
   - Standardized naming conventions for columns.  
   - Ensured consistent units (e.g., revenue in USD).  

7. **Business Logic**
   - Added calculated fields (Profit, Discount %, Sales Growth %).  
   - Created DAX measures for forecasting and KPIs.  

---

## ✅ Final Output
- Clean and well-structured data model ready for analysis.  
- Optimized relationships between tables for faster dashboard performance.  
- Dataset prepared for forecasting and interactive filtering in Power BI.  
