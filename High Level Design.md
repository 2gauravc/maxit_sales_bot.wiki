## Design of Maxit 

Maxit design has the following high level concepts. 

### 1. Agents 

Maxit will be exposed to the user in the form of **Agents**. An Agent will represent a role - e.g. RM. 
  a) Maxit will have 3 Agents to begin with - RM Agent, Team Lead Agent, and Product Advisor Agent

In the future Maxit can have a Multi Agent System (MAS) with an agent hierarchy. The Sub agents can be: 

a) Domain Based - Client, Industry, Relationship OR 
b) Function based - e.g Annual Report Processing Agent. 

For the near future the sub-agents (domain or functional) will just be internal execution helpers — no need to elevate them as "core concepts".


### 2. Frameworks
Agents will own and execute **Frameworks**. A framework is a high-level intent-driven workflow or analysis strategy
- User-facing, intent-mapped
- E.g. Peer Comparison, Debt Analysis, Financing Opportunity
- Composed of multiple Tasks (see below)
- Owned by a top-level Agent (like RM Agent)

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

### 7. Router 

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

### 8. Shared Services Layer 

Logic that is stateless, reusable, and agent-agnostic
Designed to support resolution, retrieval, policy evaluation, and orchestration

1. customer_resolver.resolve
2. get_peers 
3. get_namespace 
4. evaluate_policy 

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


### 10. Platform Capabilities (generic) 

Examples: 

1.Save / load blueprints 
2.Store user feedback 
3.Maintain chat sessions 
4.Search for text in previous chat sessions
5.Find all blueprints for a given intent (available to user) 
