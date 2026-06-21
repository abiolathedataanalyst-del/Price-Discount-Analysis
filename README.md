# 🍺 Price & Discount Analysis Dashboard — Power BI

> **Preis- und Rabattanalyse** | A business intelligence solution for evaluating pricing discipline, discount compliance, and revenue impact across customers and products in the GASTRO/beverage distribution sector.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Tools Used](#-tools-used)
- [Key Business Questions](#-key-business-questions)
- [Dashboard Overview](#-dashboard-overview)
- [Key Insights](#-key-insights)
- [Strategic Recommendations](#-strategic-recommendations)
- [Conclusion](#-conclusion)

---

## 📖 Project Overview

This Power BI project delivers a comprehensive **Price and Discount Analysis** for a beverage distribution company operating in the Austrian GASTRO (hospitality) market. The solution evaluates pricing discipline, discount conformity, and revenue impact across multiple customer segments, product categories, and business types.

The dashboard is structured around a core business objective:

> *"Assess pricing discipline, discount compliance, and revenue impact across customers and products."*

The analysis spans over **9,000 transactions** across **€204,000+ in gross revenue**, covering product categories including **Beer (Bier)**, **Non-Alcoholic (Alkoholfrei)**, and **Radler**, segmented by customer class (A–D and unclassified), transaction type (Sale, No Sale, Return/Adjustment), and business type (Betriebstyp).

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Dashboard development, data modelling, DAX measures, and report publishing |
| **DAX (Data Analysis Expressions)** | Custom KPI calculations — price deviation, weighted price variance, revenue impact, discount metrics |
| **Power Query (M Language)** | Data transformation, cleansing, and table shaping |
| **Star Schema Modelling** | Relational data model connecting fact and dimension tables |
| **Microsoft Excel / CSV** | Source data files for transactions, pricing, and discount tables |

---

## ❓ Key Business Questions

The dashboard was built to answer the following strategic and operational questions:

1. **How much net revenue is being generated, and what is the revenue impact of pricing deviations?**
2. **Which business types (Betriebstyp) show the greatest price deviation from standard pricing?**
3. **Which individual customers have the highest negative price deviation — indicating potential over-discounting?**
4. **What is the weighted price deviation (in €) across the portfolio?**
5. **Which products suffer the greatest revenue loss due to price gaps?**
6. **What is the average base discount rate, and does it exceed acceptable thresholds?**
7. **Which customer classes (A, B, C, D, N) contribute to revenue loss through discounting?**
8. **Are there outlier companies driving disproportionate revenue impact losses?**
9. **How does the actual customer price compare to the expected (standard) price per product?**

---

## 📊 Dashboard Overview

The solution consists of **three report pages** and a **data model view**:

---

### Page 1 — Executive Summary (Führungszusammenfassung)

The executive landing page provides a **high-level KPI scorecard** with RAG (Red/Amber/Green) status indicators, enabling leadership to immediately identify critical pricing issues.

**KPI Cards:**

| KPI | Value | Status |
|-----|-------|--------|
| Net Revenue (Nettoumsatz) | €204,107 | — |
| Revenue Impact (%) | -0.28% | ⚠️ WARNING |
| Weighted Price Deviation | -€2.63 | 🔴 CRITICAL |
| Commercial Discount (%) | 14.93% | ✅ GOOD |
| Average Base Discount (%) | 28.00% | 🔴 CRITICAL |

**Visuals included:**
- **Bar Chart** — Price deviation (%) by Business Type (Betriebstyp): All 20+ business types show a uniform -0.05% price deviation, indicating a systemic rather than isolated pricing issue.
- **Bar Chart** — Price deviation by Customer Name: Top underperforming customers all show -0.33% deviation.
- **Price Benchmarking Chart** — Compares Average Standard Price vs. Expected Price vs. Average Customer Price per product. Stiegl Tankb. leads at €3.2K in standard price, with all others clustering around €0.3K–€0.4K.

---

### Page 2 — Detailed Analysis (Preis- und Rabattanalyse)

A deeper-dive analytical page surfacing outlier performance across companies, products, and customers.

**Visuals included:**

- **Bar Chart — Net Revenue by Transaction Type:**
  Sales (€0.20M) dominate; No Sale and Return/Adjustment are near zero.

- **Bar Chart — Top 10 Worst Companies by Revenue Impact:**
  *Wieser, Kol…* stands out at **-8.90%** revenue impact — significantly worse than the next worst at -0.52%.

- **Bar Chart — Product Revenue Loss (Umsatzauswirkung in %):**
  Stiegl variants dominate the loss chart; worst product at **-73.47%** revenue impact.

- **Bar Chart — Transaction Count by Customer Name:**
  Skinetworks (79 transactions) and Fisser Bergb. (71) lead in volume, with many customers at 27–35 transactions.

- **Bar Chart — Meistverkauftes Produkt (Best-Selling Products by Revenue):**
  Product 00221 leads at €36K, followed by 19273 at €27K.

- **Bar Chart — Weighted Price Deviation by Customer (Top 10 Worst):**
  Mayer Werner, Perl Bruno, Robinson Austria Club, TA Tannheim, and Wolf KG Funky Chicken all share the highest deviation at **€32.40**, followed by A Rosa Ifen Hotel Klei. at €30.69.

---

### Page 3 — Main Table (Haupttabelle)

A granular transaction-level data view for operational drill-down.

**Summary KPI Cards:**

| Metric | Value |
|--------|-------|
| Total Transactions | 9,029 |
| Total Revenue | €204,677 |
| Total Returns | -€570 |
| Average Transaction Value | €22.61 |

**Tables included:**
- **Customer Class Summary Table:** Breakdown of transaction count, average revenue, total revenue, returns, and revenue impact (%) by class (A–D and N). Class D and N customers show the highest negative impact (-1.19% and -1.33%).
- **Customer-Product Detail Table:** Drill-down on average standard price, expected price, average customer price, and price gap (Preislücke) per customer–product combination.
- **Customer ID Summary Table:** Transaction count, average revenue, total revenue, returns, net revenue, and revenue impact (%) at the customer ID level.

---

### Data Model

The project uses a clean **star schema** with the following tables:

| Table | Role | Key Fields |
|-------|------|-----------|
| `GASTRO_Revenue` | Fact Table | Company_Name, Customer_Class_Code, Customer_ID, Product_ID, Revenue, Transaction_type |
| `Customer_Table` | Dimension | Customer_Company_ID, Customer_Company_Name, Customer_ID |
| `Product_Table` | Dimension | Product_ID, Product_Name |
| `IndKD_HC_Pricing/Disc...` | Pricing/Discount Fact | Artikel, Betriebstyp, Datum, Debitor, Discount Amount, GFGHRabatt |
| `Basisrabatt_Discount` | Discount Reference | Base_Discount, Customer_ID, Product_ID |

Relationships are primarily one-to-many (`1:*`) from dimension tables to the fact table, enabling efficient cross-filtering across all report pages.

---

## 💡 Key Insights

### 1. Systemic Price Deviation Across All Business Types
Every single business type shows an identical **-0.05% price deviation**, suggesting this is not a channel-specific problem but a **systemic pricing compliance issue** affecting the entire distribution network.

### 2. Average Base Discount is Critically High at 28%
A base discount of **28.00%** is flagged as CRITICAL. When layered with commercial discounts (14.93%), the compounded effect on margin is significant and unsustainable without offsetting volume gains.

### 3. Weighted Price Deviation is Negative at -€2.63
Every unit sold is generating €2.63 less than the standard price on a weighted basis — representing a **recurring, structural revenue leak** across the portfolio.

### 4. One Company Drives Outsized Damage
*Wieser, Kol…* alone accounts for **-8.90% revenue impact** — more than 17x the next worst performer at -0.52%. This is a single-customer concentration risk that requires urgent commercial intervention.

### 5. Stiegl Products Bear the Heaviest Revenue Loss
Stiegl variants dominate the product revenue loss chart, with the worst performer at **-73.47%** revenue impact. This points to either extreme over-discounting, pricing errors, or return/adjustment misclassification on this brand.

### 6. Five Key Customers Share Identical Maximum Price Deviation
Mayer Werner, Perl Bruno, Robinson Austria Club, TA Tannheim Investme…, and Wolf KG Funky Chicken all carry the **maximum weighted deviation of €32.40** — indicating these accounts may have been granted non-standard pricing terms without proper authorisation.

### 7. Class D and N Customers Are Disproportionately Costly
Despite lower average revenue per transaction (€12.25 and €10.17 respectively), D and N class customers deliver the worst revenue impact (-1.19% and -1.33%), suggesting discounting is not adequately calibrated to customer value tiers.

### 8. Revenue Impact is a Warning at -0.28%
While seemingly small, a **-0.28% revenue impact** across a €204K base is approximately **€571 lost** — and this is a recurring monthly/periodic figure that compounds across a full fiscal year.

---

## 🎯 Strategic Recommendations

### 1. 🔴 Launch an Immediate Pricing Audit on Wieser, Kol…
This single account is responsible for -8.90% revenue impact. A commercial review should be triggered immediately to determine whether pricing terms, contractual discounts, or rebate structures are compliant and commercially justified.

### 2. 🔴 Review and Cap the Base Discount Policy
The average base discount of **28% is critically above acceptable thresholds**. A structured discount governance framework should define maximum base discount levels by customer class, with exception approval workflows for anything above the cap.

### 3. 🔴 Investigate Stiegl Product Pricing and Returns
With one product at -73.47% revenue impact, there may be data quality issues (e.g., return misclassification) or genuine over-discounting. A product-level pricing review, focusing on Stiegl variants, should be prioritised.

### 4. ⚠️ Engage the Five Maximum-Deviation Customers Commercially
Mayer Werner, Perl Bruno, Robinson Austria Club, TA Tannheim, and Wolf KG Funky Chicken should be placed under a pricing renegotiation programme. Align their pricing to standard terms or formalise exceptions with proper sign-off.

### 5. ⚠️ Implement Tiered Discount Structures by Customer Class
Current discounting shows poor alignment between customer value (revenue) and discount level. Introduce **class-based discount ceilings**: A-class customers may earn premium terms; D and N-class customers should face stricter discount controls given their below-average revenue contribution.

### 6. ✅ Leverage Commercial Discount Positively
The commercial discount rate of 14.93% is rated GOOD. Maintain this as a lever for growing volume with strategic accounts, while guarding the base discount structure to protect margins.

### 7. 📊 Implement Monthly Price Deviation Monitoring
The -0.05% uniform deviation across all business types points to a systematic pricing rule issue. Introduce a **monthly price discipline KPI report** to track deviations before they compound into larger revenue losses.

### 8. 📊 Introduce Customer Profitability Scoring
Combine transaction volume, revenue, discount cost, and revenue impact into a **customer profitability score** to guide account management decisions — including which accounts justify investment and which need commercial renegotiation.

---

## ✅ Conclusion

This Power BI Price and Discount Analysis provides a robust, multi-layered view of pricing discipline and discount compliance across a beverage distribution portfolio. The dashboard successfully surfaces both **macro-level KPI signals** (via the Executive Summary) and **granular operational detail** (via the Main Table and Detailed Analysis pages), equipping commercial, finance, and operations teams with the intelligence needed to act.

The analysis reveals that while overall net revenue is healthy at **€204,107**, the business is experiencing structural margin erosion driven by:

- A critically high average base discount (28%)
- A systemic -0.05% price deviation across all channels
- Concentrated revenue loss from a small number of high-risk customers and products

With the strategic recommendations outlined above, the business has a clear roadmap to **recover lost revenue, enforce pricing discipline, and build a more profitable and compliant commercial structure** — all measurable through continued use of this dashboard.

---

## 📁 Project Structure

```
📦 Price-Discount-Analysis-PowerBI
 ┣ 📊 PriceDiscountAnalysis.pbix        # Main Power BI report file
 ┣ 📂 Data/
 ┃ ┣ 📄 GASTRO_Revenue.xlsx             # Transaction fact data
 ┃ ┣ 📄 Customer_Table.xlsx             # Customer dimension
 ┃ ┣ 📄 Product_Table.xlsx              # Product dimension
 ┃ ┣ 📄 IndKD_HC_Pricing_Discount.xlsx  # Pricing & discount data
 ┃ ┗ 📄 Basisrabatt_Discount.xlsx       # Base discount reference
 ┣ 📂 Screenshots/
 ┃ ┣ 🖼️ Executive_Summary.png
 ┃ ┣ 🖼️ Detailed_Analysis.png
 ┃ ┣ 🖼️ Main_Table.png
 ┃ ┗ 🖼️ Data_Model.png
 ┗ 📄 README.md
```

---

## 👤 Author

**Aminu Abiola Friday**
Operations Analyst | Data Analytics & Business Intelligence
📍 Nigeria
🔗 [LinkedIn Profile](#) | 📊 [Power BI Portfolio](#)

---

*Built with Power BI | DAX | Power Query*
