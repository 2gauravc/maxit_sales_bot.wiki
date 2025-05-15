## Business Scope 

### Concept 

Maxit will offer the full range of Corporate Banking Intelligence across Industries, Companies and geographies. 

### MVP-1 Surface Area 

In MVP-1 Maxit will have access to SEC Agent with basic information about Filings & Financials. It will cover US Listed entities. 

### Subsequent MVP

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

Maxit will have a fictitious team of RMs and Team Heads. 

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


## Capability Scope - Design of Maxit 

Maxit design has the following constructs. 

### 1. Chat UI 

#### Concept 
Since Maxit is a conversational system it will have only a chat UI frontend. 
The final UI for Maxit will be OpenWebUI

#### MVP-1 Surface Area 
Langraph Studio. Although this is a debugging tool, it serves as a UI too. 

### 2. Agent Orchestration Framework 

Langgraph. 


### 3. Agents 

#### Concept 

In Maxit, an **Agent**  is a **LangGraph-based planner** that interprets user queries, manages memory, and delegates tasks. 

This means that the **Agents** are
1. Orchestrators; not doers 
2. They detect intent (framework_id) and route dynamically to frameworks 

The **Agent** may invoke other [Frameworks](#2-frameworks) **Sub-Agents** - for example peer comparison framework. [Frameworks](#2-frameworks) are also **LangGraph-based planners**. 

Maxit will eventually evolve into a Multi Agent System (MAS) - like the picture below. 
<img src="images/agentic_layers.jpeg" alt="Image Description" width="400" height="200">


- The 'Planner' (or 'Agent') layer will be role based - e.g. `RM-Agent`. 
- The 'Sub-Agents' layers isn't frozen as yet - there could be more layers of sub-agents eventually based on: 
  a) Domain - Client, Industry, Relationship, Macroeconomy OR 
  b) Function - e.g Annual Report Processing Agent. 
  c) Analytical workflows like 'peer_comparison' or 'financing_needs_detector'.

#### MVP-1 Surface Area 

b) 1 'Agent Layer' Agent: SEC Filing Agent

#### MVP-2 and beyond 
a) 1 'Planner Layer' Agent: The `RM Agent`
a) Analytical workflows like 'peer_comparison' will also be 'Sub-agents'. Refer [Frameworks](#2-frameworks) for more on these analytical workflows


#### Code Construct 
As per [Langgraph Framework](https://langchain-ai.github.io/langgraph/tutorials/introduction/)

### 4. Tools 

#### Concept 

Usage of tools in Maxit is different from the typical orchestrator agent. 

- Typical Orchestrator Agent uses tools (RAG, web search, calculators) to directly answer user prompts in a flat, reactive way — it’s both planner and executor
- Maxit Orchestrator Agent uses tools mainly for one-off lookups; for analytical queries, it delegates to frameworks and blueprints that own the reasoning and tool invocation
- This separation ensures Maxit can scale structured reasoning without bloating the Orchestrator with complex execution logic.
Executable functions Maxit can invoke during task execution, reasoning, or interaction

#### 🔧 Maxit Tool Categories

| Category                 | Purpose                                                                      | Example Tools                                                                 |
|--------------------------|------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| **Data Pipelines**           | Retrieve, parse, and structure raw information from internal or external sources | `fetch_data()`, `extract_sections()`, `convert_to_schema()`                    |
| **Execution Tools**      | Generate, execute, or reason using models and logic flows                   | `run_blueprint()`, `fill_prompt()`, `generate_from_model()`, `invoke_task()`   |
| **Policy & Governance Tools** | Enforce internal rules, access control, licensing, and compliance         | `evaluate_policy()`, `check_license_rules()`, `enforce_namespace_scope()`      |
| **Shared Service Tools** | Lookups and utilities that span namespaces or entities                      | `resolve_customer()`, `get_peers()`, `get_ownership_tree()`                    |
| **Action Tools**         | Trigger downstream effects or user-facing results                           | `trigger_action()`, `log_action_outcome()`, `start_teams_chat()`, `save_to_intelligence()` |
| **Monitoring & Validation Tools** | Log outputs, evaluate quality, and enable feedback loops                 | `log_output_score()`, `send_to_opik()`, `track_eval_metric()`                  |
| **Memory Tools**         | Access long-term memory or recall relevant past context                     | `get_memory_snapshot()`, `recall_related_deals()`, `retrieve_call_reports()`   |

They are modular, stateless, and shared across agents and services.

#### MVP-1 Surface Area 

| **Category**              | **Tools**                                                                                          |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| Data Pipelines  |   None |
| Execution Tools | 1) web search<br>2) get_ticker_given_name<br>3) get_cik<br>4) get_latest_filings<br>5) get_financial_statement (cash flow, bs, income statement) |
| Memory Tools     |   1) save_client_memory<br>2) get_client_info<br> 3) update_client_info |
| Observability Tools  |None|
| Policy & Governance Tools | None       |
| Action Tools          | None           |
|Utility (Common) Tools| None|

### 5. Actions 

#### Concept 
Agent needs to act. 

✅ Tasks = Maxit’s “brain” (analysis, reasoning)
✅ Actions = Maxit’s “arms & legs” (doing, triggering, executing)

Action examples
: 
1. Save to Client Intelligence - As interesting analysis 
2. Save to Client Intelligence - As Opportunity 
3. Start a Teams chat (with..)
4. Send email with this analysis 
5. Schedule a  meeting to talk about this (with..)
6. Prepare a pitch deck (financing) 

#### MVP-1 Surface Area 

None. 

### 6. Data  

#### Concept 

Data is central to intelligence. 


#### MVP-1 Surface Area 

6 data sources.

|Sr.| Source Type        | Frequency | Format          | Use Cases                                      |
|---| ------------------ | --------- | --------------- | ---------------------------------------------- |
|1.| ARs (EDGAR)        | Annual    | PDF / JSON      | Peer/debt benchmarking                         |
|2.| Internal C360      | Quarterly | JSON / CSV      | Customer baseline                              |
|3.| News Headlines | Daily     | Title + Summary | Triggers, sentiment, risk/opportunity insights |
|4.| Stock Prices  | Daily     | Ticker + Values | Volatility detection, peer ranking             |
|5.| Simulated Txns | Weekly    | JSON / CSV      | WC stress, cash flow, internal behavior trends |
|6.| Call report | Adhoc     | text (via chat)      | Financing Need |

#### Code Construct 

Data will have the following code constructs: 

1. Data Sources: e.g. External source S&P 
2. Data Ingestor - Fetches raw data from source 
3. Extraction Template - Defines an extraction schema from a source (e.g. Extraction tempalte for Annual Report)
4. Template Runner - Processes raw data to populate the Extraction Template (e.g. Popualte Hedging Notional Field from Annual Report) 
5. Structured Document - The final structured output — a clean, consistent, machine-usable document based on the template (e.g., a JSON object with all extracted fields neatly populated)

##### Data Sources Code Construct

```python
class DataSource:
    def __init__(self, source_id: str, source_type: str, frequency: str, format: str, use_cases: list):
        self.source_id = source_id  # e.g., "external/ar"
        self.source_type = source_type  # e.g., "Annual Reports"
        self.frequency = frequency  # e.g., "Annual"
        self.format = format  # e.g., "PDF"
        self.use_cases = use_cases  # e.g., ["peer_benchmarking", "debt_analysis"]
```

##### Data Ingestor Code Construct

```python
class DataIngestor:
    def __init__(self, source: DataSource):
        self.source = source

    def fetch(self, entity_id: str, date_range: str) -> str:
        # Downloads raw file or pulls API data
        return "/tmp/ar_AVGO_2024.pdf"
```

##### ExtractionTemplate Code Construct 

```python
class ExtractionTemplate:
    def __init__(self, template_id: str, name: str, fields_to_extract: list, applicable_source: str, industry_scope: list = None):
        self.template_id = template_id
        self.name = name
        self.fields_to_extract = fields_to_extract  # e.g., ["total_revenue", "debt_to_equity"]
        self.applicable_source = applicable_source  # e.g., "external/ar"
        self.industry_scope = industry_scope or []
```

##### TemplateRunner Code Construct 

```python
class TemplateRunner:
    def __init__(self, template: ExtractionTemplate):
        self.template = template

    def run(self, file_path: str) -> dict:
        # Load raw file
        parsed_doc = extract_sections(file_path, sections=["MD&A", "Financials"])
        results = {}
        for field in self.template.fields_to_extract:
            results[field] = llm_extract_field(parsed_doc, field)
        return results
```

##### StructuredDocument Code Construct

```python
class StructuredDocument:
    def __init__(
        self,
        entity_id: str,
        source: str,
        year: int,
        template_id: str,
        extracted_fields: dict,
        namespace: str
    ):
        self.entity_id = entity_id
        self.source = source  # Original file source or reference
        self.year = year
        self.template_id = template_id
        self.extracted_fields = extracted_fields
        self.namespace = namespace  # NEW: Used for storage, retrieval, access
```

### 7. Memory 

Agent Memory has 3 components: 
1. Long Term Memory 
2. Short Term Memory 
3. Feedback Loop - HOw to change memory content / structures over time based on user feedback

#### Concept - Long Term Memory 

Long Term Memory is about 
1) What to remember?
2) When to update? 
3) When to retrieve? 
4) What to retrieve? 
5) Consolidating memory over time 

**1) What to remember? (Vertical) Domains** 

1. Client (RM Agent or its sub-Agent)
2. Relationship (RM Agent) 
    - Opportunities (pursuing) 
    - Deals (ongoing, past)
    - Call Reports (past interactions) 
3. Product (Product Agent or its sub-Agent)
    - Differentiators (bank) 
    - Opportunities (product level)
4. Strategy (Strategy Agent or its sub-Agent) 
    - Proposition 
    - Differentiators (Bank) 
    - Opportunities (Product, Strategic) 
5. Case Studies (Team Lead Agent or its sub-Agent)
6. User (Preferences, Previous Chats via User Context Agent or its sub-agent)
7. Industry (Industry Agent or its sub-agent)
8. Macroeconomic (Macroeconomic Agent or its sub-Agent)

**1) What to remember? (Horizontal) Modalities** 
1. Episodic - decide persistence window 
2. Semantic - Domain knowledge (including compliance requirements)
3. Procedural - Fluidity vs. structure 

**2) When to update**

<img src="images/ltm_update.JPG" alt="Image Description" width="400" height="300">

Updating long-term memory is driven by *relevance, persistence, and change*. 

Updates should occur when new information is significant enough to influence future reasoning or decisions—such as a new client deal, a product opportunity, or a strategic shift. 

- Episodic memory, updates are triggered by event completion (e.g., end of a client call), with a configurable persistence window. 
- Semantic memory, updates follow the emergence of new validated knowledge (e.g., product differentiators or industry trends)
- Procedural memory evolves with repeated successful workflows or explicit human feedback. 

Long Term memory is implemented via stores such as Postgreql or MongoDB. 

**3) When to retrieve from Long Term Memory?** 

The bot must recognize key moments where past context, domain knowledge, or prior interactions enhance its response
1) Task initiation based on intent detection. Refer Frameworks
2) User clarification - based on Retrieval cues (e.g. terms like "earlier", "last time", "previous deal")

Timely retrieval ensures continuity, relevance, and depth in reasoning, without overloading each step with unnecessary recall. 

**4) What to retrieve from Long term Memory**

The agent must retrieve the most relevant memory chunks to support the current task, without introducing noise. This is typically handled through Retrieval-Augmented Generation (RAG) or similar mechanisms, which use:

- Vector similarity search – matching user queries against embedded memory chunks
- Query rewriting – reframing the user input to improve retrieval precision
- Metadata filtering – narrowing retrieval by tags like client, date, or topic
- Contextual scoring – ranking results based on task type, recency, or frequency
- Retrieval constraints – limiting results to top-K or domain-specific namespaces

For example:

```text
[User Query]
→ "What was XYZ Ltd’s EBITDA margin in FY23?"
     ↓
[What data is relevant?]
  → Entity: XYZ Ltd  
  → Metric: EBITDA margin  
  → Year: FY23  
  → Namespace needed: `external/ar/company/xyz` (Annual Report)
     ↓
[Memory Retriever / Namespace Access]
  → Hits LTM index for:
   - Latest AR metadata
   - Structured financials extracted from PDF
   - Validates user has access to `external/ar/...`
     ↓
[Relevant chunks fetched from LTM]
  → Retrieved memory object:
```
**5) How to consolidate memory over time?**

1. Transfer from one modality to another
    - What to transfer from Episodic to Semantic or Procedural memory 
2. What to forget?
    - Time based decay (e.g. TTL)
    - Drop low value chat sessions " logged in but didn't do much"
 
#### Concept - Short Term Memory

Short-Term Memory (STM) supports the active conversation and is scoped to a single chat session. It incldues: 
1. The ongoing conversation – full message history or a compressed summary if the dialogue is long
2. Retrievals from Long-Term Memory (LTM) – contextual inserts to enrich the conversation with relevant past knowledge
3. Working notes or intermediate state – task-specific variables, flags, or tool outputs that guide multi-step reasoning within the session

In LangGraph, STM is implemented through:
1. State persistence within a thread
  - A thread represents one conversational session.
  - The state includes the chat messages and can optionally store metadata (e.g., user ID, intent, timestamp).
2. Checkpoints at each node
- Each node in the graph can persist and modify the shared state
- This allows consistent memory flow as the conversation progresses through different stages.

**Context Window** - The limit of STM
This is the immediate span of information (or tokens) the model can "see". LLMs have Context window limits - we must carefully optimize what gets included. 

**Token Management**
Principle: How to fit everything that matters into a limited context window — without losing reasoning quality.
|Technique | What It Does | When to Use|
|----------|--------------|------------|
|1. Prioritize & Truncate | Sort chunks by relevance, include top N | When you have too many memory chunks|
|2. Summarize | Condense older or verbose content | For long past chats or multiple documents|
|3. Stage Input | Inject memory in multiple turns (multi-step prompt) | For blueprints that work step-by-step|
|4. Drop Irrelevant | Filter out entire memory types if not needed | E.g., don’t include call reports if the task is numeric|


**Optimising the LLMs' Attention Mechanism**
Once you've selected the most relevant tokens to include in the context window, the next step is to guide the model's attention to what matters most.

The attention mechanism is the model's internal way of prioritizing information within the context window. It effectively asks:

*"Given all this information in the Context, which ones should I focus on to generate my response?"*

You can optimize what the model attends to by:
1. Injecting "Headers and Labels" 
  - Add structure to retrieved chunks (e.g., ## Last Deal Summary, **Client Preferences**) to signal meaning and draw focus.
2. Positoning: Place the most relevant content closest to the user query or prompt.
  - Score and rank chunks by relevance
  - Sort accordingly before injecting into the prompt
3. Instruction Framing: When the user’s request is broad or ambiguous, provide framing to guide the model's reasoning.Example:
  - Compare XYZ Ltd’s profitability to peers using EBITDA Margin and Net Profit Margin

### Concept - Feedback Loop 

A. In-Conversation Feedback Loop: Real-time adjustments during a single interaction:
  1. Memory Management: "Remember this" → promote to long-term memory
  2. Tone, Format, Detail Level
      "Can you be more concise?" → switch to summary mode
      "Give me more numbers" → increase data density in responses
  3. Procedural Feedback: Edit sequence of steps / logic 
      That’s not the right sequence → correct the steps used in a blueprint
      You should check peer metrics before suggesting financing 
In conversation feedback is mosly down to the capabilities of the LLM. 

B. Out-of-Conversation Feedback Loop: Learning that persists across sessions, for the same user or across users:
  1. User-Specific Preferences - Like tone, Customize format (e.g., tables vs. bullet points)
      via repeated user instruction 
  2. Global Memory Rules (applied across users or agents)
      Adjust procedural logic for commonly corrected flows (e.g., pitch deck order)
  
Out-of-conversation feedback loop implementation strategies:
1. Prompt Editing: Templated prompts with injected feedback-based modifiers, like:  
    preferred_structure = "summary → table → interpretation"
2. Edit the Graph-based Blueprints: Define the agent’s task flow (e.g., in LangGraph)
   Enable deeper behavioral change by structurally adapting reasoning steps — such as reordering tools or inserting logic — 
   Higher risk but allows true procedural memory evolution

#### MVP-1 Surface Area 

1. Short Term memory: Messages state (langgraph) 
2. Long term memory: InMemory store (langgraph). 
  - Namespaces: `client`
        client: [client name, ticker(s), {peers: dict of name, ticker}, {saved_analysis: analysisname, exec_date and time, Output: (link)}

### 2. Frameworks

#### Concept 

Agents will own and execute **Frameworks**. 

A framework is a high-level intent-driven workflow or analysis strategy. 

For example: 
- Peer Comparison
- Debt Analysis, Financing Opportunity
- Composed of multiple Tasks (see below)
- Owned by a top-level Agent (like RM Agent)

Estimate a total of ~100 frameworks for a typical CIB. 

#### CIB Framework Universe Estimate

| Domain                        | Example Frameworks                                                       | Estimated # Frameworks |
|-------------------------------|---------------------------------------------------------------------------|-------------------------|
| **Client Deep Dives**         | Peer comparison, strategic focus analysis, financial health check        | 10                      |
| **Opportunity Identification**| Financing needs detector, M&A readiness scoring, liquidity stress mapping| 20                      |
| **Product Matching**          | Hedging suitability, leasing vs buying analyzer, receivables financing fit| 15                      |
| **Risk Management**           | Leverage stress test, covenant breach early warning, counterparty risk    | 15                      |
| **Portfolio and Team Management** | RM portfolio health tracker, cross-sell mapping, wallet share analyzer | 10                      |
| **Macroeconomic Linkages**    | Sensitivity to rates, commodity exposure analyzer, geopolitical trigger detection | 10              |
| **Execution Readiness**       | Term sheet fit check, pricing range estimator, syndicate strategy helper | 10                      |
| **Post-Deal Monitoring**      | Covenant compliance tracker, margin erosion watchlist, facility utilization analyzer | 10             |
| **TOTAL** | All frameworks | **100** |


#### MVP-1 Surface Area 

3 frameworks. 

|Sr.| Framework ID             | Task Name                          | Owned by Agent                |
|--| ------------------------- | ---------------------------------- | ----------------------------- |
|1.| peer_comparison           | Peer Comparison                    | RM Agent                      |
|2.| debt_profile_analysis     | Debt Profile Analysis              | RM Agent                      |
|3.| financing_need_assessment | Financing Needs Assessment         | RM Agent                      |

#### Code Construct 

##### 1. Peer Comparison 

```json
{
  "framework_id": "peer_comparison",
  "name": "Peer Comparison",
  "owned_by": "RM Agent",
  "intent_triggers": ["compare with peers", "how are we doing vs competitors"],
  "tasks": [
    "revenue_comparison",
    "cost_structure_comparison",
    "profitability_comparison",
    "leverage_comparison",
    "peer_scoring_summary"
  ],
  "data_required": [
    "external/ar/company/{ticker}",
    "internal/c360/customer/{cust_id}",
    "internal/insights/industry/{industry_id}"
  ],
  "fallback_policy": {
    "min_peer_count": 3,
    "on_missing_data": "skip_task"
  }
}
```
##### 2. Debt Profile Analysis 

```json
{
  "framework_id": "debt_profile_analysis",
  "name": "Debt Profile Analysis",
  "owned_by": "RM Agent",
  "intent_triggers": [
    "analyze debt structure",
    "debt profile",
    "how leveraged is the company",
    "maturity wall",
    "debt service risk"
  ],
  "tasks": [
    "debt_maturity_schedule",
    "leverage_analysis",
    "debt_service_coverage",
    "refinancing_risk"
  ],
  "data_required": [
    "external/ar/company/{ticker}",
    "internal/c360/customer/{cust_id}",
    "internal/insights/customer/{cust_id}"
  ],
  "fallback_policy": {
    "min_debt_fields": 2,
    "on_missing_data": "warn_and_continue"
  }
}

```
Note: Debt schedules may be partially extractable from AR. Simulated debt tables (if not modeled in MVP-1) will limit richness of this analysis.

##### 3.Financing Need Assessment 

```json 
{
  "framework_id": "financing_need_assessment",
  "name": "Financing Needs Assessment",
  "owned_by": "RM Agent",
  "intent_triggers": [
    "does this company need funding",
    "assess financing needs",
    "future funding requirement",
    "cash gap",
    "liquidity need"
  ],
  "tasks": [
    "cash_flow_gap_analysis",
    "capex_vs_funding_match",
    "short_term_liquidity_check",
    "historical_financing_pattern"
  ],
  "data_required": [
    "external/ar/company/{ticker}",
    "internal/c360/customer/{cust_id}",
    "internal/insights/customer/{cust_id}"
  ],
  "fallback_policy": {
    "min_years_data": 2,
    "on_missing_data": "explain_limitation"
  }
}
```
Note: If cashflow simulation (e.g. internal/treasury/cashflow) isn’t part of MVP-1, the framework may rely heavily on narrative extraction from AR and inferred insights from internal/insights/customer.

### 3. Tasks

#### Concept 
A Framework has one or more **Tasks**. A task is a specific analytical unit inside a framework
- Represents one check, comparison, or metric evaluation
- E.g. Revenue Comparison, Cost Structure Comparison, Margin Benchmarking
- Is reusable across frameworks
- May have task-level metadata (e.g. scoring thresholds)

#### MVP-1 Surface Area 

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

#### Code Construct 

```revenue_comparison``` Example

```python
{
  from typing import List, Optional, Dict
  class Task:
    def __init__(
        self,
        task_id: str,
        name: str,
        description: str,
        input_types: List[str],
        entity_scope: List[str],
        preferred_outputs: List[str],
        scoring_threshold: Optional[float] = None,
        blueprint_candidates: Optional[List[str]] = None,
        fallback_guidance: Optional[str] = None
    ):
        self.task_id = task_id
        self.name = name
        self.description = description
        self.input_types = input_types              # e.g. ["internal/c360", "external/ar"]
        self.entity_scope = entity_scope            # e.g. ["customer", "peers"]
        self.preferred_outputs = preferred_outputs  # e.g. ["insight", "chart"]
        self.scoring_threshold = scoring_threshold
        self.blueprint_candidates = blueprint_candidates or []
        self.fallback_guidance = fallback_guidance
}
```

### 4. Blueprints 

#### Concept 
A Task may have one or more Blueprints. Blueprint is the execution logic for a task. 
- Blueprint defines the Input->Processing->Output
- Execution steps (with details)
- There can be multiple blueprints for a given Task (e.g. by Industry or even by user)
- Blueprints are pluggable, versioned, testable

#### MVP-1 Surface Area 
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

#### Code Construct 

```rev_compare_saas_v1``` Example

```python
{

  from typing import List, Dict, Union, Optional

class Blueprint:
    def __init__(
        self,
        blueprint_id: str,
        task_id: str,
        industry_scope: Optional[List[str]],
        input_schema: List[str],
        processing_pipeline: List[Dict[str, Union[str, Dict]]],
        output_schema: List[str],
        execution_mode: str,  # e.g. "LLM", "Python", "Hybrid", "Rule"
        confidence_threshold: Optional[float] = None,
        fallback_policy: Optional[Dict] = None,
        audit_tags: Optional[List[str]] = None
    ):
        self.blueprint_id = blueprint_id
        self.task_id = task_id
        self.industry_scope = industry_scope or []
        self.input_schema = input_schema
        self.processing_pipeline = processing_pipeline  # see below for example
        self.output_schema = output_schema
        self.execution_mode = execution_mode
        self.confidence_threshold = confidence_threshold
        self.fallback_policy = fallback_policy
        self.audit_tags = audit_tags or []

}

```

Procedural example for Blueprint: 

```json
{
  "blueprint_id": "rev_compare_saas_v1",
  "task_id": "revenue_comparison",
  "industry": "SaaS",
  "input_schema": ["ar_documents", "c360_data", "peer_group"],
  
  "processing_pipeline": [
    {
      "step": "extract_revenue_metrics",
      "type": "function",
      "function_ref": "revenue_utils.extract_growth_metrics",
      "input_keys": ["ar_documents"],
      "output_keys": ["revenue_growth_table"]
    },
    {
      "step": "generate_insight",
      "type": "llm",
      "model": "claude-v3",
      "prompt_template": "peer_revenue_comparison_v1.txt",
      "input_keys": ["revenue_growth_table", "peer_group", "customer_name"],
      "output_keys": ["insight_text"]
    }
  ],
  
  "output_schema": ["insight_text", "chart_data"],
  "confidence_threshold": 0.8,
  "fallback_policy": {
    "min_peers_required": 3,
    "on_peer_data_missing": "skip_and_flag",
    "on_low_confidence": "warn"
  }
}
```



### 6. Namespaces 

#### Concept 

Data will live in Namespaces. Think of it like folder - e.g. `/internal/customer`

Data namespaces are structured labels that define logical boundariesfor different types of data used by agents, tasks, and blueprints. They serve the following purposes:

**Purpose of namespaces** 

1. Logical Organization: Cleanly group data by context (e.g., customer, product, industry)
2. Access Control & Governance: Enforce who can access what using namespace boundaries
3. Memory Scoping & Retrieval: Allow agents to query and write memory within bounded contexts
E.g., get_all_insights(customer_id) → hits only one subtree
4. Lifecycle & Retention: Namespaces allow differentiated expiry, versioning, and audit policies. Example: Chat logs (user/sessions/...) may have shorter TTLs than strategic insights
5. Observability & Logging: Events can be tagged by namespace, enabling:Audit trails, Usage analytics and Error tracing per domain

**Namespace vs. Physical Storage** 
Namespaces are logical addresses used to organize and control access to data, while storage refers to the physical layout of the data (e.g., tables, files).
The namespace guides how and where data is accessed, not where it's physically stored.

C360 data for all customers may live in a single table, but each row is accessed via a namespace like internal/customer/{cust_id}/c360. For example: 

`get("internal/customer/1234/c360")` translates to: 

`SELECT * FROM c360_table WHERE cust_id = '1234'`


**Design** 
- Level 1: 2 `internal/` and `external/`
  - `internal/` and `external/` namespaces are kept separate due to separate authorization rules 
  - If `internal/` and `external/` data is combined to generate insights, the combined results will be stored in the `internal/` namespace

- Level 2: Anchor on primary subject of reasoning 
  - Possible values - `customer`, `product`, `industry`, `macro`, `thematic` (strategy), `user`, `insights` (since insights can cut across multiple entities)
  - Keep insight types as leaf nodes under that subject
- Group by context of use – e.g., customer-facing, product-facing, etc.
- Predictable structure enables scalable retrieval and agent reasoning


**Data Governance via namespaces**
Namespaces are strongly linked to [Long Term Memory](#long-term-memory) design. 

Blueprints will need Data as input in order to process and generate an output. Data dependency is a shared responsibility between Task and BLueprint. The data dependency is defined in the Task first:     

a) Tasks declare the data requirements — so the system can validate, orchestrate, and explain before execution    
b) e.g Tasks say:
    - "To do revenue comparison, I need ARs + C360"   
c) Blueprints say: 
    - "For this particular run, I need these particular ARs and C360 rows" 
    - "Given these ARs and C360, here’s the prompt/model logic to run"    
d) Task responsibility (declarative)  
  - Says: “I need Annual Reports for the
        customer and peers”
  - At most, it will specify:   
    - Data type (e.g. ARs, C360, transactions)   
    - Entities (customer, peer group)   
    - Optional filters (e.g. last 2 years)  
  - Task will not specify:   
    - Exact companies (Broadcom, Micron)   
    - Exact years (2024, 2025)

e) Declarative Example for Task "revenue comparison"   
```json
{
  "task_id": "revenue_comparison",
  "required_data": [
    "internal/c360/customer/{id}",
    "external/ar/company/{id}",
    "external/ar/company/{peer_ids}"
  ]
}
```
f) Blueprint responsibility (procedural)
  Given:Customer ID (e.g. ABC), Peer group metadata determine:
  - Peer list (via metadata lookup)
  - Resolves available ARs
  - Picks best ones based on: Recency Completeness, Licensing
  - May even fallback or skip peers based on policy (e.g. Peer X's AR exists, but RM A cannot use it, OR Task requires summarization that the content license does not permit)



#### MVP-1 Surface Area 

11 namespaces. 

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

#### Code Construct 

```python
class Namespace:
    def __init__(self, path: str, owner_agent: str, license_terms: dict, display_rules: dict):
        self.path = path  # e.g. internal/insights/customer/ABC
        self.owner_agent = owner_agent
        self.license_terms = license_terms
        self.display_rules = display_rules

    def is_accessible(self, role: str) -> bool:
        ...
```


### 7. Router [NOT NEEDED]

Maxit will have a **Task Router** that will translate a user question on a sequence of Tasks to be executed 

The Task Router is a system component that selects the right Tasks and Blueprints to execute based on:

- User input (intent)   
- Agent type   
- Available data   
- Access policies
- User preferences or metadata (e.g., industry)

Responsibility of the Task Router
|Step	| What it Determines|
|-----|-------------------|
|1.|Framework Selection	Based on user intent, agent type, and context (e.g. "This looks like Peer Comparison + Debt Analysis")|
|2.|Task Selection	Based on available data, policy, and Framework definition|
|3.|Blueprint Selection	Based on task + user profile (e.g. industry, preferred model)|

### 8. Shared Services Layer (Utilities)

Logic that is stateless, reusable, and agent-agnostic

Designed to support resolution, retrieval, policy evaluation, and orchestration
1. customer_resolver.resolve
2. get_peers 
3. get_namespace 
4. evaluate_policy 
5. Save / load blueprints    
6. Store user feedback   
7. Maintain chat sessions    
8. Search for text in previous chat sessions   
9. Find all blueprints for a given intent (available to user)    

**To do. This needs to be structured as classes/methods or modules/functions, or microservce/action.** 


### 10. Maxit Reasoning Framework (MRF) 
*Generic flow of the bot's response to a user question*

**Illustration**: _What are the key risks facing Broadcom?_

Reasoning framework triggers when the user asks a question. 

**Reasoning framework features**

0. Identifies user persona - based on user_id and a lookup table of roles. Loads the right agent based on user persona 
1. Caters to single shot answers "Who is the CFO of Micron" as well as multi step framework (like debt profile analysis) 
2. Has "reasoning checkpoints" - A planned pause in the logic flow to evaluate a critical decision — often involving multiple factors or validators. May involve a human or may be automated (e.g Framework Selection)
3. Has "Circuit Breakers" - A reactive interruption that kicks in when something goes wrong or confidence is too low — to prevent automated action. Has to invovle human (e.g. "No data to evaluate framework) 
4. Based on confidence level reasoning checkpoints are just 'letting you know' (“Looking at your query, I matched ‘Broadcom’ to the customer profile CUST_123 with ticker AVGO.”) Or 'i need to confirm' (Just to confirm — you’re referring to Broadcom Inc (Ticker: AVGO), correct?” [Yes ✅] [No ❌ — Change Entity]) 

**Steps in the reasoning framework**

0. user_id -> persona. load the right agent 
1. User enters a query. 
2. First it triggers a 'Query Type Classifier' 
3. This determines if the query is 'factual' meaning single shot lookup and answer or 'analytical' which needs a multi step workflow 

|Input(s)| Output(s)| Action Taken|
|--------|---------|--------------|
|`user_query`|{query_type: ["factual", "analytical"], confidence_score}| If 'factual RAG lookup or web search, if analytical then trigger the multi-step workflow|


Multi_step Workflow for Analytical Queries:

|Sr.| Step / Condition | Input(s)| Output(s)| Notes / GAP |Logical Stage|
|---|---------------|---------|----------|-------------|-------------|
|1. |Extract entity name(s)|user_query|[entity_name1, entity_name2...]|Mutiple entities possible|Planning|
|2. |Match entity name to customer ID/ticker|[entity_name1, entity_name2..]|[{entity_name1,customer_id, ticker, confidence}, {entity_name2...}]| Need complex json for multiple IDs|Planning|
|2a.| Confirm entity names with user |[{entity_name1,customer_id, ticker, confidence}, {entity_name2...}]|(if conf High) 'letting you know'; (If conf low) 'i need to confirm' ||Reasoning Checkpoint|
|3.| Extract intent from user query|{intent_1,confidence, priority},{intent_2,...} | Extract intent(s)| |Planning|
|4. | Match user intent to existing framework| [{framework_id, matched_intent, confidence}, ...]| Output known framework (and taskIDs for 'canonical' tasks) |Not mutually exclusive with Step 5 |Planning|
|4a.| Confirm framework and task match |Known framework (and taskIDs for 'canonical' tasks)|(if conf High) 'letting you know'; (If conf low) 'i need to confirm' ||Reasoning Checkpoint|
|5. | Develop framework 'on the fly' | [intent_1, intent_2,...]| [{Task_#, Task_name, Task_description}, {Task_#,...}] | Not mutually exclusive with Step 4. Use reasoning model|Planning|
|6. | Match 'on the fly' OR 'novel' tasks to existing tasklist|[{Task_#, Task_name, Task_description}, {Task_#,...}] | [{input_task_name, matched_task_id, confidence}, ... ] | Ask for user validation esp. when confidence is low|Planning| 
|7.| Consolidate Final Task List (canonical + novel tasks)|[matched_tasks] from Step 4–6|[{input_task_name, matched_task_id, task_name, source, confidence, needs_user_confirm}, {..}]|Match tasks from step 4,6 and conslidate into 1. May contain novel tasks with no task_ID|Planning|
|7a.| Confirm final consolidated task list |[{input_task_name, matched_task_id, task_name, source, confidence, needs_user_confirm}, {..}]|(if conf High) 'letting you know'; (If conf low) 'i need to confirm' ||Reasoning Checkpoint|
|8.| Get relevant namespaces for matched tasks | [{Task_#, Task_name, matched_task_ID}, {Task_#,...}] | [{namespace_1, namespace_2, ...}]|Use `task_registry[task_id].required_namespaces`|Planning|
|9. | Determine relevant namespaces for un-matched tasks | [{Task_#, Task_name, matching_task_ID=NULL}, {Task_#,...}] | [{namespace_1, namespace_2, ...}]|May require LLM: e.g. "peer revenue" → AR + C360|Planning|
|10.| Consolidate final namespace list|[namespaces] from Step 4–6|[unique clean namespace list]|De-duplicated cleaned out|Planning|
|10a.| Confirm final consolidated task list |[unique clean namespace list]| 'i need to confirm' ||Reasoning Checkpoint|
|11.| List available data in all namespaces| ["namespace_1", "namespace_2"....]|[{namespace_1, type_1, entity_ref_1, metadata_1, available_fields_1, confidence_1}, {namespace_2,,,}]|Example:external/ar/company/AVGO, annual_report, AVGO, {year: 2024}, [MD&A, Financials], 0.92|Readiness_Check|
|12.| Evaluate the access policy (high level) | (namespace, user_id, action) | (access_allowed (Y/N), quote_allowed (y/n), summary_allowed (y/n), share_outside_allowed (y/n), display_redact_required (y/n), show_mode(full, summary only, redacted))|This is a high level eval. Needs expansion to support teams, geographies, custom rules|Readiness_Check|
|12a.|  Sufficient data may not be available to execute query|[access policy from previous step]| If required input data is either missing OR not usable due to policy|This is high level warning for now|Reasoning Checkpoint|
|13.| Get active blueprints for canonical tasks|[task_id_1, task_id_2, ...]|[ {task_id, blueprint_id, input_schema, ...} ]|Simple lookup based on task registry| Readiness_Check|
|14.| 	Propose blueprint for novel tasks | [ {task_name, available_data} ] | [ {blueprint_id, task_name, input_schema, processing_pipeline, output_schema, confidence } ] |Data is not evaluated yet — this is declarative| Readiness_Check|
|15.|Generate consolidated blueprint plan|Blueprints from Step 13 (canonical) + Step 14 (novel)|[ {task_name, task_id?, blueprint_id, input_schema, pipeline, is_canonical, confidence? }, ... ]|Merges all candidate blueprints for execution|Readiness_Check|
|16| List available data for blueprint inputs | [blueprint(s).input_schema namespaces] | [ {namespace, available_fields, confidence, source_id} ] | Blueprint-specific version of Step 11 | Readiness_Check |
|17| Evaluate access policy per blueprint input | (namespace, user_id, action_type) | {access_allowed, quote_allowed, summary_allowed, display_mode} | More granular version of Step 12 | Readiness_Check |
|18.| Blueprint Router & Circuit Breaker | Consolidated blueprint plan (Step 15), available data (Step 11), access policy (Step 12)|[ {task_name, blueprint_id, selected: true/false, reason_if_skipped, inputs_used, confidence, suggestion }, ... ] |Core routing logic to match blueprints. If not blueprint is runnable, triggers circuit breaker| Execution_Preparation|Execution_Preparation|

For each task:
Check all associated blueprints
Evaluate:
Are required inputs available?
Are inputs allowed under policy?
Does the blueprint allow fallback?
If any blueprint passes → selected = true
If no blueprint passes → circuit_breaker: true, task marked skipped

| Run blueprint                          | `blueprint_runner`       | Blueprint ID, input data                     | Insight output, confidence score            | Includes fallback logic                   |
| Fill LLM prompt                        | `prompt_filler`          | Template ID, variables                       | Prompt string                               | Used inside blueprint                     |
| Generate LLM response                  | `prompt_filler`          | Prompt, model                                | LLM output                                  | LLM-based blueprint output step           |
| Trigger action                         | `action_dispatcher`      | Action type, payload                         | Acknowledgment, status                      | e.g. Save, Notify, Email                  |
| Log action outcome                     | `action_dispatcher`      | Action ID, result                            | Log entry                                   |                                             |
| Record user feedback                   | `feedback_logger`        | Task ID, rating                              | Feedback log                                | Optional but useful                       |
| Summarize feedback                     | `feedback_logger`        | Agent ID                                     | Feedback summary                            |                                             |

**Visual Representation of the Framework**

```mermaid
flowchart TD
    A[User Query] --> B{Query Type Classifier}
    B -->|Factual| C[RAG Lookup / Web Search]
    B -->|Analytical| D[Extract Entity Names]
    
    subgraph User Intent & Planning
        D --> E[Match Entities]
        E --> F[Extract Intent]
        F --> G{Match Framework?}
        G -->|Yes| H[Match Tasks]
        G -->|No| I[Develop Framework 'On the Fly']
        I --> J[Match Tasks]
        H --> K[Final Task List]
        J --> K
    end

    K --> L[Determine Namespace]
    
    subgraph Access & Readiness
        L --> M[List Available Data]
        M --> N[Evaluate Access Policy]
    end

    subgraph Execution Routing
        N --> O[Blueprint Router & Circuit Breaker]
    end
```





## 12. Security: Authentication, Authorization, Policy Enforcement, and Auditing

- Authentication: Who is the user?
  - Uses enterprise identity provider (e.g., Azure AD, Okta)
  - Maps user to RM/Manager/Advisor roles
- Authorization: What can the user access or do?
  - Data-level access control (internal vs. external, document-level)
  - Task/blueprint-level restrictions (e.g., some users can’t run peer comparison)
  - Enforced through namespace tagging and policy engine
  - Audit Logging: Every data access and action is logged for traceability
  - Circuit Breakers: Triggered when security or licensing violations are detected

**How It Connects with Other Constructs**
|Maxit Construct | Security Touchpoint |
|----------------|---------------------|
|Namespaces | Carry access metadata (internal, licensed, redacted)|
|Router | Uses authorization rules to route/skip tasks|
|Blueprints | Must conform to access restrictions (e.g., quote_allowed)|
|Actions | Limited by role (e.g., only RM can "Save as Opportunity")|
|Memory | Stores only what’s permitted, by user/data policy|

## 13. Outcome Validation, User Feedback and Continuous Improvement
Ensure that AI-generated outputs are verifiable, auditable, and continually improved.

Includes:
- Evidence Links: Show source documents / fields for every insight (e.g., “Revenue growth from AR 2023, pg 9”)
- Traceable Reasoning: Display blueprint, task, and data used to generate an output
- Confidence Scores: Indicate how sure the system is (with user-friendly language, e.g., “Likely”, “Suggests”, “Strong Signal”)
- Feedback Loop:
  - User thumbs-up/down or comments on outputs
  - Stored for model tuning or manual review
  - Comparative Options (future): “Would you like to see this analyzed another way?”
- Audit Trail: Who saw what, when, and acted on what

Ties to other constructs: 

|Construct | Validation Link|
|----------|----------------|
|Blueprints | Include confidence thresholds, input lineage|
|Router | Logs skipped or uncertain outputs|
|Memory | Stores user feedback for long-term learning|
|Actions | Tag insights before saving as opportunity|
|Security | Ensures validation doesn’t expose restricted sources|

