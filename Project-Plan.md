Investment Prediction & Learning System — MVP Architecture Document
---
1. Purpose and Core Logic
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

The MVP is limited to companies included in the NASDAQ100 index, last updated 05/19/2025. https://www.nasdaq.com/solutions/global-indexes/nasdaq-100/companies
Symbol	Company Name
AAPL	APPLE INC.
ABNB	AIRBNB, INC CL A CMN
ADBE	ADOBE INC.
ADI	ANALOG DEVICES CMN
ADP	AUTOMATIC DATA PROCS
ADSK	AUTODESK INC
AEP	AMER ELC PWR CO CMN
ALNY	ALNYLAM PHARMACEUTICALS, INC.
AMAT	APPLIED MATERIALS
AMD	ADV MICRO DEVICES
AMGN	AMGEN
AMZN	AMAZON.COM INC
APP	APPLOVIN CORP CLA CM
ARM	ARM HOLDINGS PLC ADS
ASML	ASML HLDG NY REG
AVGO	BROADCOM INC.
AXON	AXON ENTERPRISE, INC
BKNG	BOOKING HOLDINGS INC
BKR	BAKER HUGHES CO
CCEP	COCA-COLA EUROPACIFI
CDNS	CADENCE DESIGN SYS
CEG	CONSTELLATION EN CM
CHTR	CHARTER COMMUNICATIO
CMCSA	COMCAST CORP A
COST	COSTCO WHOLESALE
CPRT	COPART, INC.
CRWD	CROWDSTRIKE HLD CM A
CSCO	CISCO SYSTEMS INC.
CSGP	COSTAR GROUP INC
CSX	CSX CORPORATION
CTAS	CINTAS CORP
CTSH	COGNIZANT TECH SOL
DASH	DOORDASH, INC. CL A
DDOG	DATADOG INC.L A CM
DXCM	DEXCOM
EA	ELECTRONIC ARTS INC
EXC	EXELON CORP CMN STK
FANG	DIAMONDBACK ENERGY
FAST	FASTENAL CO
FER	FERROVIAL SE
FTNT	FORTINET, INC.
GEHC	GE HEALTHCARE CM
GILD	GILEAD SCIENCES, INC
GOOG	ALPHABET CL C CAP  <---- not included
GOOGL	ALPHABET CL A CMN
HON	HONEYWELL INTL INC
IDXX	IDEXX LABORATORIES
INSM	INSMED INCORPORATED
INTC	INTEL CORP
INTU	INTUIT INC
ISRG	INTUITIVE SURG, INC.
KDP	KEURIG DR PEPPER INC
KHC	KRAFT HEINZ CO CMN
KLAC	KLA CP CMN STK
LIN	LINDE PLC
LRCX	LAM RESEARCH CORP
MAR	MARRIOTT INT CL A CM
MCHP	MICROCHIP TECHNOLOGY
MDLZ	MONDELEZ INTL CMN A
MELI	MERCADOLIBRE, INC.
META	META PLATFORMS, INC.
MNST	MONSTER BEVERAGE CP
MPWR	MONOLITHIC POWER SYSTEMS, INC.
MRVL	MARVELL TECH INC CMN
MSFT	MICROSOFT CORP
MSTR	MICROSTRATEGY INCORPORATED
MU	MICRON TECHNOLOGY
NFLX	NETFLIX, INC.
NVDA	NVIDIA CORPORATION
NXPI	NXP SEMICONDUCTORS
ODFL	OLD DOMINION FREIG
ORLY	O'REILLY AUTOMOTIVE
PANW	PALO ALTO NTWKS CM
PAYX	PAYCHEX, INC.
PCAR	PACCAR INC.
PDD	PDD HOLDINGS INC ADS
PEP	PEPSICO INC
PLTR	PALANTIR TECHNOLOGIES INC.
PYPL	PAYPAL HOLDINGS
QCOM	QUALCOMM INC
REGN	REGENERON PHARMACEUT
ROP	ROPER TECH CMN
ROST	ROSS STORES, INC.
SBUX	STARBUCKS CORP
SHOP	SHOPIFY, INC.
SNPS	SYNOPSYS, INC.
STX	SEAGATE TECHNOLOGY HOLDINGS PLC
TEAM	ATLASSIAN CLS A CS
TMUS	T-MOBILE US CMN
TRI	THOMSON REUTERS CORP
TSLA	TESLA, INC.
TTWO	TAKE-TWO INTERACTI
TXN	TEXAS INSTRUMENTS
VRSK	VERISK ANALYTICS INC
VRTX	VERTEX PHARMACEUTIC
WBD	WRNR BRS DS CM WI
WDAY	WORKDAY INC CL A
WDC	WESTERN DIGITAL CORP.
WMT	WALMART. INC
XEL	XCEL ENERGY CMN
ZS	ZSCALER, INC. CMN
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

For each accepted source and each ticker, the audit module extracts one single price prediction. The extraction is completed using an LLM. This prediction is stored together with its source metadata and the prediction date as declared in the source. Where no prediction date is available, the date of retrieval is used as an imputed substitute. For each stored prediction, the nature of the horizon is stored in the variable `horizon_source` which indicates whether the horizon was `source_declared`, `source_imputed`, or `12_month_convention`.

---

**Price generation module**

Once data fetching is complete, all accepted source texts for a given ticker are passed to an LLM. The LLM receives a prompt to synthesize the available information and generate two sets of price predictions for a 12-month horizon (applied here as an explicit and deliberate convention):

- A single point estimate — one synthesized price per ticker, structurally comparable to the single-number source predictions stored in earlier modules
- A scenario set — bear, base, and bull price estimates per ticker, reflecting the distributional nature of price forecasts

Both outputs are stored in the database. The LLM is recorded as the author. The prediction date is the date of generation. The maturation date is set as prediction date plus 12 months, consistent with the convention applied throughout. The nature of the prediction is stored in a separate variable `LLM_estimate_type` where the point estimate is flagged `llm_single` and the scenario set is flagged `llm_scenario`.

---

**A note on the source prediction distribution**

To enable comparison between single-number source predictions and the LLM scenario set in the analysis stage, source predictions for each ticker at each point in time can be divided into tertiles: the lowest third of analyst targets represents the bear range, the middle third the base range, and the upper third the bull range. This is a descriptive property of the data rather than an assumption about individual analyst intent, and it creates structural comparability between the two sets without requiring analysts to have declared their scenario orientation.

---

**Analysis module**

The analysis module operates on the stored data after ingestion is complete. Specific methods will be defined separately, but the stored data supports at minimum two analytical tracks: point estimate accuracy, where a single predicted price is compared against the realised price at one or more horizons, and scenario accuracy, where the realised price is evaluated against the bear/base/bull range. Both tracks can be expressed as vectors across multiple evaluation horizons rather than a single maturation date, reflecting the understanding that no single date can be treated as a theoretically grounded moment of prediction resolution. Patterns across sources, methods, horizon labels, and asset characteristics become meaningful once a sufficient number of completed forecast-realised pairs has accumulated.
