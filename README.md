# Ola Ride Booking Analysis

End-to-end analysis of Ola ride bookings for **July 2024** using Python, SQL and Power BI, focused on booking success, cancellations and revenue.

**Dataset:** 103,024 bookings, 7 vehicle types, 1 month

## Key findings

| Metric | Result |
|---|---|
| Successful bookings | 63,967 (62.1%) |
| Cancelled by driver | 18,434 (17.9%) |
| Cancelled by customer | 10,499 (10.2%) |
| Driver not found | 10,124 (9.8%) |
| Revenue (successful rides) | ₹3.51 Cr |
| Average booking value (successful rides) | ₹548.42 |
| Average distance (successful rides) | 22.85 km |

- Drivers cancel far more often than customers
- Cash (54.8%) and UPI (40.5%) lead successful-ride payments
- Prime Sedan is narrowly the most booked vehicle and the top revenue earner
- Bookings are spread evenly across the day, with no strong peak hour
- Driver and customer ratings both average about 4.0

## Recommendations

- Track driver cancellations and review the reasons behind them
- Investigate where and when "Driver Not Found" happens, to improve driver supply

## Tools

| Stage | Tool |
|---|---|
| Cleaning and EDA | Python (Pandas) |
| SQL analysis | SQLite |
| Charts | Matplotlib, Seaborn |
| Dashboard | Power BI |

## Workflow

1. **Understand** (`understand_data.py`): explored the raw data (103,024 rows, 20 columns)
2. **Clean** (`clean_data.py`): dropped an empty column, filled missing values, added `Day`, `DayOfWeek`, `Hour` and `Time_Period` (final: 23 columns)
3. **Explore** (`eda.py`): booking status, vehicles, revenue, payments, cancellations and ratings
4. **Query** (`sql_analysis.py`): 10 SQL queries
5. **Visualise** (`charts.py`): 8 charts
6. **Dashboard** (`Ola_Analysis.pbix`): 5 pages

## Dashboard pages

| Page | Focus |
|---|---|
| Executive | KPIs, booking status, vehicles, payments |
| Revenue | Daily trend, vehicle revenue, top locations and routes |
| Ride Patterns | Hour, weekday, time period, distance |
| Cancellations | Driver vs customer, incomplete ride reasons |
| Ratings | Ratings by vehicle and over time |

## Charts

![Booking status](chart1_booking_status.png)
![Revenue by vehicle](chart3_revenue_by_vehicle.png)
![Cancellations](chart7_cancellations.png)
![Ratings](chart8_ratings.png)

## How to run

```bash
git clone https://github.com/shyam-0121/Ola-Ride-Analysis.git
cd Ola-Ride-Analysis
pip install pandas matplotlib seaborn openpyxl
python clean_data.py
python eda.py
python sql_analysis.py
python charts.py
```

Then open `Ola_Analysis.pbix` in Power BI Desktop.

## Author

**Ghanashyam Kumbhar**, BCA, Shivaji University, Kolhapur
[LinkedIn](https://www.linkedin.com/in/shyamkumbhar01) | [GitHub](https://github.com/shyam-0121) | shyamkumbhar9816@gmail.com
