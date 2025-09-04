# 📊 E-Commerce Sales Analysis (Power BI)

An interactive **Power BI dashboard** analyzing sales performance of an e-commerce company across states, categories, customers, and payment modes. The dashboard provides insights into revenue, profit trends, and customer behavior with drill-down views by quarter and state.

---

## 📑 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#problem-statement">Problem Statement</a>
- <a href="#dataset">Dataset</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#tools--technologies">Tools \& Technologies</a>
- <a href="#methods">Methods</a>
- <a href="#dashboard--insights">Dashboard & Insights</a>
- <a href="#key-insights">Key Insights</a>
- <a href="#results--conclusion">Results \& Conclusion</a>
- <a href="#author--contact">Author \& Contact</a> 

---
<h2><a class="anchor" id="overview"></a>📖 Overview</h2>

The goal of this project was to develop a business intelligence dashboard for monitoring e-commerce sales.  
The dashboard helps stakeholders track sales, profit, and customer behavior across multiple dimensions such as states, product categories, and payment modes.

---
<h2><a class="anchor" id="problem-statement"></a>❓ Problem Statement</h2>

The company wants to understand:
- Which states/customers contribute most to sales.  
- Seasonal/quarterly variations in profit and sales.  
- Impact of product categories and sub-categories on revenue.  
- Customer preferences in payment methods.  
- How can this information help in better decision-making?

---
<h2><a class="anchor" id="dataset"></a>📊 Dataset</h2>

**Dataset:**  
- **Orders.csv**: Customer orders with sales, profit, quantity, state, and category details.  
- **Details.csv**: Additional product and transaction details.    
- **Key fields**: `OrderID, CustomerName, State, Category, Sub-Category, Sales, Quantity, Profit, PaymentMode, Date`

---
<h2><a class="anchor" id="project-structure"></a>📂 Project Structure</h2>

```
Ecommerce-Sales-Dashboard/
│
├── 📄 README.md                 # Detailed project documentation
│
├── 📂 Dashboard
│   └── Ecommerce_Sales.pbix     # Power BI dashboard file
│
├── 📂 Outputs                   # Exported images of dashboards
    ├── Main_Dashboard.png
    ├── Q1.png
    ├── Q2_MAHARASHTRA.png
    ├── Q3_MADHYA_PRADESH.png
    └── Q4.png
```

---
<h2><a class="anchor" id="tools--technologies"></a>🛠 Tools & Technologies</h2>

- **Power BI** → Dashboard creation & visualization.  
- **CSV Data Files** → Sales, orders, and customer details.  
- **Excel** → Pre-processing and data cleaning.  
- **Version Control:** Git \& GitHub  

---
<h2><a class="anchor" id="methods"></a>🔎 Methods</h2>
   
1. **Data Import & Cleaning**
   – Checked for missing values, corrected data types, standardized columns.  
2. **Data Modeling**
   – Relationships built between orders, customers, and sales details.  
3. **Dashboard Creation**
   – Designed interactive Power BI dashboard with filters for **Quarter & State**.  
4. **KPI Calculation**
   – Sales, Profit, Quantity, Average Order Value (AOV).  
5. **Visual Analysis**
    – Trends analyzed using bar charts, line charts, pie charts and donut charts.   
 
---
<h2><a class="anchor" id="dashboard--insights"></a>📊 Dashboard & Insights</h2>


### 🔹 Main Dashboard – Overall E-commerce Sales  
![Main Dashboard](Outputs/Main_Dashboard.png)  
- Total Sales Amount: **438K**  
- Total Quantity Sold: **5615**  
- Total Profit: **37K**  
- Average Order Value (AOV): **121K**  
- Maharashtra leads in sales, followed by Madhya Pradesh and Uttar Pradesh.  
- Clothing category dominates with **63% share** of total quantity.  
- COD (Cash on Delivery) is the most preferred payment mode (**44%**).  

---

### 🔹 Q1 Dashboard (Jan–Mar)  
![Q1 Dashboard](Outputs/Q1.png)  
- Sales Amount: **161K** | Profit: **26K** | AOV: **44K**  
- Consistent sales growth across January to March.  
- Printers and Phones drive the highest profit margins.  
- Major states: Maharashtra & Madhya Pradesh.  

---

### 🔹 Q2 Dashboard (Apr–Jun, Maharashtra Focus)  
![Q2 Dashboard](Outputs/Q2_MAHARASHTRA.png)  
- Sales Amount: **21K** | Profit: **784** | AOV: **6399**  
- **April shows strong profits**, but May & June see a dip.  
- Sub-categories: Phones and Sarees dominate sales.  
- COD remains the leading payment mode (**44%**).  

---

### 🔹 Q3 Dashboard (Jul–Sep, Madhya Pradesh Focus)  
![Q3 Dashboard](Outputs/Q3_MADHYA_PRADESH.png)  
- Sales Amount: **23K** | Profit: **589** | AOV: **5123**  
- **August is the peak profit month**.  
- Clothing category contributes the most to overall quantity.  
- Sub-categories: Tables and Electronic Games perform strongly.  

---

### 🔹 Q4 Dashboard (Oct–Dec)  
![Q4 Dashboard](Outputs/Q4.png)  
- Sales Amount: **118K** | Profit: **127K** | AOV: **33K**  
- Maharashtra leads in Q4, followed by Madhya Pradesh.  
- **November shows maximum profit growth.**  
- Sub-categories: Printers, Sarees, and Chairs dominate.  
- COD (44%) & UPI (22%) are key payment modes.  

---
<h2><a class="anchor" id="key-insights"></a>📈 Key Insights</h2>

- Maharashtra is the top-performing state.  
- Clothing contributes the majority of sales volume.  
- Printers and Phones yield the highest profits.  
- COD dominates as the most popular payment option.  
- Seasonal variations affect sales, with **Q4 showing maximum profit growth**.  

--- 
<h2><a class="anchor" id="results--conclusion"></a>✅ Results & Conclusion</h2>

The Power BI dashboard enabled quick and interactive monitoring of sales performance.  
Stakeholders can now make **data-driven decisions** regarding product focus, state-level marketing strategies, and payment offerings.  

---
<h2><a class="anchor" id="author--contact"></a>👨‍💻 Author \& Contact</h2>

👤 **Golla Sai Deep**

Aspiring Data Scientist

📧 Email: saideepcct@gmail.com

[![GitHub](https://img.shields.io/badge/GitHub-Profile-black?logo=github)](https://github.com/saideep-21)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-blue?logo=linkedin)](https://www.linkedin.com/in/saideep04)  





