# Marketing Attribution & Channel ROI Analytics — Markov & Shapley

End-to-end, multi-touch marketing attribution project built on Databricks (Spark SQL + PySpark). It quantifies how **last-touch attribution systematically mis-credits marketing channels**, then reallocates credit with two game-theoretic models — **Markov-chain removal effects** and **Shapley values** — and simulates a budget reallocation on marginal CAC curves.

The notebook is fully self-contained: it generates its own realistic synthetic dataset, so it runs top-to-bottom with no external data.

## The Business Problem

A performance-marketing team spreads budget across 8 channels, but the CRM tags every order to the **last touch**. Budget therefore flows to “closers” (Direct, Paid Search, Email) while upper-funnel channels (Display, Paid Social) that *start* journeys look weak on paper.

## Dataset (synthetic, realistic)

* 50,000 users · 214,343 touches · 18 months of history · 8 channels (Paid Search, Direct, Email, Organic Search, Referral, Paid Social, Organic Social, Display)
* 15,013 converters (30.0%) · $2,497,260 revenue · $237,783 spend · blended CAC **$15.84** · blended ROAS **10.5x**
* Funnel asymmetry by design: upper-funnel channels dominate early touches, high-intent channels dominate late touches — exactly the pattern that makes last-touch attribution misleading.

## Methodology

1. **Synthetic journey generation** — vectorized simulation of touch sequences and conversions.
2. **Sessionization & journey paths** — GA-style 30-minute session windows and path building in Spark SQL.
3. **Four classic attribution models in one SQL pass** — first-touch, last-touch, linear, and time-decay (7-day half-life) using window functions only.
4. **Markov-chain attribution** — journeys modeled as a first-order graph `START → channel → … → (CONV | NULL)`; each channel's value is its **removal effect** on total conversion probability (base conversion probability: 0.30), solved with absorbing-chain linear algebra.
5. **Shapley-value attribution** — cooperative game where `v(S)` = revenue from converting journeys using only channels in `S`; the efficiency axiom holds (full coalition = total revenue, $2,497,260).
6. **Budget reallocation simulation** — marginal CAC curves per channel to find where the next dollar converts best.
7. **Executive summary** — key findings and interview-ready framing.

## Key Findings

* Last-touch attribution massively under-credits upper-funnel channels: e.g. **Display earns $458K in first-touch revenue but only $137K in last-touch revenue**, while closers like Direct and Paid Search capture most last-touch credit.
* Markov removal effects and Shapley values tell a consistent story that is materially different from both first- and last-touch heuristics.
* Journey length correlates positively with conversion rate (1-touch journeys convert at ~19%; 8+ touch journeys at ~40%+), evidencing real cross-channel nurture effects.

## Charts

**The Markov channel graph** — every journey is a path through this first-order absorbing chain (START → channels → CONV / NULL, base conversion probability **0.30**). A channel's attributed credit is its *removal effect*: the drop in total conversion probability if that channel were deleted from the graph. Note how upper-funnel channels (Display 19%, Paid Social 17%) dominate entry, while closers (Paid Search, Direct, ~10% conversion) dominate exits.

![Markov channel graph](images/markov_channel_graph.png)

**The Shapley coalition game** — v(S) is the revenue from converting journeys that touch **only** channels in S, evaluated for all 256 coalitions. Each channel's Shapley value is its average marginal revenue across every possible joining order; the eight values sum exactly to the full $2,497,260 (efficiency axiom). The heatmap shows *where* each channel earns credit: the size of coalition it joins when it adds the most revenue.

![Shapley coalition diagram](images/shapley_coalition_diagram.png)

**Six-model attribution showdown** — how much does the last-touch status quo misallocate credit across channels?

![Six-model attribution showdown](images/six_model_attribution_showdown.png)

**Marginal CAC by channel (Markov-calibrated)** — the budget reallocation moves spend toward the lowest curve.

![Marginal CAC by channel](images/marginal_cac_budget_reallocation.png)

## Combined Analytics Dashboard (Databricks AI/BI)

`dashboards/Marketing Analytics Combined.lvdash.json` consolidates every analytical view of this project into **one dashboard (5 pages, 9 datasets, 46 widgets)** — merged from the previously separate Marketing Attribution & A/B Testing and Marketing Touchpoints dashboards:

1. **Channel Performance** — spend / attributed revenue / blended ROAS / journey-conversion KPIs, conversion rate by channel, monthly revenue vs spend, Markov-attributed revenue, channel scorecard, spend-vs-revenue efficiency scatter, ROAS trend.
2. **Attribution & Experiments** — Markov vs last-touch share comparison, attribution share shift by channel, conversion rate by journey length, A/B test statistics (landing-page redesign, 12,000 sessions per variant), Markov removal effects.
3. **Media Spend & Revenue Trends** — spend / impressions / clicks / CTR KPIs, monthly spend by channel, CTR & CPC trends, percent-stacked spend mix, monthly conversion revenue, orders + average-order-value dual-axis combo.
4. **Journey & Touchpoint Analytics** — raw 214K-row journey log, touchpoint / user / campaign / cost KPIs, journeys over time and by channel, cost by campaign.
5. **Touchpoint Explorer** *(new in this merge)* — interactive channel, campaign, and date-range filters that slice **both** the aggregate KPIs and the raw journey log at once, plus cost by channel / campaign and a daily cost trend.

**To view it:** open the file in a Databricks workspace (import it, or open this repo cloned as a Databricks Git folder) — it runs on the workspace's default SQL warehouse, no setup needed. Data note: the Journey, Trends, and Explorer pages query this repo's `workspace.marketing_attribution` tables directly; the Channel Performance and Attribution pages read the pre-built `workspace.marketing_analytics` summary tables (`channel_performance`, `markov_attribution`, `funnel_by_journey_length`, `ab_test_statistics`, `monthly_performance`), which are produced by the companion multi-touch attribution notebook and are not regenerated by this repo's notebook.

## Tech Stack

* Databricks notebooks · Spark SQL · PySpark · NumPy · pandas · Matplotlib · Unity Catalog (`marketing_attribution` schema)
* Databricks AI/BI dashboards (Lakeview) · local metric views over Unity Catalog tables

## How to Run

1. Import the notebook into a Databricks workspace (or open `Marketing_Attribution_Channel_ROI_Markov_Shapley.ipynb` here on GitHub).
2. Attach any cluster/warehouse with Python.
3. Run all cells top to bottom — Cell 1 creates the schema and synthetic tables, so no setup or external data is required.
4. To explore the combined dashboard, open `dashboards/Marketing Analytics Combined.lvdash.json` in the same Databricks workspace after the notebook has run.

## Repository Contents

* `Marketing_Attribution_Channel_ROI_Markov_Shapley.ipynb` — the complete project notebook
* `dashboards/Marketing Analytics Combined.lvdash.json` — the combined AI/BI dashboard (attribution + touchpoints + A/B testing in one place)
* `requirements.txt` — Python dependencies
* `images/` — key charts exported from the notebook
