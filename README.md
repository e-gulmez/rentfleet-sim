# RentFleet-Sim: supplementary material

Supplement to the article *Stochastic Rental Fleet Simulation for Incentive-Based Balancing in Multi-Location Operations (RentFleet-Sim)*.

## Daily results of the eight scenarios, July 2027

This supplement to the article “Stochastic Rental Fleet Simulation for Incentive-Based Balancing in Multi-Location Operations (RentFleet-Sim)” reports the daily results of the single realisation underlying Section 5.1 and Figs. 4–11 (July 2027, random seed 487). For each scenario, the table "Rentals" gives, for each day and city, the rentals fulfilled and the requests received, and the table "Stocks" gives the vehicles available at the start of each day, after the returns of that day and before new rentals. For example, Table S1-K Rentals and Table S1-K Stocks belong to scenario S1-K. In the scenarios with a campaign, the requests are those of the customers who decided to rent under the campaign, so customers deterred by a fee do not appear. Weekend days (Saturdays and Sundays) carry the weekend multiplier of Eq. (1).

Rentals tables: fulfilled rentals/rental requests by city and day; Req., Ful. and Rej. are the network rental requests, fulfilled rentals and rejected requests, Canc. the fulfilled rentals that were cancelled and One-way the fulfilled rentals returned to another city.

Stocks tables: vehicles available at the start of each day by city; Ret. vehicles returned to service on the day, Avail. vehicles available across the network, On rent the vehicles on rent and Empty the number of branches without an available vehicle.

## Files

- `Supplementary_material_daily_results.docx`: the sixteen tables as formatted for the article.
- `Supplementary_material_daily_results.xlsx`: the same tables, one sheet per table.
- `csv/`: the same tables as comma-separated files (UTF-8). Cells such as `2/5` mean two fulfilled rentals out of five requests; import them as text.

| File | Table |
|---|---|
| `csv/S0-1_rentals.csv` | Table S0-1 Rentals. Daily rental activity by city under the equal network S0-1, July 2027 (fulfilled rentals/rental requests). |
| `csv/S0-1_stocks.csv` | Table S0-1 Stocks. Available vehicles at the start of each day by city under the equal network S0-1, July 2027. |
| `csv/S0-2_rentals.csv` | Table S0-2 Rentals. Daily rental activity by city under S0-2 (city-specific demand, returns to the rental city), July 2027 (fulfilled rentals/rental requests). |
| `csv/S0-2_stocks.csv` | Table S0-2 Stocks. Available vehicles at the start of each day by city under S0-2 (city-specific demand, returns to the rental city), July 2027. |
| `csv/S1_rentals.csv` | Table S1 Rentals. Daily rental activity by city under S1 (city-specific demand, one-way returns), July 2027 (fulfilled rentals/rental requests). |
| `csv/S1_stocks.csv` | Table S1 Stocks. Available vehicles at the start of each day by city under S1 (city-specific demand, one-way returns), July 2027. |
| `csv/S1-K_rentals.csv` | Table S1-K Rentals. Daily rental activity by city under S1-K (one-way returns, 10% discount on returns to İstanbul), July 2027 (fulfilled rentals/rental requests). |
| `csv/S1-K_stocks.csv` | Table S1-K Stocks. Available vehicles at the start of each day by city under S1-K (one-way returns, 10% discount on returns to İstanbul), July 2027. |
| `csv/S1-K-DRL_rentals.csv` | Table S1-K-DRL Rentals. Daily rental activity by city under S1-K-DRL (one-way returns, daily campaign of the learned policy), July 2027 (fulfilled rentals/rental requests). |
| `csv/S1-K-DRL_stocks.csv` | Table S1-K-DRL Stocks. Available vehicles at the start of each day by city under S1-K-DRL (one-way returns, daily campaign of the learned policy), July 2027. |
| `csv/S2_rentals.csv` | Table S2 Rentals. Daily rental activity by city under S2 (demand-proportional opening allocation), July 2027 (fulfilled rentals/rental requests). |
| `csv/S2_stocks.csv` | Table S2 Stocks. Available vehicles at the start of each day by city under S2 (demand-proportional opening allocation), July 2027. |
| `csv/S2-K_rentals.csv` | Table S2-K Rentals. Daily rental activity by city under S2-K (demand-proportional opening allocation, 10% discount on returns to İstanbul), July 2027 (fulfilled rentals/rental requests). |
| `csv/S2-K_stocks.csv` | Table S2-K Stocks. Available vehicles at the start of each day by city under S2-K (demand-proportional opening allocation, 10% discount on returns to İstanbul), July 2027. |
| `csv/S2-K-DRL_rentals.csv` | Table S2-K-DRL Rentals. Daily rental activity by city under S2-K-DRL (demand-proportional opening allocation, daily campaign of the learned policy), July 2027 (fulfilled rentals/rental requests). |
| `csv/S2-K-DRL_stocks.csv` | Table S2-K-DRL Stocks. Available vehicles at the start of each day by city under S2-K-DRL (demand-proportional opening allocation, daily campaign of the learned policy), July 2027. |
