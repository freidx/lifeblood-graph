# lifeblood-graph

> **No longer updating.** Australian Red Cross Lifeblood has started blocking automated
> access to its blood supply levels page. I've chosen to respect that, so this project
> has stopped collecting data. The scheduled fetch workflow is disabled but kept in
> the repo for reference.

A daily snapshot of Lifeblood's national blood supply levels, graphed over time.

## Data

`docs/history.csv` holds the collected history from October to December 2026: one row
per blood type per day, with the supply level and (where Lifeblood published it) a
percentage.

For current supply levels, see
[Lifeblood's blood supply page](https://www.lifeblood.com.au/donors/blood-plasma-platelets/blood-supply-levels).
