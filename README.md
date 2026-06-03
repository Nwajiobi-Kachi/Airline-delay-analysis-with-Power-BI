# ✈️ Airline Delay Analysis — Power BI Dashboard

> An interactive Power BI report analysing flight delay patterns, cancellations, and on-time performance across U.S. airports and carriers.

---

## 🗂️ Project Overview

This Power BI dashboard investigates the causes and scale of airline delays across U.S. airports. It enables users to filter by **airport**, explore delay reasons broken down by category, and compare performance over time — helping identify operational congestion and systemic delay patterns.

---

## 📊 Dashboard Features

### Filters & Slicers
- **Choose Airport** — dynamically filter all visuals by selected airport (e.g., Albert J. Ellis Airport)
- Time-based slicers for period-over-period analysis

### Key Metrics (Cards)
| Metric | Description |
|---|---|
| **Total Flights** | Total number of scheduled flights |
| **Arrived Flights** | Flights that arrived at destination |
| **On-Time Flights** | Flights that arrived without delay |
| **Delayed Flights** | Flights that experienced a delay |
| **Cancelled Flights** | Flights cancelled before departure |
| **Diverted Flights** | Flights redirected to alternate airports |

### Visual Components
- ** Donut Chart** — proportion of flight outcomes (on-time, delayed, cancelled, diverted)
- **Line Chart** — delay trends over time
- **Pivot/Matrix Table** — delay breakdown by cause category:
  - Carrier Delay
  - Weather Delay
  - NAS (National Aviation System) Delay
- **Cards** — headline KPIs for quick reference

---

## 🔍 Delay Categories Tracked

| Category | Description |
|---|---|
| **Carrier Delay** | Delays caused by the airline (maintenance, crew, etc.) |
| **Weather Delay** | Delays due to weather conditions |
| **NAS Delay** | Delays within the National Airspace System (ATC, heavy traffic, airport operations) |
| **Cancelled** | Flights that did not operate |
| **Diverted** | Flights landing at a different airport than scheduled |

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modelling, DAX measures, interactive visuals
- **DAX Measures** — custom calculations for delay rates, on-time rates, and flight totals
- **Data Source** — Kaggle

---

## 📌 Key Insights

- **Carrier delays** and **NAS delays** are the dominant delay categories — pointing to controllable, operational causes rather than weather
- The **donut chart** gives an immediate visual sense of the ratio of delayed-to-on-time flights across selected airports
- The **line chart** reveals whether delay patterns are worsening, improving, or seasonal
- Filtering by individual airports allows targeted analysis of underperforming hubs

---
<img width="939" height="521" alt="Screenshot 2026-06-02 171457" src="https://github.com/user-attachments/assets/c2ffb754-100f-4391-bf65-bf14b661543b" />

---
## 👤 Author

**Nwajiobi Onyedikachi**
- Twitter/X: [@Kach_Mani_](https://x.com/kach_mani_?s=21)
- LinkedIn: [linkedin.com/in/nwajiobi-onyedikachi](https://www.linkedin.com/in/onyedikachi-nwajiobi-300b412ab/) 

---

## 📄 License

This project is for portfolio purposes. Flight data sourced from publicly available datasets.
