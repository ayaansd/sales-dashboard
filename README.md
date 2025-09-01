# Sales Dashboard — SQL Star Schema + Power BI

💹 **Goal:** Build a **star schema** (fact_sales + dimensions) and connect to **Power BI** (or Tableau) to analyze revenue, product performance, and customer trends.

---

## 🚩 What It Solves
- ❌ Raw sales data is messy, hard to query directly, and not optimized for BI.
- ✅ This project transforms sales data into a **star schema**, enabling **fast, intuitive analysis** in Power BI with reusable metrics (revenue, top products, top customers).

---

## 🛠️ Tools & Tech
- **SQL** — star schema design & transformations  
- **Power BI / Tableau** — interactive dashboards  
- **CSV Data** — synthetic sample of customers, products, sales  

---

## 🧱 Architecture & Flow
```mermaid
erDiagram
    FACT_SALES ||--o{ DIM_CUSTOMER : "customer_id"
    FACT_SALES ||--o{ DIM_PRODUCT : "product_id"
    FACT_SALES ||--o{ DIM_DATE : "order_date"
    
    DIM_CUSTOMER {
        int customer_id
        string customer_name
    }
    DIM_PRODUCT {
        int product_id
        string product_name
        string category
    }
    DIM_DATE {
        date order_date
        int year
        int month
    }
    FACT_SALES {
        int order_id
        int customer_id
        int product_id
        int qty
        float price
    }
