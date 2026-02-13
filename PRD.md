# Product Requirements Document: AI-Powered Turnaround Scope Analysis System

**Document Version:** 1.0  
**Date:** February 13, 2026  
**Product Name:** TurnaroundAI™ Scope Advisor  
**Owner:** [Engineering/Operations Leadership]

---

## Executive Summary

### The Opportunity : 

Below are not from actual situation, hypothetical made-up numbers and scenarios just to give context for ease of understanding

Oil & Gas turnaround planning currently takes 3-6 months and costs millions in labor while still missing critical maintenance items that lead to unplanned shutdowns. Typucally organizations spends 800+ person-hours per turnaround manually reviewing equipment condition data, historical lessons learned, regulatory requirements, and past turnaround patterns to determine scope. This manual process results in:

- **$2-5M in scope creep** due to items discovered during execution
- **20-30% unnecessary work** included defensively "just in case"
- **Critical safety items missed** that surface as failures between turnarounds
- **Institutional knowledge loss** as experienced planners retire

### The Solution

TurnaroundAI™ Scope Advisor is an AI-powered decision support system that analyzes equipment condition data, historical lessons learned, regulatory calendars, and past turnaround patterns to generate preliminary scope recommendations for turnaround planners. Built on LangGraph with custom industrial skills and integrated with existing CMMS/APM systems, it reduces preliminary scope analysis time from months to days while improving scope quality through systematic application of institutional knowledge.

**Critical Positioning:** This is a **decision support tool, not an autonomous decision-making system**. All recommendations require human validation. The AI proposes; planners dispose.

### Success Criteria

- **Time Reduction:** 60-70% reduction in preliminary scope analysis time (months → days)
- **Quality Improvement:** 40% reduction in scope changes during execution
- **Safety:** Zero critical safety items missed that AI flagged but humans overrode
- **Adoption:** 80%+ planner satisfaction rating; preferred over manual methods
- **ROI:** Positive return within first turnaround cycle

### Strategic Alignment

Supports organizational objectives:
- **Operational Excellence:** Reduce turnaround duration and cost
- **Safety Leadership:** Systematic application of lessons learned
- **Digital Transformation:** Prove value of AI in asset-intensive operations
- **Knowledge Management:** Capture and scale institutional expertise

---

## Problem Statement

### Current State Pain Points

**For Turnaround Planners:**
- Spend weeks manually reviewing thousands of equipment records
- Struggle to recall relevant lessons from past turnarounds 5-10 years ago
- Must cross-reference multiple disconnected systems (CMMS, historian, inspection reports)
- Face pressure to err on "safe side" by over-scoping, inflating costs
- Lack systematic method to identify what's genuinely needed vs. nice-to-have

**For Operations Leadership:**
- Cannot reliably forecast turnaround scope and cost months in advance
- Discover scope gaps during execution when changes are 10x more expensive
- Lack confidence that all critical maintenance is identified upfront
- See repeated mistakes because lessons learned aren't systematically applied

**For Asset Integrity Engineers:**
- Historical failure data trapped in Excel files and tribal knowledge
- No systematic way to ensure regulatory compliance items are scoped
- Cannot easily identify equipment degradation patterns across asset classes

### Market Context

Based on February 2026 industry research:

- **No pure-play solution exists** for AI-driven turnaround scope determination in O&G
- **IAMTech iPlanAI** comes closest but focuses on work pack generation, not scope analysis
- **Cognite Atlas AI** provides industrial agent platform but requires custom development
- **40%+ of agentic AI projects fail** (Gartner) due to unclear value or inadequate risk controls
- **CISA explicitly warns against** using LLMs for safety decisions in OT environments

**Our Advantage:** Start narrow with decision support, build on proven RAG foundation, implement rigorous human-in-the-loop controls, avoid common failure modes.

---

## Product Vision & Goals

### Vision Statement

*"Enable turnaround planners to make faster, safer, and more cost-effective scope decisions by systematically applying the collective intelligence of 30+ years of maintenance history, filtered through AI-powered analysis and validated by human expertise."*

### Product Goals

**Phase 1 (Months 1-6): Validated Proof of Concept**
- Prove value on non-critical scope recommendations (routine maintenance items)
- Achieve 70%+ accuracy on known-good historical test cases
- Demonstrate time savings on preliminary scope analysis
- Build planner trust and adoption

**Phase 2 (Months 7-12): Production Deployment**
- Expand to full equipment scope analysis
- Integrate with CMMS for automated data ingestion
- Deploy multi-agent orchestration for complex workflows
- Achieve operational cost savings targets

**Phase 3 (Months 13-18): Scale & Sophistication**
- Add proactive monitoring and alerting
- Multi-site deployment
- Continuous learning from turnaround outcomes
- Advanced optimization (cost/risk trade-offs)

### Non-Goals (Out of Scope for v1.0)

- ❌ Autonomous scope decision-making (AI decides final scope)
- ❌ Real-time equipment condition monitoring (separate APM system)
- ❌ Work pack generation and scheduling (covered by existing tools)
- ❌ Integration with procurement/supply chain
- ❌ Mobile field execution apps

---

## User Personas

### Primary Users

#### Persona 1: Lead Turnaround Planner
**Profile:**
- 15-25 years experience in O&G operations
- Leads scope development for major turnarounds ($50-200M)
- Uses SAP PM, Excel, and email as primary tools
- Skeptical of AI but drowning in manual work

**Needs:**
- Quickly identify equipment that genuinely needs maintenance
- Surface relevant historical lessons without manual searching
- Justify scope decisions to leadership with data
- Avoid embarrassment of missing critical items

**Pain Points:**
- "I spend 40% of my time just finding the right data"
- "We re-discover the same lessons every turnaround"
- "I can't remember everything from turnarounds 10 years ago"

**Success Metrics:**
- Hours saved per turnaround planning cycle
- Confidence in scope completeness
- Fewer scope changes during execution

#### Persona 2: Asset Integrity Engineer
**Profile:**
- 10-15 years mechanical/reliability engineering experience
- Responsible for compliance and risk-based inspection
- Strong technical skills but limited time
- Values data-driven decision making

**Needs:**
- Systematic tracking of regulatory inspection due dates
- Pattern identification across similar equipment
- Root cause analysis support
- Documentation audit trail

**Pain Points:**
- "I know we've seen this failure mode before, but where?"
- "Tracking inspection intervals across 5000 assets manually is impossible"
- "I need to prove we're compliant, not just assume it"

**Success Metrics:**
- Zero regulatory misses
- Faster root cause correlation
- Reduced repeat failures

#### Persona 3: Turnaround Manager
**Profile:**
- 20+ years operations leadership
- Accountable for turnaround P&L
- Manages $50-300M turnaround budgets
- Needs reliable forecasts and cost control

**Needs:**
- Early, accurate scope and cost estimates
- Confidence that critical work isn't missed
- Data to challenge over-scoping
- Audit trail for scope decisions

**Pain Points:**
- "Scope creep kills our budgets and schedules"
- "I can't tell if we're being conservative or genuinely need all this work"
- "Leadership wants forecasts 12 months out but scope is still changing 3 months before"

**Success Metrics:**
- Scope stability (% change from initial to final)
- Budget variance
- Schedule reliability

### Secondary Users

- **Maintenance Supervisors:** Consume scope for crew planning
- **Operations Leadership:** Review high-level scope summaries and costs
- **Compliance/HSE:** Verify safety-critical items are included

---

## Use Cases & User Stories

### UC-1: Initial Scope Analysis (Primary Use Case)

**Actor:** Lead Turnaround Planner  
**Trigger:** Turnaround planning kickoff (12-18 months before execution)  
**Preconditions:** 
- Equipment list defined
- CMMS data accessible
- Historical lessons loaded

**Main Flow:**
1. Planner uploads or selects equipment scope boundary (e.g., "Crude Unit - all rotating equipment")
2. System retrieves current condition data from CMMS/historian
3. System applies multi-tier analysis:
   - **Tier 1:** Rule-based flagging (runtime limits, regulatory due dates)
   - **Tier 2:** Historical pattern matching (similar equipment from past turnarounds)
   - **Tier 3:** Lessons learned retrieval (RAG-based matching)
   - **Tier 4:** Anomaly detection (deviations from normal patterns)
4. System generates preliminary scope recommendations with:
   - Confidence score (High/Medium/Low)
   - Justification (data sources cited)
   - Cost estimate (rough order of magnitude)
   - Risk level (safety-critical flagged)
5. Planner reviews recommendations in interactive dashboard
6. Planner accepts/rejects/modifies each item with rationale
7. System generates preliminary scope report for stakeholder review

**Postconditions:**
- Preliminary scope document created
- All recommendations have human decision recorded
- Audit trail established

**Success Criteria:**
- 70%+ of recommendations accepted by planner
- 90%+ of safety-critical items correctly identified
- 60%+ time reduction vs. manual analysis

### UC-2: Lessons Learned Retrieval

**Actor:** Asset Integrity Engineer  
**Trigger:** Investigating equipment issue or planning maintenance

**Main Flow:**
1. Engineer describes equipment condition or failure mode
2. System performs hybrid retrieval across lessons learned database
3. System returns top 5-10 relevant historical lessons with:
   - Equipment similarity score
   - Problem description match
   - Root cause and corrective action
   - Link to original turnaround records
4. Engineer reviews lessons and applies insights to current situation

**Success Criteria:**
- Top-3 recall >80% (relevant lesson in top 3 results)
- <30 seconds query response time
- Lessons cited in 70%+ of scope justifications

### UC-3: Regulatory Compliance Verification

**Actor:** Asset Integrity Engineer  
**Trigger:** Monthly compliance check or turnaround scope review

**Main Flow:**
1. System automatically queries equipment database for regulatory inspection due dates
2. System cross-references proposed turnaround scope
3. System flags any regulatory items due within turnaround window not in scope
4. Engineer reviews flagged items and adds to scope or documents deferral justification

**Success Criteria:**
- Zero regulatory misses in production
- 100% of due items identified
- Automated monthly reporting

### UC-4: Scope Anomaly Detection

**Actor:** Turnaround Manager  
**Trigger:** Reviewing preliminary scope before budget approval

**Main Flow:**
1. System compares current scope to last 3 turnarounds for same unit
2. System identifies:
   - **Additions:** Items in current scope not in previous turnarounds
   - **Omissions:** Items in previous turnarounds not in current scope
   - **Frequency deviations:** Items scoped more/less frequently than pattern
3. System generates "scope change report" with explanations
4. Manager uses report to challenge assumptions and ensure consistency

**Success Criteria:**
- 80%+ of scope deviations correctly identified
- Leads to 15%+ scope refinement (additions or removals)

### UC-5: Post-Turnaround Learning

**Actor:** System Administrator / Knowledge Manager  
**Trigger:** Turnaround completion

**Main Flow:**
1. System ingests final scope, actual work performed, and outcomes
2. System compares predictions vs. actuals
3. System flags:
   - Items AI recommended that were rejected but should have been included
   - Items AI didn't recommend that were discovered during execution
   - Items completed successfully based on AI recommendation
4. System updates internal models/confidence scoring
5. Knowledge manager reviews and curates new lessons learned

**Success Criteria:**
- Continuous improvement in recommendation accuracy
- Lessons learned capture rate >90%

---

## Functional Requirements

### FR-1: Data Ingestion & Integration

**FR-1.1: CMMS Integration**
- **Priority:** P0 (Must Have)
- System SHALL connect to SAP PM or equivalent CMMS via API or file export
- System SHALL retrieve equipment master data (ID, type, location, criticality)
- System SHALL retrieve work history (last maintenance, runtime hours, condition indicators)
- System SHALL support scheduled batch updates (daily or weekly)
- Integration SHALL be read-only (no write-back to CMMS in Phase 1)

**FR-1.2: Lessons Learned Database**
- **Priority:** P0
- System SHALL ingest structured lessons learned from Excel/CSV files
- System SHALL support columns: lesson_id, date, equipment_id, equipment_type, problem_description, root_cause, corrective_action, cost_impact, safety_flag
- System SHALL handle missing metadata via LLM-powered enrichment (GPT-4o-mini)
- System SHALL support incremental updates and version control

**FR-1.3: Historian Data (Optional Phase 1, Required Phase 2)**
- **Priority:** P1
- System SHOULD integrate with PI Historian or equivalent for time-series data
- System SHOULD retrieve sensor data trends (temperature, vibration, pressure) for analysis

**FR-1.4: Regulatory Calendar**
- **Priority:** P0
- System SHALL maintain database of regulatory inspection requirements (API 510, 570, 653, etc.)
- System SHALL calculate next due dates based on equipment commissioning and inspection history

### FR-2: Scope Analysis & Recommendation Engine

**FR-2.1: Multi-Tier Analysis Architecture**
- **Priority:** P0
- System SHALL execute analysis in four tiers:
  1. **Rule-Based Flagging:** Runtime limits, age thresholds, regulatory due dates
  2. **Historical Pattern Matching:** Compare to last 3 turnarounds
  3. **Lessons Learned Retrieval:** Hybrid RAG (dense + sparse) matching
  4. **Anomaly Detection:** Statistical deviations from norms

**FR-2.2: Confidence Scoring**
- **Priority:** P0
- System SHALL assign confidence score to each recommendation: High (>80%), Medium (50-80%), Low (<50%)
- Confidence SHALL be based on:
  - Data completeness (% of required fields populated)
  - Historical precedent (similar equipment in past turnarounds)
  - Lessons learned match quality (embedding similarity score)
  - Regulatory certainty (clear vs. ambiguous requirements)

**FR-2.3: Justification & Explainability**
- **Priority:** P0
- Every recommendation SHALL include structured justification:
  - Primary trigger (e.g., "Runtime 48,237 hrs exceeds 48,000 hr limit")
  - Supporting evidence (e.g., "3 similar pumps failed at 49,000-51,000 hrs")
  - Relevant lessons (e.g., "LL-2019-034: Seal failure on P-102")
  - Cost/risk estimate
- System SHALL cite specific data sources (CMMS work order IDs, lesson IDs, etc.)

**FR-2.4: Safety Flagging**
- **Priority:** P0
- System SHALL flag safety-critical items with visual indicator (red/orange)
- Safety flags SHALL be based on:
  - Equipment criticality class (per CMMS)
  - Historical safety incidents
  - Regulatory safety requirements
  - Failure consequence (safety vs. economic)

**FR-2.5: Cost Estimation**
- **Priority:** P1
- System SHOULD provide rough order of magnitude (ROM) cost estimates
- Cost SHALL be based on historical actuals for similar work
- Estimate SHALL include labor, materials, contractor costs (where data available)
- Confidence bands SHALL be provided (±30% typical for ROM)

### FR-3: User Interface & Experience

**FR-3.1: Web-Based Dashboard**
- **Priority:** P0
- System SHALL provide browser-based interface (no client installation required)
- Interface SHALL support Chrome, Edge, Safari (latest 2 versions)
- Interface SHALL be responsive for desktop (1920x1080 minimum)

**FR-3.2: Recommendation Review Workflow**
- **Priority:** P0
- Dashboard SHALL display recommendations in sortable/filterable table
- User SHALL be able to:
  - Accept recommendation (with optional notes)
  - Reject recommendation (with required justification)
  - Modify recommendation (change scope, defer, etc.)
  - Request more details (expand full analysis)
- Bulk actions SHALL be supported (accept all high-confidence items)

**FR-3.3: Interactive Filtering**
- **Priority:** P0
- User SHALL filter by:
  - Confidence level (High/Medium/Low)
  - Equipment type (pumps, compressors, heat exchangers, etc.)
  - Cost estimate range
  - Safety criticality
  - Recommendation status (pending/accepted/rejected)

**FR-3.4: Visualization & Analytics**
- **Priority:** P1
- Dashboard SHOULD provide summary charts:
  - Scope by equipment type (bar chart)
  - Cost distribution (histogram)
  - Safety-critical vs. routine (pie chart)
  - Confidence distribution (gauge)
  - Historical comparison (trend line)

**FR-3.5: Export & Reporting**
- **Priority:** P0
- System SHALL export scope recommendations to:
  - Excel (.xlsx) with all details
  - PDF report for stakeholder review
  - CSV for import to other systems
- Reports SHALL include audit trail (who reviewed, when, decision)

### FR-4: Lessons Learned RAG System

**FR-4.1: Hybrid Retrieval**
- **Priority:** P0
- System SHALL implement hybrid search combining:
  - Dense vector embeddings (Azure text-embedding-3-small)
  - Sparse keyword search (BM25)
- Results SHALL be fused using Reciprocal Rank Fusion (RRF)

**FR-4.2: Multi-Tier Lesson Matching**
- **Priority:** P0
- System SHALL retrieve lessons in priority order:
  1. Equipment-specific (exact equipment ID match) - boost 2.0x
  2. Equipment-type (same type, e.g., all centrifugal pumps) - boost 1.5x
  3. Generic/universal (applicable across equipment) - boost 1.0x
  4. Semantic similarity (embedding-based) - boost 1.0x

**FR-4.3: Metadata Enrichment**
- **Priority:** P1
- System SHOULD use LLM (GPT-4o-mini) to auto-generate missing metadata:
  - Equipment type classification
  - Failure mode categorization
  - Safety criticality assessment
- Enrichment SHALL require human review/approval

**FR-4.4: Query Expansion**
- **Priority:** P1
- System SHOULD expand queries with synonyms (e.g., "PM" → "preventive maintenance")
- Maintenance glossary SHALL be user-configurable

### FR-5: Anomaly Detection & Pattern Analysis

**FR-5.1: Historical Scope Comparison**
- **Priority:** P1
- System SHOULD compare current scope to last 3 turnarounds
- System SHOULD flag:
  - New items not previously scoped
  - Omitted items that were previously scoped
  - Frequency changes (e.g., every 4 years → now every 2 years)

**FR-5.2: Equipment Runtime Trending**
- **Priority:** P1
- System SHOULD track cumulative runtime since last major maintenance
- System SHOULD flag equipment approaching historical failure ranges

**FR-5.3: Statistical Outlier Detection**
- **Priority:** P2 (Nice to Have)
- System MAY flag statistical anomalies in equipment condition data
- Anomalies SHOULD be presented with context (mean, std dev, percentile)

### FR-6: Human-in-the-Loop & Validation

**FR-6.1: Mandatory Human Review**
- **Priority:** P0
- System SHALL NOT make autonomous scope decisions
- ALL recommendations SHALL require explicit human Accept/Reject/Modify
- System SHALL prevent export of scope with unreviewed items

**FR-6.2: Confidence-Based Escalation**
- **Priority:** P0
- Low-confidence items (<50%) SHALL be flagged for senior planner review
- Safety-critical items SHALL require supervisor approval regardless of confidence

**FR-6.3: Feedback Loop**
- **Priority:** P1
- System SHOULD capture planner decisions and rationale
- System SHOULD use feedback to improve future recommendations
- Override patterns SHOULD be analyzed monthly

### FR-7: Audit Trail & Compliance

**FR-7.1: Decision History**
- **Priority:** P0
- System SHALL log all scope recommendations and decisions:
  - Timestamp
  - User ID
  - Recommendation details
  - Decision (accept/reject/modify)
  - Justification
- Logs SHALL be immutable (write-only)
- Logs SHALL be retained for 10 years minimum

**FR-7.2: Data Lineage**
- **Priority:** P0
- System SHALL trace each recommendation to source data:
  - CMMS records (with work order IDs)
  - Lessons learned (with lesson IDs)
  - Regulatory requirements (with standard citations)
  - Historical turnarounds (with dates and units)

**FR-7.3: Version Control**
- **Priority:** P1
- Scope recommendations SHALL be versioned
- Historical versions SHALL be retrievable
- Changes between versions SHALL be highlighted

### FR-8: Security & Access Control

**FR-8.1: Authentication**
- **Priority:** P0
- System SHALL integrate with corporate SSO (Azure AD, Okta, etc.)
- Session timeout SHALL be configurable (default 30 minutes)
- Multi-factor authentication SHALL be supported

**FR-8.2: Role-Based Access Control**
- **Priority:** P0
- System SHALL support roles:
  - **Planner:** Review and decide on recommendations
  - **Engineer:** View recommendations, access lessons learned
  - **Manager:** View summaries, approve high-value items
  - **Administrator:** System configuration, user management
- Permissions SHALL be configurable per role

**FR-8.3: Data Privacy**
- **Priority:** P0
- System SHALL NOT expose proprietary data outside organization
- All data SHALL remain on-premises or in organization's cloud tenant
- API calls to Azure OpenAI SHALL use organization's private endpoint

---

## Non-Functional Requirements

### NFR-1: Performance

- **Response Time:** Scope analysis for 500 equipment items SHALL complete within 10 minutes
- **Query Latency:** Lessons learned retrieval SHALL return results <3 seconds (p95)
- **Dashboard Load:** Web interface SHALL load within 2 seconds on typical corporate network
- **Concurrent Users:** System SHALL support 20 concurrent users without degradation
- **Batch Processing:** Large uploads (5000+ rows) SHALL process overnight with status notifications

### NFR-2: Scalability

- **Equipment Scale:** System SHALL handle 10,000+ equipment items per site
- **Lessons Database:** System SHALL efficiently search 100,000+ lessons learned
- **Multi-Site:** Architecture SHALL support 5+ sites with isolated data
- **Historical Data:** System SHALL retain 20+ years of turnaround history

### NFR-3: Availability & Reliability

- **Uptime:** System SHALL target 99.5% availability during business hours
- **Backup:** Data SHALL be backed up daily with 30-day retention
- **Disaster Recovery:** RPO (Recovery Point Objective) ≤ 24 hours, RTO (Recovery Time Objective) ≤ 8 hours
- **Graceful Degradation:** If Azure OpenAI is unavailable, system SHALL still provide rule-based recommendations

### NFR-4: Security & Compliance

- **Data Encryption:** Data at rest SHALL be encrypted (AES-256), data in transit SHALL use TLS 1.3
- **Audit Logging:** All user actions SHALL be logged to immutable audit log
- **Compliance:** System SHALL comply with corporate data governance policies
- **Penetration Testing:** System SHALL undergo security assessment before production

### NFR-5: Usability

- **Learning Curve:** New users SHALL complete basic workflow (upload, review, export) within 30 minutes with minimal training
- **Accessibility:** Interface SHALL meet WCAG 2.1 Level AA standards
- **Documentation:** User guide, admin guide, and API documentation SHALL be provided
- **Error Messages:** Error messages SHALL be actionable (not just "An error occurred")

### NFR-6: Maintainability

- **Code Quality:** Code SHALL pass linting (pylint, eslint) and maintain >80% test coverage
- **Dependency Management:** All dependencies SHALL be pinned with version locks
- **Monitoring:** System SHALL emit metrics (API latency, error rates, user activity) to monitoring platform
- **Logging:** Application logs SHALL use structured logging (JSON) with correlation IDs

### NFR-7: AI-Specific Requirements

- **Hallucination Prevention:** 
  - All LLM outputs SHALL be grounded in retrieved documents (RAG)
  - Faithfulness score SHALL be computed and logged
  - Outputs with faithfulness <0.7 SHALL be flagged for review
- **Model Versioning:** LLM model versions SHALL be tracked in metadata
- **Prompt Management:** System prompts SHALL be version-controlled and reviewed
- **Bias Monitoring:** Recommendation distribution SHALL be monitored for systematic biases (e.g., always recommending expensive options)

---

## Technical Architecture

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     User Interface Layer                        │
│  Streamlit Dashboard │ API Endpoints │ Export/Reports           │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                   Orchestration Layer                           │
│              LangGraph Multi-Agent System                       │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │ Scope        │  │ Lessons      │  │ Compliance   │        │
│  │ Analyzer     │  │ Matcher      │  │ Checker      │        │
│  │ Agent        │  │ Agent        │  │ Agent        │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │ Anomaly      │  │ Cost         │  │ Report       │        │
│  │ Detector     │  │ Estimator    │  │ Generator    │        │
│  │ Agent        │  │ Agent        │  │ Agent        │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                      Skills & Tools Layer                       │
│                                                                 │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────┐ │
│  │ Hybrid RAG     │  │ Rule Engine    │  │ Statistical      │ │
│  │ Retrieval      │  │ (Runtime,      │  │ Analyzer         │ │
│  │ (Vector+BM25)  │  │ Regulatory)    │  │ (Pandas/NumPy)   │ │
│  └────────────────┘  └────────────────┘  └──────────────────┘ │
│                                                                 │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────┐ │
│  │ LLM Analyzer   │  │ Data Validator │  │ Confidence       │ │
│  │ (GPT-4o-mini)  │  │ (Pandera)      │  │ Scorer           │ │
│  └────────────────┘  └────────────────┘  └──────────────────┘ │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                        Data Layer                               │
│                                                                 │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────┐ │
│  │ ChromaDB       │  │ PostgreSQL     │  │ Blob Storage     │ │
│  │ (Vector Store) │  │ (Structured    │  │ (Files, Reports) │ │
│  │                │  │ Data, Audit)   │  │                  │ │
│  └────────────────┘  └────────────────┘  └──────────────────┘ │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                  External Integrations                          │
│                                                                 │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────┐ │
│  │ CMMS/EAM       │  │ Azure OpenAI   │  │ Historian        │ │
│  │ (SAP PM)       │  │ API            │  │ (PI, Optional)   │ │
│  │ Read-Only      │  │                │  │                  │ │
│  └────────────────┘  └────────────────┘  └──────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Technology Stack

**Frontend:**
- Streamlit 1.30+ (Python web framework for rapid prototyping)
- Plotly for interactive charts
- Optional: React for Phase 2 (if Streamlit limitations hit)

**Backend/Orchestration:**
- **LangGraph 0.2+** (stateful multi-agent orchestration)
- Python 3.11+
- FastAPI (REST API layer for future integrations)
- Celery (async task queue for long-running analysis)

**AI/ML:**
- Azure OpenAI (text-embedding-3-small, GPT-4o-mini)
- ChromaDB 0.4+ (vector database)
- rank_bm25 (sparse retrieval)
- cross-encoder/ms-marco-MiniLM-L-6-v2 (reranking)

**Data:**
- PostgreSQL 15+ (structured data, audit logs, user data)
- ChromaDB (embedded vectors)
- Azure Blob Storage (file uploads, reports)

**DevOps:**
- Docker/Docker Compose (containerization)
- Azure Container Registry
- Azure App Service or AKS (deployment)
- GitHub Actions (CI/CD)
- Azure Monitor (observability)

**Security:**
- Azure AD (SSO)
- Azure Key Vault (secrets management)
- Azure Private Link (OpenAI API access)

### LangGraph Agent Architecture

**Supervisor Agent:**
- Routes requests to specialized sub-agents
- Aggregates results
- Manages state and checkpoints

**Specialized Agents:**
1. **Scope Analyzer Agent:** Applies rule-based logic (runtime, regulatory)
2. **Lessons Matcher Agent:** Executes hybrid RAG retrieval
3. **Compliance Checker Agent:** Validates regulatory requirements
4. **Anomaly Detector Agent:** Statistical pattern analysis
5. **Cost Estimator Agent:** Pulls historical cost data
6. **Report Generator Agent:** Compiles final recommendations

**Human-in-the-Loop Checkpoints:**
- After initial recommendations generated (user reviews before export)
- Before finalizing high-cost items (>$100K)
- Before any safety-critical scope changes

### Data Model

**Equipment Table:**
```python
equipment:
  - equipment_id: str (PK)
  - equipment_type: str
  - location: str
  - criticality: str (High/Medium/Low)
  - commissioning_date: date
  - current_runtime_hours: float
  - last_major_maintenance_date: date
  - cmms_sync_timestamp: datetime
```

**Lessons Learned Table:**
```python
lessons_learned:
  - lesson_id: str (PK)
  - date: date
  - equipment_id: str (FK, nullable)
  - equipment_type: str
  - problem_description: text
  - root_cause: text
  - corrective_action: text
  - cost_impact: float (nullable)
  - safety_flag: bool
  - embedding_vector: vector[1536]
```

**Scope Recommendations Table:**
```python
scope_recommendations:
  - recommendation_id: str (PK)
  - turnaround_id: str (FK)
  - equipment_id: str (FK)
  - recommendation_type: str (Regulatory/Condition/Historical/Anomaly)
  - confidence_score: float (0-1)
  - justification: json
  - cost_estimate_low: float
  - cost_estimate_high: float
  - safety_critical: bool
  - status: str (Pending/Accepted/Rejected/Modified)
  - reviewed_by: str (nullable)
  - reviewed_at: datetime (nullable)
  - decision_notes: text (nullable)
  - created_at: datetime
```

**Audit Log Table:**
```python
audit_log:
  - log_id: str (PK)
  - timestamp: datetime
  - user_id: str
  - action: str (Upload/Review/Accept/Reject/Modify/Export)
  - entity_type: str (Equipment/Lesson/Recommendation)
  - entity_id: str
  - details: json
```

---

## Success Metrics & KPIs

### Product Metrics

**Adoption & Engagement:**
- **Primary:** % of turnarounds using AI-assisted scope analysis (Target: 80% by Month 12)
- User logins per week (Target: 15+ active users)
- Recommendations reviewed per turnaround (Target: 500+ equipment items)

**Quality Metrics:**
- **Primary:** Recommendation acceptance rate (Target: 70%+)
- Precision (% of accepted recommendations that were correct): Target 85%+
- Recall (% of needed maintenance items identified): Target 80%+
- False positive rate (items recommended but not needed): Target <20%
- False negative rate (items missed that should have been recommended): Target <10%, 0% for safety-critical

**Time Savings:**
- **Primary:** Hours saved per turnaround planning cycle (Target: 60-70% reduction)
- Baseline: 800 person-hours manual analysis
- Target: 240-320 person-hours with AI assistance

**Business Impact:**
- **Primary:** Scope change rate during execution (Target: 40% reduction)
- Baseline: 25-30% scope changes
- Target: 15-18% scope changes
- Cost avoidance from scope creep (Target: $1-2M per turnaround)
- Safety: Zero critical items missed that AI flagged

**User Satisfaction:**
- Net Promoter Score (Target: >50)
- System Usability Scale (SUS) score (Target: >75/100)
- Planner preference: AI-assisted vs manual (Target: 80% prefer AI)

### AI System Metrics

**Retrieval Quality (Lessons Learned RAG):**
- Mean Reciprocal Rank @ 5 (MRR@5): Target ≥0.65
- Recall @ 10: Target ≥0.75
- Query latency p95: Target <3 seconds
- Faithfulness score: Target ≥0.75

**LLM Performance:**
- Cost per turnaround analysis: Target <$50
- Token efficiency: Target <200K tokens per analysis
- Error rate: Target <2% (API failures, timeouts)

**Model Monitoring:**
- Confidence calibration: Track predicted vs. actual accuracy
- Drift detection: Monitor recommendation distribution over time
- Bias metrics: Ensure no systematic over/under-recommendation by equipment type

### Technical Metrics

- **Uptime:** 99.5% during business hours
- **API Latency:** p95 <5 seconds for scope analysis initiation
- **Database Query Performance:** p95 <500ms for structured queries
- **Vector Search Performance:** p95 <2 seconds for 10K document collection

---

## Risks & Mitigation Strategies

### Critical Risks

**R-1: Hallucination Leading to Safety Incident**
- **Risk:** AI recommends deferring critical safety work, human accepts, equipment fails
- **Likelihood:** Medium | **Impact:** Catastrophic
- **Mitigation:**
  - Mandatory human review for ALL safety-critical items
  - Conservative confidence thresholds for safety items (require >90% confidence)
  - Physics-based validation checks (if digital twin available)
  - Automated regression testing with known failure scenarios
  - Quarterly safety audit of AI recommendations vs. actuals
- **Fallback:** Disable AI for safety-critical equipment classes if error rate >5%

**R-2: Data Quality Issues Causing Wrong Recommendations**
- **Risk:** Garbage in → garbage out; CMMS data incomplete/incorrect
- **Likelihood:** High | **Impact:** High
- **Mitigation:**
  - Implement data quality dashboards showing completeness by field
  - Require minimum data quality threshold before analysis (70% completeness)
  - Flag recommendations based on incomplete data with warning
  - Validate data against historian for runtime cross-checks
- **Fallback:** Operate in "advisory mode only" for low-quality data sites

**R-3: User Resistance / Low Adoption**
- **Risk:** Planners don't trust AI, continue manual methods, project fails
- **Likelihood:** Medium | **Impact:** High
- **Mitigation:**
  - Extensive user research and co-design with planners
  - Start with "AI assists human" framing, not "AI replaces human"
  - Showcase early wins with pilot turnaround
  - Train champions at each site
  - Provide override ability with no questions asked
- **Fallback:** Reposition as "lessons learned search tool" if full scope analysis not adopted

**R-4: Regulatory / Compliance Issues**
- **Risk:** Using AI for safety decisions violates CISA guidance or company policy
- **Likelihood:** Medium | **Impact:** High
- **Mitigation:**
  - Engage HSE, compliance, legal early in design
  - Position as "decision support" not "autonomous decision making"
  - Implement audit trails meeting regulatory standards
  - External review by third-party safety consultant
- **Fallback:** Limit to non-safety-critical equipment only

**R-5: Cost Overruns / Scope Creep**
- **Risk:** Project takes 2x time/budget to build custom agent system
- **Likelihood:** High | **Impact:** Medium
- **Mitigation:**
  - Phased approach with clear go/no-go gates
  - Time-box Phase 1 to 6 months
  - Buy vs. build evaluation at each phase (consider Cognite Atlas AI)
  - Use off-the-shelf components (LangGraph, ChromaDB) not custom code
- **Fallback:** Pivot to vendor solution (IAMTech iPlanAI, Cognite) if custom build falters

**R-6: Prompt Injection / Security Exploit**
- **Risk:** Malicious data in CMMS/Excel causes AI to output harmful recommendations
- **Likelihood:** Low | **Impact:** High
- **Mitigation:**
  - Input sanitization on all external data
  - Structured prompts only (no free-form user prompts in Phase 1)
  - Rate limiting on API calls
  - Anomaly detection on AI outputs (statistical outliers)
  - Security review before production
- **Fallback:** Disable external data ingestion, manual upload only

### Medium Risks

**R-7: Azure OpenAI Service Outage**
- **Mitigation:** Graceful degradation to rule-based recommendations only
- **Fallback:** Queue requests for batch processing when service restored

**R-8: Intellectual Property / Data Privacy Concerns**
- **Mitigation:** Use Azure Private Link, data residency controls, no data leaves organization
- **Fallback:** Deploy on-premises if cloud deployment blocked

**R-9: Model Drift / Degradation Over Time**
- **Mitigation:** Monitor recommendation accuracy monthly, retrain/update as needed
- **Fallback:** Roll back to previous model version if accuracy drops >10%

**R-10: Integration Complexity with Legacy CMMS**
- **Mitigation:** Start with file-based integration (Excel export), build API later
- **Fallback:** Manual data prep if integration infeasible

---

## Implementation Phases

### Phase 1: Proof of Concept (Months 1-6)

**Goal:** Prove value on single turnaround, non-critical scope items

**Deliverables:**
- Functional RAG system for lessons learned retrieval
- Basic scope analyzer (rule-based + lessons matching)
- Streamlit dashboard for review workflow
- Excel export capability
- 1 pilot turnaround with 30-50 equipment items

**Success Criteria:**
- 70%+ recommendation acceptance rate
- 60%+ time savings on pilot scope
- 8/10 user satisfaction score
- Zero safety incidents attributed to AI recommendations
- Positive stakeholder buy-in for Phase 2

**Effort Estimate:** 3 FTE (2 engineers, 1 data scientist) x 6 months

**Budget:**
- Personnel: $300K
- Azure OpenAI API: $500/month x 6 = $3K
- Infrastructure: $2K/month x 6 = $12K
- **Total:** ~$315K

**Go/No-Go Decision Point:** Month 6
- If success criteria met → Proceed to Phase 2
- If <60% acceptance rate → Pivot to lessons learned tool only
- If data quality issues insurmountable → Pause for data remediation

### Phase 2: Production Deployment (Months 7-12)

**Goal:** Scale to full turnaround scope, multi-site deployment

**Deliverables:**
- LangGraph multi-agent system with 6 specialized agents
- CMMS API integration (automated data sync)
- Anomaly detection & historical comparison
- Cost estimation capability
- Enhanced dashboard with analytics
- Production security & compliance review
- Deployment at 2-3 sites

**Success Criteria:**
- 80%+ turnarounds using system
- 40% reduction in scope changes during execution
- $1M+ cost avoidance demonstrated
- Zero critical safety misses
- 99%+ uptime

**Effort Estimate:** 4 FTE x 6 months

**Budget:**
- Personnel: $400K
- Azure OpenAI API: $2K/month x 6 = $12K
- Infrastructure: $5K/month x 6 = $30K
- External security review: $25K
- **Total:** ~$467K

**Go/No-Go Decision Point:** Month 12
- If ROI positive → Proceed to Phase 3 (scale)
- If adoption <60% → Redesign UX, extend Phase 2
- If regulatory concerns surface → Implement additional controls

### Phase 3: Scale & Optimize (Months 13-18)

**Goal:** Multi-site rollout, advanced features, continuous improvement

**Deliverables:**
- Proactive monitoring & alerting (equipment approaching limits)
- Multi-site deployment (5+ sites)
- Mobile-responsive interface
- Integration with procurement (auto-generate spare parts lists)
- Continuous learning from turnaround outcomes
- Advanced optimization (cost/risk trade-off analysis)

**Success Criteria:**
- System used across all major turnarounds organization-wide
- 70%+ reduction in planning time vs. original baseline
- Proven ROI >5:1
- Industry conference presentation / case study

**Effort Estimate:** 3 FTE x 6 months (maintenance + enhancements)

**Budget:**
- Personnel: $300K
- Azure OpenAI API: $3K/month x 6 = $18K
- Infrastructure: $8K/month x 6 = $48K
- **Total:** ~$366K

---

## Dependencies & Assumptions

### Critical Dependencies

1. **CMMS Data Access:** Read access to SAP PM or equivalent via API or scheduled export
2. **Lessons Learned Data:** Historical turnaround data available in structured format
3. **Azure OpenAI Approval:** Security/compliance approval for cloud LLM usage
4. **User Availability:** Planners available for testing, feedback, training (10-20 hrs/month)
5. **Executive Sponsorship:** Leadership support for adoption, budget allocation

### Assumptions

- Equipment master data in CMMS is 70%+ complete and accurate
- Historical lessons exist for at least 50% of equipment types
- Planners have basic Excel/web application proficiency
- Corporate network allows access to Azure OpenAI endpoints
- Budget approved as outlined in phased approach
- Pilot turnaround willing to use system 12-18 months out
- CMMS system remains stable (no major upgrade during Phase 1-2)

### Out of Scope / Future Considerations

- Real-time equipment condition monitoring (separate APM platform)
- Work pack generation & scheduling (covered by existing tools like iPlanAI)
- Procurement integration (auto-PO generation)
- Mobile app for field execution
- Integration with digital twin platforms
- Cross-organizational deployment (contractors, partners)

---

## Stakeholder Approval & Sign-Off

This PRD requires review and approval from:

**Technical Approval:**
- [ ] Engineering Leadership
- [ ] IT/Cybersecurity
- [ ] Data Governance
- [ ] Enterprise Architecture

**Business Approval:**
- [ ] Operations Leadership
- [ ] Turnaround Managers
- [ ] Asset Integrity / Reliability Engineering
- [ ] HSE / Compliance

**Budget Approval:**
- [ ] Finance
- [ ] Portfolio Management

**Legal/Compliance:**
- [ ] Legal (IP, liability)
- [ ] Regulatory Affairs

---

## Appendices

### Appendix A: Competitive Landscape

**Purpose-Built Solutions:**
- **IAMTech iPlanAI:** Work pack generation, labor/cost estimation (not scope analysis)
- **C3 AI Turnaround Optimization:** Execution monitoring (not scope determination)
- **Cognite Atlas AI:** Industrial agent platform (requires custom development)

**Our Differentiation:** Only solution focused specifically on preliminary scope analysis with hybrid AI + domain rules approach

### Appendix B: Sample Use Case Walkthrough

**Scenario:** Planning 2027 Crude Unit turnaround

**Step 1:** Planner uploads equipment list (247 items)

**Step 2:** System analyzes:
- Retrieves CMMS runtime data → flags P-101 feed pump at 48,237 hours (limit: 48,000)
- Searches lessons → finds LL-2019-034: "P-102 seal failure at 49,100 hrs led to emergency shutdown"
- Checks regulatory → heat exchanger HX-301 due for API 510 inspection (5-year cycle)
- Compares to 2022 turnaround → notices compressor C-205 was overhauled then, but not in current scope

**Step 3:** System generates recommendations:
1. **P-101 Feed Pump Overhaul** | Confidence: HIGH | Cost: $125K | SAFETY-CRITICAL
   - Justification: Runtime 48,237 hrs exceeds limit. Similar pump failed at 49,100 hrs in 2019.
2. **HX-301 Inspection** | Confidence: HIGH | Cost: $45K | REGULATORY
   - Justification: API 510 5-year inspection due Q3 2026
3. **C-205 Compressor Review** | Confidence: MEDIUM | Cost: TBD | ANOMALY
   - Justification: Last 3 turnarounds included overhaul. Currently at 4.2 years since last service.

**Step 4:** Planner reviews:
- Accepts P-101 (obviously needed)
- Accepts HX-301 (regulatory, no choice)
- Investigates C-205 → discovers operations team already has plan to overhaul in 2028, adds note, rejects for this turnaround

**Step 5:** System exports preliminary scope (Excel + PDF) with audit trail

**Outcome:** 3 hours of analysis instead of 3 days manually searching records

### Appendix C: Glossary

- **APM:** Asset Performance Management
- **CMMS:** Computerized Maintenance Management System
- **EAM:** Enterprise Asset Management
- **HITL:** Human-in-the-Loop
- **MRR:** Mean Reciprocal Rank (retrieval metric)
- **RAG:** Retrieval-Augmented Generation
- **RRF:** Reciprocal Rank Fusion
- **ROM:** Rough Order of Magnitude (cost estimate)
- **Turnaround:** Planned shutdown for major maintenance (aka TAR, shutdown, outage)

---

**END OF PRD**

*Document Control:*
- Version: 1.0 
- Date: February 13, 2026
- Next Review: After Phase 1 completion (Month 6)
- Distribution: Internal stakeholders only
