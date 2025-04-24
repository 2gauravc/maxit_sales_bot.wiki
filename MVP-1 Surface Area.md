## MVP-1 Surface Area:
The initial capability layer Maxit exposes to RMs. 

## Business Scope

**Industries**

| Industry                       | Why It’s Included                                                   |
|-------------------------------|----------------------------------------------------------------------|
| Semiconductors|Rich financial disclosures, strong margin and capex patterns, active peer landscape |
| Telecom Infrastructure / Services|High leverage, opex/capex intensity, refinancing risk, stable peer comps|
| Shipping |Asset-heavy, cyclical earnings, useful for stress testing and debt analysis |
| Aviation| High fixed costs, seasonal cash flows, strong signals for financing needs |

**Companies** 

🔹 Semiconductors

| Company  | Ticker |
| -------- | ------ |
| Broadcom | AVGO   |
| Micron   | MU     |
| Nvidia   | NVDA   |
| AMD      | AMD    |
| Intel    | INTC   |

🔹 Telecom Infrastructure / Services

| Company            | Ticker   |
| -------------------| ------------- |
| Bharti Airtel     | BHARTIARTL.NS |
| Reliance Jio (via RIL) | RELIANCE.NS   |
| Verizon                | VZ            |
| AT&T                   | T             |
| Vodafone Group         | VOD           |

🔹 Shipping

| Company          | Ticker      |
| ---------------- | ----------- |
| Maersk           | MAERSK-B.CO |
| Hapag-Lloyd      | HLAG.DE     |
| NYK Line         | 9101.T      |
| Mitsui OSK Lines | 9104.T      |
| ZIM Integrated   | ZIM         |

🔹 Aviation
| Company            | Ticker |
| ------------------ | ------ |
| Delta Airlines     | DAL    |
| United Airlines    | UAL    |
| Lufthansa          | LHA.DE |
| Air France–KLM     | AF.PA  |
| Emirates (private) | N/A    |

🔹 RM and Team Structure

|Team Lead | TL User ID | TL Email | TL Base | RM Name | RM User ID | RM Email | RM Base | Assigned Companies|
|----|----|---|---|---|--|--|--|--|
|Laura Schneider | tl2001 | laura.schneider@maxit.dev | Berlin | Ankit Mehra | u1001 | ankit.mehra@maxit.dev | Munich | Broadcom (AVGO), AMD (AMD)|
|  |  |  |  | Wei Ling | u1002 | wei.ling@maxit.dev | Shanghai | Micron (MU), Nvidia (NVDA), Intel (INTC)|
|Rajeev Nair | tl2002 | rajeev.nair@maxit.dev | Mumbai | Sofia Martinez | u1003 | sofia.martinez@maxit.dev | Madrid | Bharti Airtel (BHARTIARTL.NS), Reliance Jio (RELIANCE.NS)|
| |  |  |  | Tomoko Saito | u1004 | tomoko.saito@maxit.dev | Tokyo | Verizon (VZ), AT&T (T), Vodafone Group (VOD)|
|Chen Lei | tl2003 | chen.lei@maxit.dev | Hong Kong | Fatima Al-Farsi | u1005 | fatima.alfarsi@maxit.dev | Dubai | Maersk (MAERSK-B.CO), Hapag-Lloyd (HLAG.DE)|
| |  |  |  | Lucas Dubois | u1006 | lucas.dubois@maxit.dev | Paris | NYK Line (9101.T), Mitsui OSK Lines (9104.T), ZIM Integrated (ZIM)|
|Amanda Blake | tl2004 | amanda.blake@maxit.dev | New York | Rakesh Sharma | u1007 | rakesh.sharma@maxit.dev | San Francisco | Delta Airlines (DAL), United Airlines (UAL)|
 ||  |  |  | Elena Petrova | u1008 | elena.petrova@maxit.dev | Amsterdam | Lufthansa (LHA.DE), Air France–KLM (AF.PA), Emirates (private)|

## Capability Scope

### 1. Agents 

a) Maxit will have 1 Agent to begin with - the RM Agent
b) For the near future the sub-agents (domain or functional) will just be internal execution helpers — no need to elevate them as "core concepts"


### 2. Frameworks

|Sr.| Framework ID             | Task Name                          | Owned by Agent                |
|--| ------------------------- | ---------------------------------- | ----------------------------- |
|1.| peer_comparison           | Peer Comparison                    | RM Agent                      |
|2.| debt_profile_analysis     | Debt Profile Analysis              | RM Agent                      |
|3.| financing_need_assessment | Financing Needs Assessment         | RM Agent                      |

3 frameworks. 
- Peer Comparison
- Debt Profile Analysis 
- Financing  Need Assessment

### 3. Tasks
14 tasks (2 reused across 2 frameworks). 

Tasks: Global Task Registry for MVP-1

|Sr.| Task ID                   | Task Name                          | Used In Framework(s)          |
|--| ------------------------- | ---------------------------------- | ----------------------------- |
|1.| revenue_comparison        | Revenue Growth Benchmarking        | Peer Comparison               |
|2.| cost_structure_comparison | Cost Structure Analysis            | Peer Comparison               |
|3.| profitability_comparison  | Profitability Benchmarking         | Peer Comparison               |
|4.| leverage_analysis         | Leverage Ratio & Capital Structure | Peer Comparison, Debt Profile |
|5.| peer_scoring_summary      | Overall Peer Scorecard             | Peer Comparison               |
|6.| maturity_risk             | Maturity Risk Assessment           | Debt Profile                  |
|7.| interest_burden           | Interest Coverage & Cost Analysis  | Debt Profile                  |
|8.| debt_trend                | Debt Trend Overview                | Debt Profile, Financing Need  |
|9.| covenant_healthcheck      | Covenant Headroom                  | Debt Profile                  |
|10.| operating_cash_gap        | Operating Cash Flow Stress Check   | Financing Need                |
|11.| investment_pressure       | Investment Spend vs Capacity       | Financing Need                |
|12.| debt_service_pressure     | Debt Service Headroom              | Financing Need                |
|13.| financing_gap_estimate    | Net Cash Flow Gap Estimation       | Financing Need                |
|14.| financing_trigger_flag    | Potential Financing Need Flag      | Financing Need                |

### 4. Blueprints 

28 Blueprints acrosss the 14 tasks. 

|Sr.| Task ID                   | Blueprint ID                         | Industry               |
|---| ------------------------- | ------------------------------------ | ---------------------- |
|1.| revenue_comparison        | revenue_comparison_generic_v1        | All                    |
|2.| revenue_comparison        | rev_compare_semis_v1                 | Semiconductors         |
|3.| cost_structure_comparison | cost_structure_comparison_generic_v1 | All                    |
|4.| cost_structure_comparison | cost_struct_telco_v1                 | Telecom Infrastructure |
|5.| profitability_comparison  | profitability_comparison_generic_v1  | All                    |
|6.| profitability_comparison  | profit_benchmark_aviation_v1         | Aviation               |
|7.| leverage_analysis         | leverage_analysis_generic_v1         | All                    |
|8.| leverage_analysis         | leverage_analysis_transport_v1       | Shipping, Aviation     |
|9.| peer_scoring_summary      | peer_scoring_summary_generic_v1      | All                    |
|10.| peer_scoring_summary     | peer_score_rule_v1                   | All                    |
|11.| maturity_risk             | maturity_risk_generic_v1             | All                    |
|12.| maturity_risk             | maturity_risk_shipping_v1            | Shipping               |
|13.| interest_burden           | interest_burden_generic_v1           | All                    |
|14.| interest_burden           | interest_coverage_calc_v1            | Telecom                |
|15.| debt_trend                | debt_trend_generic_v1                | All                    |
|16.| debt_trend                | debt_trend_chart_v1                  | All                    |
|17.| covenant_healthcheck      | covenant_healthcheck_generic_v1      | All                    |
|18.| covenant_healthcheck      | covenant_ratio_check_v1              | Semiconductors         |
|19.| operating_cash_gap        | operating_cash_gap_generic_v1        | All                    |
|20.| operating_cash_gap        | inventory_op_cash_calc_v1            | Semiconductors         |
|21.| investment_pressure       | investment_pressure_generic_v1       | All                    |
|22.| investment_pressure       | investment_surge_detector_v1         | Aviation               |
|23.| debt_service_pressure     | debt_service_pressure_generic_v1     | All                    |
|24.| debt_service_pressure     | principal_due_llm_v1                 | Shipping               |
|25.| financing_gap_estimate    | financing_gap_estimate_generic_v1    | All                    |
|26.| financing_gap_estimate    | cashflow_gap_chart_v1                | All                    |
|27.| financing_trigger_flag    | financing_trigger_flag_generic_v1    | All                    |
|28.| financing_trigger_flag    | trigger_scorecard_semis_v1           | Semiconductors         |

### 5. Data  
6 data sources. 

|Sr.| Source Type        | Frequency | Format          | Use Cases                                      |
|---| ------------------ | --------- | --------------- | ---------------------------------------------- |
|1.| ARs (EDGAR)        | Annual    | PDF / JSON      | Peer/debt benchmarking                         |
|2.| Internal C360      | Quarterly | JSON / CSV      | Customer baseline                              |
|3.| News Headlines | Daily     | Title + Summary | Triggers, sentiment, risk/opportunity insights |
|4.| Stock Prices  | Daily     | Ticker + Values | Volatility detection, peer ranking             |
|5.| Simulated Txns | Weekly    | JSON / CSV      | WC stress, cash flow, internal behavior trends |
|6.| Call report | Adhoc     | text (via chat)      | Financing Need |


### 6. Namespaces 

11 namespaces. 

Each namespace is:
-Associated with a domain-specialist agent
-Agents can have:
  -Read access to other domains
  -Write/update authority for their own namespace(s)

|Sr.| Namespace | Description                                                  |Agent Mapping|
|---| ----------| ------------------------------------------------------------ |-------------|
|1. | external/ar/company/{ticker}    | Annual Reports from EDGAR(public)       |RM Agent (or its sub-agent)|
|2. | external/news/company/{ticker}  | News headlines or snippets from public sources|RM Agent (or its sub-agent)|
|3. |external/market/company/{ticker}| Stock price & valuation snapshots (free APIs or static data) |RM Agent (or its sub-agent)|
|4. |internal/c360/customer/{cust_id}| Structured internal customer profile (C360 data)|RM Agent (or its sub-agent)|
|5. |internal/txn/customer/{cust_id} | Simulated transaction or usage data|RM Agent (or its sub-agent)|
|6. |internal/insights/              | Root for all system-generated insights|NA|
|7. |internal/insights/customer/{cust_id}| Insights generated for a specific customer|RM Agent (or its sub-agent)|
|8. |internal/insights/industry/{industry_id} | Aggregated insights generated for an industry or peer group|Industry Agent (or its sub-agent)|
|9.| internal/users/{rm_id}/ | Personal workspace for RMs — drafts, saved views, scratchpad |User Context Agent or its sub-agent|
|10.| internal/callreport/customer/{cust_id}|	Unstructured call notes or RM-client interactions| RM Agent (or its sub-agent)|
|11.| internal/users/{user_id}/sessions/{session_id}|Raw chat, auto tag with metadata|User Context Agent or its sub-agent|

### 7. Router [NOT NEEDED - MRF will do this]

3 core responsibilities of the Task Router.

|Step	| What it Determines|
|-----|-------------------|
|1.|Framework Selection	Based on user intent, agent type, and context (e.g. "This looks like Peer Comparison + Debt Analysis")|
|2.|Task Selection	Based on available data, policy, and Framework definition|
|3.|Blueprint Selection	Based on task + user profile (e.g. industry, preferred model)|

### 8. Shared Services Layer (Utilities)

31 unique capabilities. 

|Sr.| Service| Capability| Description| Example Call |
|--|--------|-----------|--------------|------|
|1.| customer_resolver| resolve| Find customer ID or ticker from name| `resolve("Broadcom") → "cust_123"`|
|2.|customer_resolver| resolve_ticker| Map company name to ticker symbol| `resolve_ticker("Micron") → "MU"`|
|3.|customer_resolver| resolve_from_ticker| Map ticker to customerID | `resolve_from_ticker("AVGO") → "cust_789"`|
|4.|customer_resolver| get_customer_metadata| Fetch industry, geo, etc. for a customer| `get_customer_metadata("cust_123")`|
|5.|peer_selector| get_peers| Retrieve peer tickers for customer | `get_peers("cust_123") → ["MU", "TXN", "NVDA"]` |
|6.|peer_selector| set_peers| Manually define peer group| `set_peers("cust_123", ["INTC", "AMD"])`|
|7.|peer_selector| get_peer_group| Auto-fetch peers for an industry| `get_peer_group("Semiconductors")`|
|8.|peer_selector| validate_peer_set| Ensure peer group meets task minimum | `validate_peer_set([...], min=3)`|
|9.|namespace_manager| get_namespace| Construct namespace from type + entity | `get_namespace("customer", "c360")`|
|10.|namespace_manager|list_available_data| Show what data is present for a task| `list_available_data("cust_123", "revenue_comparison")`|
|11.|namespace_manager| validate_data_availability | Confirm required data exists| `validate_data_availability([...])`             |
|12.|namespace_manager| get_data_summary | Provide metadata for a namespace| `get_data_summary("internal/c360/customer/XYZ")`|
|13.|policy_engine | evaluate_policy | Check if user can access/act on data | `evaluate_policy("RM001", "external/ar/...")`   |
|14.|policy_engine | check_license_restrictions| Inspect quoting and sharing limits | `check_license_restrictions("external/ar/...")` |
|15.|policy_engine | enforce_display_rules| Enforce "summary only", redaction, etc. | `enforce_display_rules(namespace)`|
|16.| redactor| Remove sensitive content before display    | `redact_if_required(text, namespace)`|
|17.|blueprint_runner | run_blueprint | Execute a blueprint with data | `run_blueprint("rev_compare_saas_v1", data)`|
|18.|blueprint_runner| log_run | Log execution and metadata | `log_run({...})`|
|19.|blueprint_runner| apply_fallback_logic| Apply rules if data is missing or low confidence| `apply_fallback_logic(0.62, output)`|
|20.|prompt_filler | fill_prompt | Fill LLM template with variables | `fill_prompt("peer_prompt_v1", vars)`|
|21.|prompt_filler| generate_from_model | Call the LLM  | `generate_from_model("gpt-4", prompt)`|
|22.|prompt_filler| highlight_variables | Debug a filled prompt| `highlight_variables(prompt)`|
|23.|action_dispatcher| trigger_action  | Run post-task action | `trigger_action("save_as_analysis", payload)`|
|24.|action_dispatcher| log_action_outcome| Log user interaction| `log_action_outcome("action_123")`|
|25.|action_dispatcher| resolve_recipients | Map roles to users (e.g. RM, Product Advisor)| `resolve_recipients("RM", "cust_123")`|
|26.|data_fetcher| fetch | Retrieve raw data from namespace| `fetch("external/ar/company/AVGO")`|
|27.|data_fetcher| extract_sections| Extract specific sections (e.g. MD&A)| `extract_sections(doc, ["MD&A", "Financials"])`|
|28.|data_fetcher| convert_to_schema| Normalize data to expected structure | `convert_to_schema(raw_data, "AR_TABLE")`|
|29.|feedback_logger| log_feedback | Capture user rating or feedback on output| `log_feedback("peer_comparison", result, 4)`|
|30.|feedback_logger| record_user_action| Log events like "saved insight", "dismissed" | `record_user_action("save_as_opportunity")`     |
|31.|feedback_logger| summarize_feedback_loop| Aggregate feedback across users or tasks| `summarize_feedback_loop("RM Agent")`|

### 9. Actions 

1. Save to Client Intelligence - As interesting analysis 
2. Save to Client Intelligence - As Opportunity 
3. Send email with this analysis (using [Composio](https://composio.dev/tools?category=Collaboration+%26+Communication))

### 10. Maxit Reasoning Framework (MRF) 

### 11. Memory 

#### Long Term Memory

**Use Case - About the Client**

| Memory Type   | In-Scope Elements| Notes  |
|---------------|------------------|--------|
| Episodic  | a. Framework / Task / Blueprint Runs — e.g. `peer_comparison`, `financing_needs_detector` | Stored with timestamp, input parameters, and output snapshot|                              |
|           | b. Data Events — Sourcing (e.g. contract), ingestion (e.g. new AR), extraction (e.g. template run)| Traceable events with source, date, and change summary|                                    |
| Semantic  | a. Static Metadata — Industry, location, ownership, key people, peer set | Initially from C360 or extracted from ARs |
|           | b. Financials — Revenue, EBITDA, Debt, etc.| Treated as structured semantic memory|
|           | c. Strategic Focus — e.g. “Expansion into Asia”, “IPO-ready”, “Deleveraging” | Inferred or RM-annotated intent-level understanding|
|           | d. Other Banking relationships |Who does the client bank with, what do use them for    |
|Procedural | a. Company-Specific Blueprints — E.g. “Always include WC stress test for XYZ Ltd” | Customized task paths based on known client behavior|
|            |b. Response Triggers — Client Specific E.g. "If XYZ Ltd’s debt ratio worsens, suggest refinancing" | Connects to semantic memory updates + event conditions |


**Use Case: Relationship**

| Memory Type   | In-Scope Elements| Notes  |
|---------------|------------------|--------|
|Episodic       | a. Call Reports — Entered conversationally via chat, tagged to customer |Stored in `internal/callreport/customer/{id}`|
|               | b. Past Actions log| What actions were taken , e.g. email sent||
|               | c. Opportunties| Opportunities being pursued, dropped etc.|Captures deal terms, timing, outcome; used for strategic patterning -> to semantic memory|
|               | d. Past Deals — Closed or declined transactions (e.g. loans, FX, bonds)||
|               | e. Past Pitchbooks — Decks presented to client during prior interactions | Indexed by topic, date, opportunity, and optionally outcome. Not the deck itself, but the summary content|
|Semantic       | a. Known product need (e.g. FX hedging)|Does the client hedge FX, what amount etc.   ||
|               | b. Customer's view of the bank|Only for Asia, for US Debt issuance  | |
|               | c. Bank's view of the customer|What the customer should focus on, what is competition doing ||
|               | d. Relationship Temperature — Inferred sentiment or engagement level | Based on call frequency, tone, issue resolution lag, etc. |
| Procedural| a. Contact Info — Preferred contact (e.g. CFO), contact method, protocol  |Pulled from C360; available as context in workflows||


**Use Case: User (RM / Team Lead)**

| Memory Type   | In-Scope Elements | Notes   |
|---------------|-------------------|---------|
| Episodic  | a. Recent Activity — Last accessed clients, pitchbooks, blueprints | Enables task continuation and context-sensitive prompts|
|           | b. Task History — Executed blueprints, data fetches, insight generations| Stored with task UUID, timestamp, and input parameters  |
| Semantic  | a. User Role — RM, Team Lead, Industry focus, seniority | Pulled from user profile; enables filtered experiences|
|           | b. Product/Sector Focus — Inferred from usage patterns  | Can guide proactive recommendations or homepage personalization|
| Procedural| a. Blueprint Preferences — Frequently used workflows or configuration settings  | E.g. "Always include peer benchmark slide in pitch"   |
|           | b. Trigger Rules — User-specific alert conditions | E.g. “Notify me if revenue drops >25% for any client” (optional)|

Other aspects of LT memory not tied to individual use case: 
1. Chat Sessions 

**Implementation** 

|Memory|Dev|Prod|Remarks|
|------|---|----|-------|
|Episodic|Postgres|DynamoDB||
|Semantic|MongoDB Local|AWS Document DB||
|Procedural|JSON/YAML|DynamoDB||

#### Short Term Memory 


#### Other Aspects of Memory 

1. Retrieval System
2. Memory Consolidation: What to remember long term
    - What to transfer from Episodic to Semantic or Procedural memory 
3. Memory Consolidation; What to forget?
    - Time based decay
4. Integrate memory with agent reasoning 
    - Context Preparation: Incorporate relevant memories into context window 
    - In-process retrieval: Pull additional memories during reasoning process
    - Post reponse consolidation: Indentify new information for storage based on user interaction 

**Short Term Memory**



## 12. Security: Authentication, Authorization, Policy Enforcement, and Auditing


## 13. Outcome Validation, User Feedback and Continuous Improvement

