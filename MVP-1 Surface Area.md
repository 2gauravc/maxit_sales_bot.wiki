
## Capability Scope

### 1. Agents 

--removed 

### 2. Frameworks

-- removed 

### 3. Tasks

--removed 


### 4. Blueprints 

--removed 


### 5. Data  

-- removed 

### 6. Namespaces 

--removed. 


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

Two Long term Memory Use cases are in view for MVP-1. 
1. About the Client 
2. About the Relationship 

**Use Case - About the Client**

| Memory Type   | In-Scope Elements| Notes  |
|---------------|------------------|--------|
| Episodic  | a. Framework / Task / Blueprint Runs — e.g. `peer_comparison`, `financing_needs_detector` | Stored with timestamp, input parameters, and output snapshot|                              |
|           | b. Data Events — Sourcing (e.g. contract), ingestion (e.g. new AR), extraction (e.g. template run)| Traceable events with source, date, and change summary|                                    |
| Semantic  | a. Static Metadata — Industry, location, ownership, key people, peer set | Initially from C360 or extracted from ARs |
|           | b. Financials — Revenue, EBITDA, Debt, etc.| Treated as structured semantic memory|
|           | c. Strategic Focus — e.g. "Expansion into Asia", "IPO-ready", "Deleveraging" | Inferred or RM-annotated intent-level understanding|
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

1. Context Window 
2. Attention Mechanism 
3. Token Management 

Needs the following components: 
1. Context Formatter 
2. Memory Consoldiation buffer - Store stuff before consolidating into LTM 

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

## Feedback Loop 


## 12. Security: Authentication, Authorization, Policy Enforcement, and Auditing


## 13. Outcome Validation, User Feedback and Continuous Improvement

