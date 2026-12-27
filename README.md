# SQL Analysis of a Shop Database

Workora Data Science Internship — **Task 2 of 7**  
Built with **Python, SQLite, pandas, and Matplotlib** by **Ritesh Kumar Singh** (B.Tech CSE -- Data Science, Technocrats Institute of Technology, Bhopal).

## Overview
Loads a 4-table retail shop database (`customers`, `products`, `orders`, `order_items`) into SQLite and answers business questions using `JOIN`, `GROUP BY`, CTEs, and SQL window functions (`RANK`, running `SUM`, and `LAG`).

## Key Findings (Delivered Orders Only)
- **Total Delivered Revenue (Jan 2025 – Jun 2026):** ₹26,68,980 (peaked in Nov 2025 at ₹2,03,724 across 160 orders).
- **Top Product:** Non-stick frying pan (`P003`) — ₹2,97,352 from 251 units.
- **Highest Cancellation Rate:** Guwahati — 15.5% (30 of 193 orders), vs. Kochi at 4.0%.
- **Top Spenders by City:** Ranked every customer within their city using `RANK() OVER (PARTITION BY city ORDER BY spent DESC)`.
- **Repeat Order Gap:** Average of **36.7 days** between consecutive delivered orders (calculated using `LAG` and `julianday`).

## Files
- `Task_2_SQL_Analysis_Shop_Database_Ritesh.ipynb` — Complete notebook with SQL queries, outputs, charts, business notes, and verification checks.
