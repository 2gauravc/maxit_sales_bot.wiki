## MVP-1 Surface Area:
The initial capability layer Maxit exposes to RMs. 

### 1. Agents 

Maxit will be exposed to the user in the form of **Agents**. An Agent will represent a role - e.g. RM. 
  a) Maxit will have 1 Agent to begin with - the RM Agent

<img src="images/agentic_layers.jpeg" alt="Image Description" width="400" height="200">

- If you think about it in this frame, the RM agent is at the 'Planner' layer
- There will be two more 'Planner' agents for Maxit - Team Lead Agent, and Product Advisor Agent
- In the future Maxit can have a Multi Agent System (MAS) with more 'agent' layer agents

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
|10.| peer_scoring_summary      | peer_score_rule_v1                   | All                    |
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
5 data sources. 

|Sr.| Source Type        | Frequency | Format          | Use Cases                                      |
|---| ------------------ | --------- | --------------- | ---------------------------------------------- |
|1.| ARs (EDGAR)        | Annual    | PDF / JSON      | Peer/debt benchmarking                         |
|2.| Internal C360      | Quarterly | JSON / CSV      | Customer baseline                              |
|3.| News Headlines | Daily     | Title + Summary | Triggers, sentiment, risk/opportunity insights |
|4.| Stock Prices  | Daily     | Ticker + Values | Volatility detection, peer ranking             |
|5.| Simulated Txns | Weekly    | JSON / CSV      | WC stress, cash flow, internal behavior trends |

### 6. Namespaces 

9 namespaces. 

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

### 7. Router [NOT NEEDED]

3 core responsibilities of the Task Router.

|Step	| What it Determines|
|-----|-------------------|
|1.|Framework Selection	Based on user intent, agent type, and context (e.g. "This looks like Peer Comparison + Debt Analysis")|
|2.|Task Selection	Based on available data, policy, and Framework definition|
|3.|Blueprint Selection	Based on task + user profile (e.g. industry, preferred model)|

### 8. Shared Services Layer (Utilities)

31 unique capabilities. 

| Service| Capability| Description| Example Call |
|--------|-----------|--------------|------|
| customer_resolver| resolve| Find customer ID or ticker from name| `resolve("Broadcom") → "cust_123"`|
|                  | resolve_ticker| Map company name to ticker symbol| `resolve_ticker("Micron") → "MU"`|
|                  | resolve_from_ticker| Map ticker to customerID | `resolve_from_ticker("AVGO") → "cust_789"`|
|                  | get_customer_metadata| Fetch industry, geo, etc. for a customer| `get_customer_metadata("cust_123")`|
| peer_selector    | get_peers| Retrieve peer tickers for customer | `get_peers("cust_123") → ["MU", "TXN", "NVDA"]` |
|                  | set_peers| Manually define peer group| `set_peers("cust_123", ["INTC", "AMD"])`|
|                  | get_peer_group| Auto-fetch peers for an industry| `get_peer_group("Semiconductors")`|
|                  | validate_peer_set| Ensure peer group meets task minimum | `validate_peer_set([...], min=3)`|
| namespace_manager| get_namespace| Construct namespace from type + entity | `get_namespace("customer", "c360")`|
|                  | list_available_data| Show what data is present for a task| `list_available_data("cust_123", "revenue_comparison")` |
|                  | validate_data_availability | Confirm required data exists| `validate_data_availability([...])`             |
|                  | get_data_summary | Provide metadata for a namespace| `get_data_summary("internal/c360/customer/XYZ")`|
| policy_engine    | evaluate_policy | Check if user can access/act on data | `evaluate_policy("RM001", "external/ar/...")`   |
|                  | check_license_restrictions| Inspect quoting and sharing limits | `check_license_restrictions("external/ar/...")` |
|                  | enforce_display_rules| Enforce "summary only", redaction, etc. | `enforce_display_rules(namespace)`|
|                  | redact_if_required| Remove sensitive content before display    | `redact_if_required(text, namespace)`|
| blueprint_runner  | run_blueprint | Execute a blueprint with data | `run_blueprint("rev_compare_saas_v1", data)`|
|                  | log_run | Log execution and metadata | `log_run({...})`|
|                  | apply_fallback_logic| Apply rules if data is missing or low confidence| `apply_fallback_logic(0.62, output)`|
| prompt_filler    | fill_prompt | Fill LLM template with variables | `fill_prompt("peer_prompt_v1", vars)`|
|                  | generate_from_model | Call the LLM  | `generate_from_model("gpt-4", prompt)`|
|                  | highlight_variables | Debug a filled prompt| `highlight_variables(prompt)`|
| action_dispatcher| trigger_action  | Run post-task action | `trigger_action("save_as_analysis", payload)`|
|                  | log_action_outcome| Log user interaction| `log_action_outcome("action_123")`|
|                  | resolve_recipients | Map roles to users (e.g. RM, Product Advisor)| `resolve_recipients("RM", "cust_123")`|
| data_fetcher     | fetch | Retrieve raw data from namespace| `fetch("external/ar/company/AVGO")`|
|                  | extract_sections| Extract specific sections (e.g. MD&A)| `extract_sections(doc, ["MD&A", "Financials"])`|
|                  | convert_to_schema| Normalize data to expected structure | `convert_to_schema(raw_data, "AR_TABLE")`|
| feedback_logger  | log_feedback | Capture user rating or feedback on output| `log_feedback("peer_comparison", result, 4)`|
|                  | record_user_action| Log events like "saved insight", "dismissed" | `record_user_action("save_as_opportunity")`     |
|                  | summarize_feedback_loop| Aggregate feedback across users or tasks| `summarize_feedback_loop("RM Agent")`|

### 9. Actions 

1. Save to Client Intelligence - As interesting analysis 
2. Save to Client Intelligence - As Opportunity 
3. Send email with this analysis (using [Composio](https://composio.dev/tools?category=Collaboration+%26+Communication))

### 10. Maxit Reasoning Framework (MRF) 

### 11. Memory 

**Long Term Memory**
1. Client 
2. Relationship 
    - Opportunities (pursuing) 

**Short Term Memory**
