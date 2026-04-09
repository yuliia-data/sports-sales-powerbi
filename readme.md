# 📊 Sales Analysis Dashboard — Sportswear Retail Chain
 
**Power BI** | Retail Analytics | 2021–2023
 
---
 
## 🗂️ Project Overview
 
End-to-end sales performance dashboard for a sportswear retail chain
with **12 stores across 3 cities** (Kyiv, Kharkiv, Dnipro).
Built as a final project during Power BI training.
 
The dashboard enables management to monitor sales performance,
identify underperforming locations, track brand dynamics, and
control operational expenses against budget.
 
---
 
## 📈 Dashboard Pages
 
| Page | Description |
|------|-------------|
| Sales Overview | Revenue, plan vs actual, city & store breakdown |
| Brand Analysis | Nike / Adidas / Puma / Reebok dynamics |
| Operating Costs | Budget vs actual by store and cost category |
| Average Ticket | Customer segmentation by age, channel, top clients |
| Sales vs SPLY | Year-over-year comparison with store share |
| Inventory | Stock levels, sold/remaining by SKU and store |
| Profit Analysis | Waterfall: Revenue → COGS → Gross → OpEx → Net |
 
---
 
## 🔍 Key Insights
 
- **+40% YoY revenue growth** across the network
- Profit plan fulfillment only **20%** — driven by high OpEx in Kyiv
- **Kyiv** = 58% of total revenue, but near-zero net profit (-770)
- **Best store**: Shop #8 (Dnipro) — profit 354 896, highest ROI
- **Loss-making**: Shop #11 (Kharkiv) — net loss -74 443
- Nike leads by revenue (8M), Puma is the weakest brand (5M)
- Inventory turnover: 83.4% (4 123 units remain unsold)
- Avg. ticket stable at 3 000–4 000 across all customer segments
 
---
 
## 🛠️ Tech Stack
 
| Tool | Usage |
|------|-------|
| Power BI Desktop | All visualizations, DAX, data model |
| Excel (.xlsx) | Source data (sales, budget, inventory, clients) |
| DAX | KPIs, SPLY, plan vs actual, % execution |
| Power Query | Data transformation and cleaning |
 
---
 
## 📐 Data Model
 
Star schema: Sales fact table connected to dimensions:
Date, Store, Product (Brand/Category), Client, Budget.
 
---
 
## 📁 Repository Structure
 
```
sports-sales-powerbi/
├── data/                            # Source Excel tables
│   ├── budget_sales_stores_1_9.xlsx
│   ├── sales_and_cost_plan.xlsx
│   ├── store_10_sales.xlsx
│   ├── store_11_sales.xlsx
│   └── store_12_sales.xlsx
├── screenshots/            # Dashboard previews
└── README.md
```
 
---
 
## 📸 Dashboard Preview

## Dashboard Navigation

Landing page used for navigation between different Power BI report sections (interactive menu with buttons).

![Navigation Page](screenshots/navigation_page.png)

### Sales
![Sales](screenshots/sales.png)

### Sales by Brand
![Sales by Brand](screenshots/sales_by_brand.png)

### Operating Expenses
![Operating Expenses](screenshots/operating_expenses.png)

### Profit
![Profit](screenshots/profit.png)

### Average Order Value
![Average Order Value](screenshots/average_order_value.png)

### Sales vs SPLY
![Sales vs SPLY](screenshots/sales_vs_sply.png)

### Inventory
![Inventory](screenshots/inventory.png)
 
---

## 📌 Author

**Yuliia Nadtocha**  
[LinkedIn](https://www.linkedin.com/in/yuliia-nadtocha)