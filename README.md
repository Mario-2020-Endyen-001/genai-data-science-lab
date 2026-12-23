# Lab: Generative AI for Data Science
Akademi Bootcamp 2026 · Course 4 · Mario SANON

Three independent notebooks. Each one follows the lab template: **Your Prompt → Generated Code → Follow-up Prompts → Final Solution**.

| Notebook | Scenario | Highlights |
|---|---|---|
| `Scenario1_Retail_Inventory.ipynb` | Retail inventory analysis | Agentic prompt; validation report; turnover, slow movers, stockout prediction; 2×2 dashboard |
| `Scenario2_Website_Analytics_Debug.ipynb` | Website analytics debug | Bug reproduced, then explained and fixed; UTC time handling; guard-rail asserts; charts |
| `Scenario3_Customer_Segmentation_SQL.ipynb` | Customer segmentation SQL | CTE query with `CUME_DIST()`; date parameter; indexes plus `EXPLAIN QUERY PLAN`; result checked with pandas |

Run: `pip install pandas numpy matplotlib`, then *Run All*. Sample data is generated inside each notebook, and SQLite is built into Python.
