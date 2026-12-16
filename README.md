# 📊 Microsoft Power BI & Data Science Showcase — DigiStar Retail Analytics

![Project Cover](./images/cover_hero.png)

An end-to-end **Business Intelligence (BI) & Data Science** showcase combining **Microsoft Power BI**, **Star Schema Data Modeling**, **DAX**, **Python Machine Learning (K-Means RFM Clustering)**, an **Interactive Live Web Dashboard**, and a comprehensive **33-Slide Technical Presentation**.

> **🇮🇷 معرفی کوتاه پروژه:**  
> پروژه جامع تحلیل داده و هوش تجاری فروشگاه آنلاین **دیجی‌استار (DigiStar)**؛ شامل پاک‌سازی داده خام (ETL در Power Query)، مدل‌سازی استاندارد **Star Schema**، فرمول‌نویسی **DAX**، خوشه‌بندی هوشمند مشتریان با الگوریتم **K-Means در پایتون**، داشبورد تعاملی زنده و ارائه تخصصی ۳۳ اسلایدی.

---

## 🌐 Live Interactive Dashboard Demo

🚀 **[Click Here to Open Live Interactive BI Dashboard](https://mahdifd2005.github.io/PowerBI-DataScience-Showcase/)**  
*(Or download and open [`Practical_Demo/05_Interactive_PowerBI_Dashboard_Live.html`](./Practical_Demo/05_Interactive_PowerBI_Dashboard_Live.html) directly in any browser — 100% offline-ready!)*

---

## 🧠 Key Highlights & Architecture

### 1. ETL Pipeline & Star Schema Modeling
Cleaning **2,604** dirty raw e-commerce records (duplicate orders, inconsistent city names, missing discounts, negative quantities) into **2,561** validated transactions across a 4-table **Star Schema** (`Fact_Sales`, `Dim_Products`, `Dim_Customers`, `Dim_Date` & `Dim_Channel`).

![Star Schema & ETL](./images/star_schema_etl.png)

### 2. Python Machine Learning Integration (K-Means RFM Segmentation)
Integrated `scikit-learn` **K-Means Clustering** (`k=4`) on standardized **Recency, Frequency, and Monetary (RFM)** metrics across **320 customers**:
- 👑 **VIP Customers (15.6% of base):** Generate **53.3%** of total company revenue.
- 🚨 **At-Risk Customers (57 customers):** Flagged automatically for immediate Win-Back campaigns.

![K-Means RFM Clustering](./images/kmeans_rfm_clustering.png)

### 3. AI Visuals & Copilot in Power BI
Comprehensive technical breakdown of AI-driven analytics in Power BI, including **Key Influencers**, **Decomposition Tree**, **Anomaly Detection**, **Q&A Natural Language**, and **Copilot for Power BI**.

![AI & Copilot in Power BI](./images/ai_copilot_visuals.png)

---

## 📂 Repository Structure

```text
PowerBI-DataScience-Showcase/
├── index.html                                         # Live Interactive BI & RFM Web Dashboard (GitHub Pages)
├── Presentation/
│   ├── Microsoft_PowerBI_DataScience_Farid.pdf        # Full 33-Slide Presentation (PDF)
│   ├── Microsoft_PowerBI_DataScience_Farid.pptx       # Editable PowerPoint Presentation (PPTX)
│   └── Presenter_Guide_PowerBI_Farid.pdf              # Technical Presenter & Demo Guide
├── Practical_Demo/
│   ├── 01_Raw_Sales_Dirty.csv                         # Raw dirty dataset for Power Query ETL demo
│   ├── 02_DigiStar_StarSchema_Model.xlsx              # Clean multi-sheet Star Schema model for Power BI
│   ├── 03_PowerBI_Python_ML_Script.py                 # Python K-Means RFM clustering script for Power BI
│   ├── 04_DAX_Measures_CheatSheet.txt                 # 10 ready-to-use DAX KPI & Time-Intelligence measures
│   ├── 05_Interactive_PowerBI_Dashboard_Live.html     # Standalone interactive HTML BI dashboard
│   └── 06_Live_Demo_Guide_FA.md                       # Step-by-step live implementation guide (Persian)
└── scripts/                                           # Node.js automation scripts for data, charts & deck generation
```

---

## 🛠️ Technologies & Tools
- **Business Intelligence:** Microsoft Power BI, Power Query (M), Star Schema Modeling, DAX
- **Data Science & AI:** Python (`pandas`, `scikit-learn`, K-Means Clustering, RFM Analysis), Power BI AI Visuals & Copilot
- **Automation & Web Visualization:** JavaScript (Node.js), HTML5 / CSS3 Interactive BI Dashboard

---

## 👤 Author

**Mohammad Mahdi Farid**  
- 💼 **LinkedIn:** [Mahdi Farid](https://www.linkedin.com/in/mahdi-farid-369650394/)
- 💻 **GitHub:** [@mahdifd2005](https://github.com/mahdifd2005)
