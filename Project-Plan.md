Investment Prediction & Learning System — MVP Architecture Document
---
**1. Purpose and Core Logic**
The system exists to explore two related questions: which sources and methods produce relatively more accurate stock price predictions, and what is the observed level of accuracy?
Accuracy here is understood as a conventional measure — the deviation between a predicted price and the realised price at a chosen evaluation horizon — rather than a theoretically unambiguous property of the prediction. Stock price targets issued by analysts do not carry declared maturation dates in any strict sense; the 12-month horizon widely used in the industry and in academic research is a convention, not a natural fact. The system adopts this convention deliberately and consistently, while preserving the flexibility to apply different evaluation horizons and analytical frameworks at the analysis stage.
To build a dataset capable of answering these questions, the system must:

Record price predictions before outcomes are known, with full provenance — source, method, and conviction where available
Record the realised price at one or more evaluation horizons automatically
Compare forecast to realised systematically
Accumulate enough forecast–realised pairs to detect patterns across sources, methods, horizons, and stocks

There are no shortcuts. Backtesting retrofits strategy to known outcomes. Retrospective recall is distorted by hindsight bias. The only valid data is predictions made before the fact, locked at creation time, compared to realised prices at defined evaluation horizons.
Automation is not a convenience — it is a requirement for the same reason. If the pipeline does not run consistently and identically every time, the resulting database will reflect human selectivity and attention bias rather than systematic prediction behavior. A manually curated database will never accumulate the clean, comparable observations needed for pattern learning. The system must run the same procedure on every source, every time, regardless of what the user already suspects the outcome to be.
Price prediction accuracy is the sole outcome variable in the MVP. Thesis generation and thesis comparison are deferred.

The MVP is limited to companies included in the NASDAQ100 index. https://www.nasdaq.com/solutions/global-indexes/nasdaq-100/companies
---

**2. System modules and workflow**

The system backend modules run in the following order.

---

**Yfinance module**

Analyst price targets and ratings are fetched using yfinance. It is worth noting that yfinance does not provide explicit maturation dates for these targets — the source data contains price targets and rating changes, but no declared horizon. For the purposes of this system, these targets are treated as 12-month predictions by convention, following the most common practice in both the industry and the academic literature. This is a deliberate methodological choice rather than a reflection of how analyst targets actually work in practice. Each stored prediction is flagged with `source = yfinance` to preserve this distinction for later analysis. The `horizon_source` is assigned the value `convention_assigned`.
Data is fetched only if it is less than 12 months old. Since the system applies a 12-month evaluation horizon by convention, older predictions would already be past their assigned maturation date at the point of ingestion. 
If no data is fetched for a given ticker, the workflow stops for that ticker.

---

**Search engine module**

Additional price prediction data is fetched using Tavily and/or Serper search engines. At this stage no assumption is made about the maturation horizon of the fetched predictions — the system collects what is available and stores it as found. Horizon information, where present in the source, is recorded. Where absent, it is left unspecified. Each stored prediction is flagged with `source = tavily` or `source = serper` to preserve this distinction for later analysis.

---

**Audit module**

All content fetched by Tavily or Serper is passed through the audit module, which assesses relevance and quality. Only accepted sources proceed to storage and further processing. Rejected and failed sources are also retained in the database with their status flagged, as the pattern of what was searched for and not found is itself informative over time.

For each accepted source and each ticker, the audit module extracts one and/or three price predictions depending on whether the source declares a single price and/or a bear/base/bull scenario set. The extraction is completed using an LLM. The predictions are stored together with their source metadata and the prediction date as declared in the source. Where no prediction date is available, the date of retrieval is used as an imputed substitute. For each stored prediction, the nature of the horizon is stored in the variable `horizon_source` which indicates whether the horizon was `source_declared` or `convention_assigned`.

---

**Price generation module**

Once data fetching is complete, all accepted source texts for a given ticker — that is, the text extracts from Tavily and Serper sources processed by the audit module — are passed to an LLM for synthesis. yfinance data, which consists of structured numeric price targets rather than text, is already stored as predictions at this point and is not passed to the LLM. The LLM receives a prompt to synthesize the available information and generate two sets of price predictions for a 12-month horizon (applied here as an explicit and deliberate convention):

- A single point estimate — one synthesized price per ticker, structurally comparable to the single-number source predictions stored in earlier modules
- A scenario set — bear, base, and bull price estimates per ticker, reflecting the distributional nature of price forecasts

Both outputs are stored in the database. The LLM is recorded as the author. The prediction date is the date of generation. The maturation date is set as prediction date plus 12 months, consistent with the convention applied throughout. The nature of the prediction is stored in a separate variable `estimate_type` where the estimate is flagged `llm_point_estimate`, `llm_scenario_estimate`, `source_point_estimate`, `source_scenario_estimate` and the `scenario` where the estimate is flagged `bear`, `base`, `bull`  in the case of scenario estimate and `single` in the case of point estimate.

A conviction score is calculated from the dispersion of source price predictions for a given ticker. The conviction score is a 5-level ordinal variable: 1 = very weak conviction, 2 = weak conviction, 3 = medium conviction, 4 = strong conviction, 5 = very strong conviction. Dispersion is measured using the coefficient of variation — standard deviation divided by mean predicted price — to ensure comparability across tickers with different price levels.
The conviction score is calculated only when the number of source predictions meets a minimum threshold, currently set at 5 but subject to revision. The coefficient of variation is mapped to the 5-level conviction scale using boundary values that are yet to be defined. When the number of source predictions is below the threshold, conviction is not calculated and null is stored.
A null conviction score can be overridden by manually entering a score. The provenance of the conviction score is recorded in the field conviction_source with values calculated or manual.

A database schema corresponding to the workflow description is available at https://dbdiagram.io/d/investment_system_mvp-69bbf6a678c6c4bc7a223b0a 

---

**Realised Data Collection Module**
Triggered by the scheduler when a maturation date is reached. Fetches the closing price for the instrument from yfinance. Writes the result to `realised_prices`. No source linkage — the realised price is a market fact, not synthesized from research sources.

---

**Scheduler**
Monitors `forecast_prices` for rows whose `maturation_date` equals or has passed today. Triggers the Realised Data Collection Module for each due row. Implemented with APScheduler or a daily cron job.

---

**User Interface**
Four screens:
Dashboard: active forecasts and their upcoming maturation dates (max 10 tickers, ordered by days to maturation (at least one day), descending), forecasts due for review today (all)
Forecast workspace: manual price prediction entry form
Review screen: displays original forecast, both spot and scenario forecasts, alongside realised price fetched automatically; user can add a free-text divergence note
Analytics view: price accuracy distributions and groupby breakdowns by source / institution / method / conviction / horizon type / ticker / instrument class

---

**Analysis module**

The analysis module operates on the stored data after ingestion is complete. Specific methods will be defined separately, but the stored data supports at minimum two analytical tracks: point estimate accuracy, where a single predicted price is compared against the realised price at one or more horizons, and scenario accuracy, where the realised price is evaluated against the bear/base/bull range. Both tracks can be expressed as vectors across multiple evaluation horizons rather than a single maturation date, reflecting the understanding that no single date can be treated as a theoretically grounded moment of prediction resolution. Patterns across sources, methods, horizon labels, and asset characteristics become meaningful once a sufficient number of completed forecast-realised pairs has accumulated.

A note on the source prediction distribution

To enable comparison between single-number source predictions and the LLM scenario set in the analysis stage, source predictions for each ticker at each point in time can be divided into tertiles: the lowest third of analyst targets represents the bear range, the middle third the base range, and the upper third the bull range. This is a descriptive property of the data rather than an assumption about individual analyst intent, and it creates structural comparability between the two sets without requiring analysts to have declared their scenario orientation.

---

### Phase 1: Initialization & The yfinance Gate
The user triggers the process for a specific ticker (e.g., **AAPL**).

* **Logic:** The system first calls the `yfinance` module.
    * **IF** `yfinance` returns analyst targets: The system proceeds.
    * **IF** `yfinance` returns empty: The process terminates for this ticker. No search, no audit, no synthesis.
* **Database Perspective:** 1.  Lookup `instrument_id` in `instruments`.
    2.  If `yfinance` succeeds:
        * Insert/Update `publishers` for the specific banks/analysts found.
        * Insert into `sources`: One record where `search_engine = 'yfinance'`.
        * Insert into `forecasts`: The price targets with `horizon_source = 'convention'`.
        * Insert into `forecast_sources`: Link the new forecast to the yfinance source.

---

### Phase 2: Search Engines
Only triggered if Phase 1 was successful.

* **Logic:** The system now knows the ticker is "active" and proceeds to fetch unstructured data via Tavily and/or Serper.
* **Database Perspective:**
    1.  A new record is created in `sources` for **every** unique URL or snippet found.
    2.  `search_query_full` and `search_engine` are populated.
    3.  `audit_status` is set to `pending`.

---

### Phase 3: The Audit Module
The system now looks at the `pending` sources from Phase 2.

* **Logic:** An LLM or heuristic evaluates the fetched search results for relevance.
* **Database Perspective:**
    * **Accepted:** `sources.audit_status` becomes `'accepted'`.
    * **Rejected:** `sources.audit_status` becomes `'rejected'`, and `rejection_reason` is filled.

---

### Phase 4: Synthesis & Lineage (Closing the Loop)
The system combines Yfinance data and the search engine data into a final set.

* **Logic:** The LLM reads all `accepted` sources (including the yfinance context) to create the synthesized scenarios.
* **Database Perspective:**
    1.  **New Synthesis Source:** Create a record in `sources` representing the LLM’s final synthesis report.
    2.  **Lineage (`source_inputs`):** Link a new synthesis `source_id` to every `input_source_id` the raw search results that the LLM was shown.
    3.  **Final Forecasts:**
        * Insert the Point Estimate (`llm_estimate_type = 'point'`, `llm_scenario = 'base'`).
        * Insert the Scenario Set (`llm_estimate_type = 'scenario'` for `bull`, `base`, and `bear`).