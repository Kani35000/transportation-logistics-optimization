# Transportation & Logistics Optimization Dashboard
## Route Efficiency, Carrier Performance, and Delivery Cost Analytics for Multi-Warehouse Networks

> **Kani Okorji** | Data Analyst | Supply Chain & Logistics Analytics
> SQL • Python • Linear Programming • Power BI | Manhattan Associates | IBM Cognos
>
> A logistics optimization extension of the Retail Inventory 
> Analytics Pipeline, applying network analysis and linear 
> programming to optimize carrier selection, route efficiency, 
> and delivery cost across 5 distribution centers.
>
> 📍 Dallas, TX | 🔗 [LinkedIn](https://www.linkedin.com/in/kani-okorji-20869666/) | 💻 [GitHub](https://github.com/Kani35000)

---

## 🔗 Related Projects
This project extends the analytics trilogy:

| Phase | Project | Focus | Status |
|---|---|---|---|
| Phase 1 | [Retail Inventory Optimization](https://github.com/Kani35000/retail-inventory-pipeline) | Descriptive Analytics | ✅ Complete |
| Phase 2 | [Predictive Inventory Management](https://github.com/Kani35000/predictive-inventory-pipeline) | Predictive ML Forecasting | ✅ Complete |
| Phase 3 | Transportation & Logistics Optimization | Prescriptive Optimization | 🔨 In Progress |

Phase 1 → Quantified the losses (what happened)

Phase 2 → Predicted the demand (what will happen)

Phase 3 → Optimizes the movement (what should happen)

---

## Business Problem
Distribution networks face significant cost inefficiency 
from suboptimal carrier selection, inconsistent route 
performance, and delivery delays. Leadership often lacks 
integrated analytics connecting inventory decisions to 
the transportation costs and reliability required to 
fulfill them.

---

## What This Project Solves
1. Which carriers deliver most reliably from each warehouse?
2. What is the true cost per unit shipped by route?
3. Which routes show the highest delay risk?
4. How should carrier allocation be optimized to minimize cost?
5. What is the projected savings from optimized carrier selection?

---

## 📊 KPI Story Arc

| KPI | Method | Type |
|---|---|---|
| KPI 1-2 | Delivery Time & On-Time Rate Analysis | Descriptive |
| KPI 3-4 | Cost per Mile & Cost per Unit | Descriptive |
| KPI 5 | Route Efficiency Score | Analytical |
| KPI 6 | Carrier Performance Ranking | Analytical |
| KPI 7 | Delivery Delay Risk Prediction | Machine Learning |
| KPI 8 | Optimal Carrier Allocation | Prescriptive (Linear Programming) |
| KPI 9 | Network Cost Optimization Savings | Scenario Analysis |

---

## 📌 KPI Progress

| KPI | Description | Status |
|---|---|---|
| KPI 1 | Average Delivery Time by Route | 🔨 Planned |
| KPI 2 | On-Time Delivery Rate by Carrier | 🔨 Planned |
| KPI 3 | Cost per Mile by Carrier | 🔨 Planned |
| KPI 4 | Cost per Unit Shipped by Warehouse | 🔨 Planned |
| KPI 5 | Route Efficiency Score | 🔨 Planned |
| KPI 6 | Carrier Performance Ranking | 🔨 Planned |
| KPI 7 | Delivery Delay Risk Prediction (ML) | 🔨 Planned |
| KPI 8 | Optimal Carrier Allocation (LP) | 🔨 Planned |
| KPI 9 | Network Cost Optimization Savings | 🔨 Planned |

---

## Tech Stack

| Layer | Tool | Purpose |
|---|---|---|
| Database | PostgreSQL | Shipment and carrier data storage |
| Data Processing | Python (pandas) | Pipeline automation |
| ML Risk Prediction | scikit-learn | Delivery delay risk classification |
| Optimization | PuLP / scipy.optimize | Linear programming carrier allocation |
| Geospatial Analysis | geopandas, folium | Route mapping and visualization |
| Network Analysis | NetworkX | Route efficiency scoring |
| Dashboard | Power BI (Maps) | Geographic executive visualization |
| API | FastAPI | REST endpoints |
| Version Control | Git + GitHub | Code management |

---

## Project Architecture

---
transportation-logistics-optimization/

├── 01_database/         # Schema, seed data, SQL KPI queries

├── 02_pipeline/         # Python ETL and analytics scripts

├── 03_optimization/     # Linear programming models

├── 04_powerbi/          # Geographic dashboard

└── README.md
---

---

## Database Schema (Planned)

```sql
retail.carriers
- carrier_id
- carrier_name
- avg_cost_per_mile
- on_time_rate

retail.delivery_routes
- route_id
- warehouse_id
- destination_zone
- distance_miles
- carrier_id
- transit_days

retail.shipments
- shipment_id
- warehouse_id
- route_id
- ship_date
- delivery_date
- units_shipped
- shipping_cost
- on_time_flag
```

This project connects to the existing retail_analytics 
PostgreSQL database established in Phase 1, extending it 
with three new logistics-specific tables.

---

## 🔬 Methodology (Planned)

### Route Efficiency Score
Efficiency Score = (On-Time Rate × Weight₁) +

(Cost Efficiency × Weight₂) +

(Speed Score × Weight₃)

### Carrier Allocation Optimization

Objective: Minimize total shipping cost

Subject to:

→ Each route assigned exactly one carrier

→ Carrier capacity constraints

→ Minimum on-time rate threshold (90%)
Solved using Linear Programming (PuLP)

### Delivery Delay Risk Model

Features:

→ distance_miles

→ carrier_on_time_rate

→ season (Q4 holiday volume)

→ warehouse_origin

→ historical_route_performance
Model: Random Forest Classifier

Output: Probability of delivery delay

---

## 📌 Project Status

| Layer | Status |
|---|---|
| Database & Seed Data | 🔨 Planned |
| KPI SQL Queries | 🔨 Planned |
| Python Pipeline | 🔨 Planned |
| ML Risk Prediction | 🔨 Planned |
| Linear Programming Optimization | 🔨 Planned |
| Power BI Geographic Dashboard | 🔨 Planned |
| README Documentation | ✅ In Progress |

---

## 🔬 Limitations & Considerations (Planned)

This project will document limitations consistent with 
Phase 1 and Phase 2, including:

| Limitation | Expected Approach | Production Enhancement |
|---|---|---|
| Simulated carrier data | Synthetic generation | Real carrier API integration |
| Fixed cost assumptions | Static cost per mile | Dynamic fuel surcharge modeling |
| No real-time tracking | Historical analysis only | GPS/telematics integration |
| Simplified network | 5 warehouses, limited routes | Full multi-echelon network |

---

## 🔗 Connected Research

This project may form the basis of a third companion paper 
extending the analytics trilogy established in:

1. *Okorji, K. (2026). Quantifying Retail Inventory Loss.* 
   SSRN. [ssrn.com/author=11236048](https://ssrn.com/author=11236048)

2. *Okorji, K. (2026). Predictive Inventory Management for 
   Retail Distribution Networks.* SSRN. 
   [ssrn.com/abstract=6809539](https://ssrn.com/abstract=6809539)

Potential Paper 3 title:
"Logistics Network Optimization: A Linear Programming 
Approach to Carrier Selection and Route Efficiency in 
Retail Distribution"

→ Status: 🔨 Conceptual — to be developed as project progresses

---

## Author

**Kani Okorji**
Data Analyst | Supply Chain & Logistics Analytics

🎓 MS Project Management (Data Analytics) | MBA
🏢 Inventory Specialist — Bath & Body Works
📍 Dallas, TX

🔗 [LinkedIn](https://www.linkedin.com/in/kani-okorji-20869666/)
💻 [GitHub](https://github.com/Kani35000)
📧 kanidayeokorji@gmail.com
📄 [Research Papers](https://ssrn.com/author=11236048)"# transportation-logistics-optimization" 
