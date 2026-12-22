# Robotic Fulfillment Center Simulator & Operations Dashboard

A digital twin of a robotic fulfillment center: a Python discrete-event simulator, a 19-table SQLite warehouse
database, a SQL KPI library, a from-scratch demand forecaster, and a self-contained operations dashboard.
All data is synthetic. Parameters are calibrated so a stow associate averages ~240-250 units per hour,
matching hands-on robotics-associate experience.

```
python run.py all      # ~60 s: forecast -> 6 scenarios -> SQL KPIs -> output/dashboard.html + REPORT.md
python run.py test     # 7 tests: inventory conservation, determinism, FK integrity, forecast > naive ...
```
Pure standard-library Python 3.10+. Open `output/dashboard.html` in any browser (no network needed).

## What it models
- **Floor**: 648 pods / 12,960 bins, 6 stow + 6 pick stations, 42 drive units, 8 chargers. Loaded robots use aisles only;
  empty robots drive under pods. BFS flow fields are recomputed whenever an aisle is blocked.
- **Work**: NHPP order arrivals (hour x weekday x trend x promo x daily shock), inbound truck waves, pod batching.
- **Humans**: shifts, breaks, handovers, skill spread, fatigue- and rush-dependent error rates.
- **Things going wrong**: robot faults + technician queue, stalled loaded robots blocking aisles, spills, network latency,
  scanner outages, charger-bank outages, batteries.
- **Inventory truth vs record**: mis-stows/mis-picks create phantom inventory; only cycle-count audits repair it, so
  audited accuracy and ground-truth accuracy diverge (both are reported).

## Pipeline
`demand.py` -> `forecast.py` (Holt-Winters, promo cleaning, rolling-origin backtest, staffing plan) -> `engine.py`
-> `db.py` (`sql/schema.sql`) -> `sql/kpi_queries.sql` (CTEs, window functions, percentiles) -> `analytics.py`
(root-cause flags) -> `dashboard/template.html`.

## What-if lab
Same world and demand (common random numbers), one change each: forecast-driven staffing, velocity slotting,
peak surge, fleet reliability crisis, call-outs. See `output/REPORT.md`.

## Limitations
Pods return to their home slot; congestion is a fleet-level multiplier, not robot-to-robot collision; one unit per order line;
the day starts with a clean inventory count and empty backlog. Not Amazon data or software.
