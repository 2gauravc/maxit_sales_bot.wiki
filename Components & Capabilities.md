
## Key Components  

### Infrastructure Components 

|Component| Dev| Prod|Remarks|
|---------|----|---|---------|
|ChatUI|OpenwebUI|OpenWebUI|Cognito support (PROD) TBC|
|Orchestrator / Agent Host|LangGraph|LangGraph|State, Graph, Nodes, Edges, Chains as per MRF| 
|Vector Store|FAISS|OpenSearch|Needed only if using RAG / embeddings|
|Document Store|MongoDB Local|AWS DocumentDB|	For storing structured + unstructured documents like Client Intelligence LTM|
|Authentication|Local JWT + Postgres (or SQLite)|AWS Cognito |	Integration with OpenWebUI and downstream Lambda/Auth middleware. IAM provides fine-grained access control to APIs, resources, and data|
|Authorization| JWT + local RBAC |Cognito (Groups/Claims) → API Gateway Authorizer → Lambda middleware → Namespace & Task-level access |Role/Team/Namespace enforcement. IAM enforces fine-grained access to AWS APIs and services.|
|Session Management | JWTs with local expiry & refresh logic | Cognito-hosted UI or OpenWebUI integration; token storage in browser | Manages login state, token refresh, session timeout. Supports secure OAuth2/OIDC flows with access and refresh tokens. |
|Relational DB|Postgres - Local|RDS - Postgres|For persistent structured memory, user state, audit logs|
|File Store|Local|S3|	Raw files: AR PDFs, extracted templates, summary logs. Directory structure TBD|
|[LLM Provider](#llm-strategy-for-maxit)|Groq (Local)| Bedrock| See naunces below|
|Outcome Validation|Opik (Comet)| SageMaker Experiments (for tracking outputs, prompts, model versions), CloudWatch Logs (for storing and monitoring responses), and Amazon A2I (for optional human feedback)|TBC|


#### LLM Strategy for Maxit 

|Sr.|Use Case Category | Description | Maxit Context / Example|Model recommendation|
|---|------------------|-------------|------------------------|--------------------|
|1.| Orchestrator Agent | Understand user query, manage reasoning flow | LangGraph nodes: intent classification, framework pick|Claude Sonnet or OpenAI GPT-4 Turbo|
|2.| Task-Level Logic | Tasks that require reasoning, summarization, benchmarking, etc. | Peer Comparison, Debt Analysis, etc.|Claude Sonnet for most; fallback to Titan|
|3.| Model Evaluation | Score the LLM output quality using another LLM (e.g., for self-review) | Run evals, classify as high/low confidence|Smaller model (e.g., Titan Express) or Claude Haiku|
|4.| Prompt Template Filler | Inject input variables into structured prompts, with dynamic context | E.g., peer names, metrics, tone|Smaller model (if required)|
|5. |Fallback Generator | If template logic fails or is low-confidence, fall back to LLM rewrite | “If no chart → generate narrative summary”|Claude Haiku (fast, cheap)|
|6.| Post-Task Action Drafting | Generate an email or pitch based on task output | E.g., "Send summary to product advisor"|Claude Sonnet or GPT-4 Turbo|
|7.| Few-shot Self-Training | Use one LLM to create training data or fine-tune prompts/templates | Self-bootstrap custom task variants|Claude Sonnet or GPT-4 Turbo|
|8.| User Feedback Interpretation | Summarize or categorize textual feedback from user | Label as helpful, unclear, off-topic|Claude Haiku or Titan|

|Phase | Strategy|
|------|---------|
|Dev | Use Claude Sonnet or GPT-4 for fast iterations|
|MVP-1 | Use Sonnet for orchestration + key blueprints; Haiku for summaries|
|Prod Scale | Gradually introduce Titan / smaller models with benchmarking|

**Model Selector Class**

```python
class ModelSelector:
    """
    Selects appropriate LLM model for a given task or reasoning context.
    """

    def __init__(self):
        self.registry = {
            "orchestrator": "claude-sonnet",
            "task_reasoning_high": "claude-sonnet",
            "task_reasoning_light": "titan-express",
            "model_evaluation": "titan-express",
            "prompt_filling": None,  # Template engine
            "fallback_narrative": "claude-haiku",
            "action_drafting": "claude-sonnet",
            "self_training": "claude-sonnet",
            "feedback_summary": "titan-express"
        }

    def select(self, use_case: str, fallback_ok=True) -> str:
        """
        Choose a model based on the reasoning use case.

        Args:
            use_case (str): one of the registered categories.
            fallback_ok (bool): return fallback model if use_case is unknown.

        Returns:
            str or None: LLM model name (e.g., 'claude-sonnet') or None if not needed.
        """
        if use_case in self.registry:
            return self.registry[use_case]

        if fallback_ok:
            return "claude-haiku"  # Lightest safe fallback
        else:
            raise ValueError(f"No model mapping for use case: {use_case}")
```

### Code Constructs 

|Construct| Remarks|
|---------|---------|
|[Agent](#Agent-Construct)|Only RM Agent for now.|
|[Framework](#framework-construct)|Auto discovery supported|
|[Task](#task-construct)|Auto discovery supported.|
|[Blueprint](#blueprint-construct)| Auto discovery and auto registration supported.|
|[Data Sourcing](#data-sourcing-construct)|Defines origin, frequency, format|
|[Data Ingestor](#data-ingestor-construct)|Fetches raw files/data|
|[ExtractionTemplate](#extractiontemplate-construct)| Declares what to extract. Auto discovery and auto registration supported.|
|[TemplateRunner](#templaterunner-construct)|Executes template using tools|
|[StructuredDocument](#structureddocument-construct)|Stores clean, enriched fields|
|[NameSpace](#namespace-construct)||
|[SharedService](#shared-service-directory-structure-and-construct)|Directory Structure and construct|
|[Actions](#actions---directory-structure-and-construct)|Directory structure and construct|
|Agent - Reasoning Framework|LangGraph|Langgraph|State, Graph, Nodes, Edges, Chains as per MRF|

|Agent- Long Term Memory|Mongo Local|AWS DocumentDB||
|Agent - Short Term Memory| ||


#### Agent Construct

```python
class RMAgent:
    def __init__(self, user_id, user_role):
        self.user_id = user_id
        self.role = "Relationship Manager"
        self.framework_registry = load_frameworks()
        self.task_router = TaskRouter()
        self.context = ConversationContext(user_id)
        self.action_dispatcher = ActionDispatcher()
    
    def handle_query(self, user_query):
        intent = self.detect_intent(user_query)
        framework = self.select_framework(intent)
        task_plan = self.task_router.route(framework, user_query)
        result = self.execute(task_plan)
        return result
```
</a>

#### Framework Construct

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

#### Task Construct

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

#### Blueprint Construct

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

#### Data Sourcing Construct 

```python
class DataSource:
    def __init__(self, source_id: str, source_type: str, frequency: str, format: str, use_cases: list):
        self.source_id = source_id  # e.g., "external/ar"
        self.source_type = source_type  # e.g., "Annual Reports"
        self.frequency = frequency  # e.g., "Annual"
        self.format = format  # e.g., "PDF"
        self.use_cases = use_cases  # e.g., ["peer_benchmarking", "debt_analysis"]
```

#### Data Ingestor Construct

```python
class DataIngestor:
    def __init__(self, source: DataSource):
        self.source = source

    def fetch(self, entity_id: str, date_range: str) -> str:
        # Downloads raw file or pulls API data
        return "/tmp/ar_AVGO_2024.pdf"
```

#### ExtractionTemplate Construct 

```python
class ExtractionTemplate:
    def __init__(self, template_id: str, name: str, fields_to_extract: list, applicable_source: str, industry_scope: list = None):
        self.template_id = template_id
        self.name = name
        self.fields_to_extract = fields_to_extract  # e.g., ["total_revenue", "debt_to_equity"]
        self.applicable_source = applicable_source  # e.g., "external/ar"
        self.industry_scope = industry_scope or []
```

#### TemplateRunner Construct 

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

#### StructuredDocument Construct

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

#### Namespace Construct 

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

#### Shared Service Directory Structure and Construct 

```pgsql
shared_services/
├── client_utils/
│   └── customer_resolver.py
│   └── peer_selector.py
├── infra/
│   └── blueprint_runner.py
│   └── data_fetcher.py
├── security/
│   └── namespace_manager.py
│   └── policy_engine.py
├── ux/
│   └── action_dispatcher.py
│   └── feedback_logger.py
├── prompt_utils/
│   └── prompt_filler.py
│   └── redactor.py
```

```python
class CustomerResolver:
    def resolve(self, name: str) -> str:
        """Find internal customer ID from display name"""
        ...

    def resolve_ticker(self, name: str) -> str:
        """Map company name to ticker symbol"""
        ...

    def resolve_from_ticker(self, ticker: str) -> str:
        """Get customer ID from ticker"""
        ...

    def get_customer_metadata(self, customer_id: str) -> dict:
        """Return metadata such as industry, geography, segment"""
        ...
```

#### Actions - Directory Structure and Construct

```graphql
actions/
├── __init__.py
├── action_dispatcher.py  # High-level runner
├── insight_saver.py      # Save to Client Intelligence
├── email_sender.py       # Integrates with Composio
├── crm_syncer.py         # Placeholder for CRM integration
```

```python
# insight_saver.py
class InsightSaver:
    def save_as_analysis(self, insight_payload: dict, context: dict):
        ...

    def save_as_opportunity(self, insight_payload: dict, context: dict):
        ...
```

```python 
# email_sender.py
class EmailSender:
    def send(self, to: List[str], subject: str, body: str):
        # Can integrate Composio here
        ...
```

```python 
class ActionDispatcher:
    def __init__(self):
        self.insight_saver = InsightSaver()
        self.email_sender = EmailSender()
    
    def dispatch(self, action_type: str, payload: dict):
        if action_type == "save_as_analysis":
            return self.insight_saver.save_as_analysis(payload["data"], payload["context"])
        if action_type == "send_email":
            return self.email_sender.send(payload["to"], payload["subject"], payload["body"])
        ...
```

## Capabilities 

### Authentication and Authorization Considerations  

Conversational interfaces flip traditional access control on its head. 

In legacy systems, access is embedded in UI flows—what you see is what you're allowed to do. But in a conversational world, that logic must be rebuilt: access needs to be dynamic, context-aware, and enforceable via language.

This gets even more complex as conversations blend internal data from multiple systems, external content with nuanced licensing (per user, team, or region), and policies that restrict summarization or quoting. On top of it all, organizations must still maintain strict control, visibility, and a robust audit trail. 

### User Authentication 

Maxit will rely on:
- Corporate authentication via the organization’s user directory (e.g., SSO/Active Directory integration) 
    - This ensures alignment with existing identity and access management policies, simplifies onboarding, and provides a familiar security model
    - It also allows Maxit to inherit group-based permissions and role-based access control as a baseline for conversational interactions
- Maxit will use AWS Cognito as it can integrate with  a corporate user directory

### User Authorization 

Once Authentication establishes who is the user, authorization has to determine what the user is allowed to access: 

1. External Paid Data - According to content licensing rules. Content licensing in the LLM era is a evolving domain and may cover: 
  - Restrictions by user, team, geo 
  - Restrictions on summarizing data via LLM 
  - Restrictions on directly quoting the data (not allowed or restricted for some # users)
  - Requirement to always quote the direct source, even if using a summarized / aggregated version 
2. External Free Data: When taken from free sources, the information is freely accessible to all 
3. Internal data: Primarily access governed by source system  

**Documents/Chunks in KB**
*Principle*: Access to documents is governed based on content type. 
1. External Licensed (paid) Content: By content licensing agreement 
1a. External Free Content: Available to all 
2. Internal data from Internal Systems: According to access matrix of internal system 
2a. Internal data (Others): Available to all  

*How it is to be done* - Documents will be tagged with namespace and metadata. Access to be governed via namespace and metadata
1. Documents to be tagged into a namespace
2. Namespace to be designed as a hierarchy:     


- Combined insights will store annotations with source metadata 
{
  "insight_id": "abc-peer-2025-01",
  "customer_id": "ABC",
  "namespace": "internal/insights/customer/ABC",
  "generated_by": "peer_comparison_v1",
  "generated_at": "2025-04-01T09:05:00Z",

  "insight_text": "Customer ABC has a Debt/EBITDA ratio of 5.2x vs a peer median of 3.1x, indicating elevated leverage. Consider refinancing prior to 2026 maturity.",
  "composite_source": true,
  "confidence_score": 0.88,
  "tags": ["debt_analysis", "peer_comparison", "financial_risk"],

  "input_sources": [
    {
      "uri": "internal/c360/customer/ABC",
      "type": "structured",
      "license": "internal",
      "usage": "direct",
      "internal_rules": {
        "classification": "confidential",
        "visibility": {
          "roles": ["RM", "RMManager"],
          "teams": ["TMT"]
        },
        "exportable": false
      }
    },
    {
      "uri": "external/ar/company/ABC",
      "type": "document",
      "license": "EDGAR-public",
      "usage": "summarized",
      "license_terms": {
        "quote_allowed": true,
        "summary_allowed": true,
        "share_outside": true
      }
    },
    {
      "uri": "external/ar/company/PEER1",
      "type": "document",
      "license": "commercial-license-required",
      "usage": "aggregated",
      "license_terms": {
        "quote_allowed": false,
        "summary_allowed": true,
        "share_outside": {
          "default": false,
          "allowed_for": {
            "teams": ["TMTEurope"],
            "regions": ["UK"]
          }
        }
      }
    }
  ],

  "access_policy": {
    "type": "custom_policy",
    "policy_id": "policy-geo-team-license-check",
    "params": {
      "customer_id": "ABC",
      "source_uris": [
        "internal/c360/customer/ABC",
        "external/ar/company/ABC",
        "external/ar/company/PEER1"
      ]
    }
  }
}

The segregation of internal/insights and internal/users/<rm-id> is because: 

| Use Case        | Why It Works                                                                                   |
|----------------|--------------------------------------------------------------------------------------------------|
| Collaboration  | Manager can access shared `internal/insights/customer/ABC` without seeing RM's personal notes   |
| Personalization| RMs can track their own leads, notes, and flags without cluttering the system                   |
| Auditing       | All system-generated intelligence is traceable in `internal/insights`, independent of who ran it |

🔹 2. Second-Level by Subject or Customer
Next subject/customer under each source when needed:
| Namespace                                     | Description                                  |
|-----------------------------------------------|----------------------------------------------|
| external/ar/company/XYZ                       | Annual Reports of XYZ Corp                   |
|
| internal/c360/customer/ABC                    | C360 data for customer ABC                   |

| internal/txn/customer/ABC                     | Transaction logs for ABC                     |
| internal/insights/customer/ABC                | Generated debt or peer insights for ABC      |
| internal/insights/peer_group/semiconductors   | Insights aggregated by peer groups           |

Sure! Here's a short, beginner-friendly document that explains how to manage fine-grained access to AI-generated insights in **Maxit** using **AWS IAM + Custom Policies**.

---

# 🔐 Secure Insight Access in Maxit: IAM + Custom Policy Approach

### 🧭 Goal:
In Maxit, we generate financial insights using both internal and external data (e.g., C360, annual reports). These insights need **controlled access** based on licensing, roles, geography, teams, and more.

To manage this securely and scalably, we combine:
- **AWS IAM** – for infrastructure-level security (who can call what)
- **Custom Policy Engine** – for fine-grained, document-level access control

---

## ✅ What AWS IAM Handles

AWS IAM is ideal for **controlling access to infrastructure**:
- Protects APIs (via API Gateway + Cognito)
- Controls access to S3 buckets, DynamoDB tables, Lambda functions
- Can restrict access based on user roles and resource tags

For example, you can allow a user with the "RM" role to access insights stored in a specific S3 prefix:

```json
"Resource": "arn:aws:s3:::maxit-insights/internal/customer/ABC/*"
```

---

## 🚧 What IAM Doesn’t Handle

IAM can’t:
- Decide if a user can access a specific **document or insight**
- Enforce content-specific **licensing restrictions**
- Apply **dynamic rules** like “only show this if the RM has a live deal” or “only after public disclosure”

---

## 🔐 The Custom Policy Engine

To handle these advanced rules, Maxit uses a **custom policy engine** built into the backend.

Each insight includes an `access_policy`:

```json
"access_policy": {
  "type": "custom_policy",
  "policy_id": "policy-geo-team-license-check",
  "params": {
    "customer_id": "ABC",
    "source_uris": [
      "internal/c360/customer/ABC",
      "external/ar/company/PEER1"
    ]
  }
}
```

The engine evaluates this dynamically at request time, checking things like:
- User role and geography
- Source licensing restrictions
- Internal team ownership
- Active deals, embargo dates, or training completion

---

## 🏗️ Architecture Overview

```plaintext
User (RM)
   ↓
Cognito Auth
   ↓
API Gateway + IAM → Lambda (getInsight) → Policy Engine
                                     ↳ DocumentDB / DynamoDB
                                     ↳ Licensing + Access Evaluation
```

---

## 📦 Why This Works Well

| Feature | How it’s Handled |
|--------|------------------|
| API Security | IAM + Cognito |
| Access to Internal/External Data | Namespaces + Policies |
| Licensing Enforcement | `access_policy` per insight |
| Redaction or Denial | Enforced dynamically in backend |
| Auditing & Traceability | Logged at request and evaluation level |

---

## 🚀 Next Steps

- Define a library of policy handlers (`policy-live-deal-only`, `policy-after-disclosure`, etc.)
- Tag insights and sources with `access_policy`
- Secure APIs with IAM and delegate business rules to the policy engine

---

Let me know if you want this as a downloadable doc, or extended into a one-pager slide.
## Components 

## Agents 

1.Top-level agents → By Role
"Who is the user?"

|Role|	Example Agent|
|----|---------------|
|RM (Relationship Manager)|	RM Assistant → helps analyze specific customers|
|RM Manager|Portfolio Coach → surfaces RM team performance and risks|
|Product Advisor|Coverage Planner → shows opportunities by sector or region|

📌 These agents shape the conversation, tone, and what tools are exposed.

2.Core functions → By Use Case
"What is the agent doing?"

These are the reasoning tools or blueprints the top-level agent calls.

|Use Case|Blueprint|
|--------|---------|
|Debt evaluation|DebtAnalyzer.run()|
|Peer benchmarking|PeerComparator.run()|
|Risk flagging|EarlyWarning.run()|
|Opportunity spotting|OpportunityIdentifier.run()|

🧩 These are like skills or tools the agent uses behind the scenes.

3. Underlying data → By Entity
"What is the agent working on?"

Each function pulls from different data types (namespaces):

|Entity|Data Sources|
|Customer|	C360, Transaction Data|
|Industry|	Annual Reports, Market Benchmarks|
|Market/Macro|	|News, economic data|
|Product| Pricing, limits, utilization|

📊 This drives how agents are scoped and where access policies apply.

4. Execution model → Task Router or Meta-Agent
"How does the system know what to run?"

🧠 The Meta-Agent (or Task Router) is the logic that says:

“Given the user, question, and access — run these 2 tools over this data.”

Imagine:
“Show me risks for ABC” → Maxit internally routes to:

- RM Agent
- Uses DebtAnalyzer + PeerComparator
Pulls internal/c360/customer/ABC + external/ar/company/ABC

5. Agent metadata → Config for enforcement and UX
Each agent should declare what it needs to function:

```json
{
  "agent_id": "peer_comparator",
  "intent_type": "benchmarking",
  "required_data": ["c360", "annual_reports"],
  "entities": ["customer", "peer_group"],
  "access_policy": "policy-peer-group-and-geo"
}
```
🎯 This metadata lets Maxit:

- Validate if the agent can run (e.g., do you have access to the data?)
- Enforce licensing
- Compose workflows dynamically

✅ So in summary:
|Layer|	Role|
|-----|-----|
|Top-level agent|	Talks to the user (based on role)|
|Core functions|	Perform the analysis|
|Underlying data|	Where the insights come from|
|Execution model|	How the right logic is selected|
|Metadata|	How you declare what an agent can do and needs|

### Memory (persistence) 

### Tools 

| Tool Name | Input | Processing | Output |
|----------------------------------------|-------|------------|--------|
| Create and store new analysis blueprint| BLueprint Name,  | | 



## How components and capabilities enable the 1) Concept Illustrations and 2) User Journeys

