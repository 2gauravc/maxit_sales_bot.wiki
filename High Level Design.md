## Business Scope 

This will vary per MVP. 

For MVP-1 -> Refer [['MVP-1 Surface Area.md')]]

## Capability Scope - Design of Maxit 

Maxit design has the following high level concepts. 

### 1. Agents 

#### Concept 

In Maxit, an **Agent**  is a **LangGraph-based planner** that interprets user queries, manages memory, and delegates tasks. 

The **Agent** may invoke other **Sub-Agents** (also **LangGraph-based planners**). 

Maxit will eventually evolve into a Multi Agent System (MAS) - like the picture below. 
<img src="images/agentic_layers.jpeg" alt="Image Description" width="400" height="200">

The 'Planner' (or 'Agent') layer will be role based - e.g. `RM-Agent`. 

The 'Sub-Agents' layers isn't frozen as yet - it can be configured as multiple tiers based on: 
a) Domain - Client, Industry, Relationship, Macroeconomy OR 
b) Function - e.g Annual Report Processing Agent. 
c) Analytical workflows like 'peer_comparison' or 'financing_needs_detector'.

#### MVP-1 Surface Area 

a) Maxit will have 1 'Agent' to begin with - the `RM Agent`
b) Analytical workflows like 'peer_comparison' will be 'Sub-agents'. Refer [Frameworks](#2-frameworks) for more on these analytical workflows

Both 'Agent' and 'Sub_agent' will be implemented using LangGraph. 

#### Code Construct 

See [this notebook](https://github.com/2gauravc/maxit_sales_bot/blob/main/notebooks/lang-subgraph.ipynb)

References: 
- [LangGraph sub agents](https://www.youtube.com/watch?v=Z8l7C031xkM) for more


### 2. Frameworks

#### Concept 
Agents will own and execute **Frameworks**. A framework is a high-level intent-driven workflow or analysis strategy. 

For example: 
- Peer Comparison
- Debt Analysis, Financing Opportunity
- Composed of multiple Tasks (see below)
- Owned by a top-level Agent (like RM Agent)

#### MVP-1 Surface Area 

3 frameworks. 

|Sr.| Framework ID             | Task Name                          | Owned by Agent                |
|--| ------------------------- | ---------------------------------- | ----------------------------- |
|1.| peer_comparison           | Peer Comparison                    | RM Agent                      |
|2.| debt_profile_analysis     | Debt Profile Analysis              | RM Agent                      |
|3.| financing_need_assessment | Financing Needs Assessment         | RM Agent                      |

#### Code Construct 


### 3. Tasks

A Framework has one or more **Tasks**. A task is a specific analytical unit inside a framework
- Represents one check, comparison, or metric evaluation
- E.g. Revenue Comparison, Cost Structure Comparison, Margin Benchmarking
- Is reusable across frameworks
- May have task-level metadata (e.g. scoring thresholds)

### 4. Blueprints 
4. A Task may have one or more **Blueprints**. Blueprint is the execution logic for a task. 
- Blueprint defines the Input->Processing->Output
- Execution steps (with details)
- There can be multiple blueprints for a given Task (e.g. by Industry or even by user)
- Blueprints are pluggable, versioned, testable
For Example: 
```plaintext
RM Agent 
    ↳ Framework: "Peer Comparison"
        ↳ Task: "Revenue Comparison"
              ↳ Blueprint: "rev_compare_saas_v1"
              ↳ Blueprint: "rev_compare_mfg_v2"
        ↳ Task: "Cost Structure Comparison"
              ↳ Blueprint: "costs_mfg_v1"

    ↳ Framework: "Debt Profile Analysis"
        ↳ Task: "Leverage Check"
              ↳ Blueprint: "debt_to_ebitda_check_v1"
              ↳ Blueprint: "debt_to_equity_check_v1"
        ↳ Task: "Maturity Risk"
              ↳ Blueprint: "bond_maturity_analysis_v1"
```

### 5. Data  
Blueprints will need **Data** as input in order to process and generate an output. The data dependency is defined in the Task first:     
a) Tasks declare the data requirements — so the system can validate, orchestrate, and explain before execution    
b) e.g Tasks say: “To do revenue comparison, I need ARs + C360”.   
c) Blueprints say: “Given these ARs and C360, here’s the prompt/model logic to run”    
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

a) Data will live in **Namespaces** 

Data namespaces are structured labels that define the logical boundaries, access rules, and retrieval scope for different types of data used by agents, tasks, and blueprints.

Each namespace is:
-Associated with a domain-specialist agent
-Agents can have:
  -Read access to other domains
  -Write/update authority for their own namespace(s)

- Top-Level Namespace: by Source (external/internal)

Examples of namespaces:
| Namespace	| Description |
|-----------|-------------|
|external/ar|	Public annual reports|
|external/news|	Curated or scraped news articles|
|internal/c360|	Internal structured customer data|
|internal/txn |	Transaction data (e.g., payments, usage, trade data)|
|internal/insights|	Generated insights and blueprints outcomes|
|internal/insights/customer/<cust-id>|Insights generated for a given customer|
|internal/insights/industry/<industry-id>|Insights generated for a given industry|
|internal/users/<rm-id>	| Shared workspace or saved insights for a specific RM. RMs scratchpad|

Notes: 
- internal/ and external/ namespaces are kept separate due to separate authorization rules 
- If internal/ and external/ data is combined to generate insights, the combined results will be stored in the internal/ namespace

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

### 9 . Actions 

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

### 10. Maxit Reasoning Framework (MRF) 
*Generic flow of the bot's response to a user question*

**Illustration**: _What are the key risks facing Broadcom?_

Reasoning framework triggers when the user asks a question. 

**Reasoning framework features**

1. Caters to single shot answers "Who is the CFO of Micron" as well as multi step framework (like debt profile analysis) 
2. Has "reasoning checkpoints" - A planned pause in the logic flow to evaluate a critical decision — often involving multiple factors or validators. May involve a human or may be automated (e.g Framework Selection)
3. Has "Circuit Breakers" - A reactive interruption that kicks in when something goes wrong or confidence is too low — to prevent automated action. Has to invovle human (e.g. "No data to evaluate framework) 
4. Based on confidence level reasoning checkpoints are just 'letting you know' (“Looking at your query, I matched ‘Broadcom’ to the customer profile CUST_123 with ticker AVGO.”) Or 'i need to confirm' (Just to confirm — you’re referring to Broadcom Inc (Ticker: AVGO), correct?” [Yes ✅] [No ❌ — Change Entity]) 

**Steps in the reasoning framework**

1. It starts with a user query. 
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


## 11. Memory 

### Long Term Memory 

**Use Cases**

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
6. User (User Context Agent or its sub-agent)
7. Industry (Industry Agent or its sub-agent)
8. Macroeconomic (Macroeconomic Agent or its sub-Agent)

**Types** 

1. Episodic - decide persistence window 
2. Semantic - Domain knowledge (including compliance requirements)
3. Procedural - Fluidity vs. structure 

### Short Term Memory

STM will need to cater to:  

1. Step being done right now 
    E.g. for Blueprint `rev_compare_semis_v1` it will need to load revenue of entity and peers 
    For one shot query like "Who is the CFO of Micron?" the relevant chunks from below to be loaded: 
      - LTM : Client -> Semantic > Key people 
      - AR 
2. Conversation so far (summary) 
3. Has something relevant been discussed / done before 


**Context Window**
Retrieval System for one shot query. 

```text
[User Query]
→ "What was XYZ Ltd’s EBITDA margin in FY23?"

     ↓

[Reasoning Framework: one-shot]
→ Detected as a factual, numeric lookup. No blueprint needed.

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

**Attention Mechanism**

The attention mechanism is the internal prioritization system of the LLM.
It tells the model:
"Out of all these tokens in the context window…
which ones matter more for generating the next word?"

How is it done: 
1. Injecting "Headers and Labels" - After the chunk is retrieved 
2. Positoning: Position the most relevant information as close as possible to the user query or task prompt to ensure the LLM focuses on it during reasoning.
  - This is done by a.) Score or tag relevance of each chunk b). Sort by score 
3. Explicit Instruction - When the task is ambiguous, need to standardize response or offer interpretation (not just re-statement) 
  e.g. Please compare **XYZ Ltd’s profitability** to that of its peers based on:
- EBITDA Margin
- Net Profit Margin

4. Formatting - Like adding bullet points, section headings, callout / labels, spacing / separators

**Token Management**

Princple: How to fit everything that matters into a limited context window — without losing reasoning quality.

|Technique | What It Does | When to Use|
|----------|--------------|------------|
|1. Prioritize & Truncate | Sort chunks by relevance, include top N | When you have too many memory chunks|
|2. Summarize | Condense older or verbose content | For long past chats or multiple documents|
|3. Stage Input | Inject memory in multiple turns (multi-step prompt) | For blueprints that work step-by-step|
|4. Drop Irrelevant | Filter out entire memory types if not needed | E.g., don’t include call reports if task is numeric|

### Other aspects of  Memory

Principle: How memory evolves over time 

1. Retrieval System: Bring up right memories at the right time 
    - Namespace-based lookup (structured)
    - Chunk scoring + sorting (STM relevance) 
    - Blueprint-aware retrieval
    - Key based filtering (e.g. ClientID)
2. Memory Consolidation: What to remember long term
    - What to transfer from Episodic to Semantic or Procedural memory 
    - Importance based - Evaluate significance of new information 
    - Frequency based consolidation
    - Explicit consolidation  - User says "remember this"
    - Needs a "memory consolidation buffer" — intermediate memory where candidate knowledge is logged before promotion to semantic/procedural memory
3. Memory Consolidation; What to forget?
    - Time based decay
    - Drop low value chat sessions " logged in but didn't do much"
    - Have TTL with each blueprint (expires after that) 
4. Integrate memory with agent reasoning 
    - Context Preparation: Incorporate relevant memories into context window 
    - In-process retrieval: Pull additional memories during reasoning process
    - Post reponse consolidation: Indentify new information for storage based on user interaction 
      - Was a new insight surfaced. 
      - tagging of the chat (client, blueprint etc.)


### Feedback Loop 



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

## 14. Tools 

Usage of tools in Maxit is different from the typical orchestrator agent. 

- Typical Orchestrator Agent uses tools (RAG, web search, calculators) to directly answer user prompts in a flat, reactive way — it’s both planner and executor
- Maxit Orchestrator Agent uses tools mainly for one-off lookups; for analytical queries, it delegates to frameworks and blueprints that own the reasoning and tool invocation
- This separation ensures Maxit can scale structured reasoning without bloating the Orchestrator with complex execution logic.
Executable functions Maxit can invoke during task execution, reasoning, or interaction

### 🔧 Maxit Tool Categories

| Category                 | Purpose                                                                      | Example Tools                                                                 |
|--------------------------|------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| **Data Tools**           | Retrieve, parse, and structure raw information from internal or external sources | `fetch_data()`, `extract_sections()`, `convert_to_schema()`                    |
| **Execution Tools**      | Generate, execute, or reason using models and logic flows                   | `run_blueprint()`, `fill_prompt()`, `generate_from_model()`, `invoke_task()`   |
| **Policy & Governance Tools** | Enforce internal rules, access control, licensing, and compliance         | `evaluate_policy()`, `check_license_rules()`, `enforce_namespace_scope()`      |
| **Shared Service Tools** | Lookups and utilities that span namespaces or entities                      | `resolve_customer()`, `get_peers()`, `get_ownership_tree()`                    |
| **Action Tools**         | Trigger downstream effects or user-facing results                           | `trigger_action()`, `log_action_outcome()`, `start_teams_chat()`, `save_to_intelligence()` |
| **Monitoring & Validation Tools** | Log outputs, evaluate quality, and enable feedback loops                 | `log_output_score()`, `send_to_opik()`, `track_eval_metric()`                  |
| **Memory Tools**         | Access long-term memory or recall relevant past context                     | `get_memory_snapshot()`, `recall_related_deals()`, `retrieve_call_reports()`   |

They are modular, stateless, and shared across agents and services.
