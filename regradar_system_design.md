# RegRadar – System Design
### Case 2 Scope: SEC Reg BI Form CRS Consent Violation

---

## Use Case

The SEC fined Citigroup Global Markets $1.975 million in September 2023 for programming approximately 360,000 retail accounts for electronic disclosure delivery and Form CRS without documented customer consent. The breach existed entirely in queryable account data. No one was watching it.

RegRadar builds a continuous agentic system that would have caught this in real time.

---

## Five Agents

---

### Agent 1 – Regulation Ingestion Agent

**Trigger:** Nimble detects a new or updated regulatory document (SEC, CFTC, CFPB, FINRA, OCC, Federal Register)

**Responsibility:** Chunk the regulatory text, generate embeddings, store in ClickHouse with structured metadata.

**DeepMind API call:**
```python
# Embedding generation – runs once per chunk
response = genai.embed_content(
    model="models/text-embedding-004",
    content=chunk_text,
    task_type="retrieval_document"
)
embedding = response['embedding']   # Array(Float32), 768 dimensions
```

**Tools available:**
- `chunk_document(text)` – splits regulatory text into ~512-token chunks with overlap
- `store_regulatory_chunk(chunk, embedding, metadata)` – inserts into ClickHouse regulatory_documents table
- `extract_regulation_metadata(text)` – returns source, effective_date, regulation_id, version

**Output written to ClickHouse:** regulatory_documents rows with embeddings

---

### Agent 2 – Regulation Analyst Agent

**Trigger:** New entry in regulatory_documents table

**Responsibility:** Perform vector similarity search against existing regulations, identify which account types and fields are affected, produce a structured impact specification.

**DeepMind API call:**
```python
model = genai.GenerativeModel(
    model_name="gemini-2.0-flash",
    tools=analyst_tools
)

prompt = f"""
A new SEC regulation has been ingested.
Regulation text: {regulation_chunk}

Determine:
1. Which account types does this apply to? (retail / institutional / both)
2. Which account fields define compliance? (delivery_method, consent_obtained, form_crs_delivered)
3. What is the required field value for each?
4. What is the effective date?

Use the search_similar_regulations tool to check for prior versions.
Return a structured impact specification.
"""

response = model.generate_content(prompt)
```

**Tools available:**
- `search_similar_regulations(query_embedding)` – vector similarity search in ClickHouse
- `get_existing_controls()` – returns current governance controls from ClickHouse
- `classify_impact(regulation_text)` – returns structured impact spec

**Output (impact specification):**
```json
{
  "regulation_id": "SEC-REG-BI-15l-1",
  "affected_account_types": ["retail"],
  "compliance_conditions": [
    {"field": "delivery_method", "operator": "=", "value": "electronic"},
    {"field": "consent_obtained", "operator": "=", "value": false}
  ],
  "non_compliant_when": "delivery_method = electronic AND consent_obtained = false",
  "effective_date": "2020-06-30",
  "control_exists": false
}
```

---

### Agent 3 – Portfolio Scanner Agent

**Trigger:** Impact specification from Agent 2

**Responsibility:** Construct and execute ClickHouse query against retail_accounts. Return breach count, breakdown by state, and instrument-level detail.

**DeepMind API call:**
```python
prompt = f"""
Impact specification: {impact_spec}

Use the query_portfolio tool to find all non-compliant retail accounts.
Return total breach count, breakdown by state, and a sample of affected account IDs.
"""

response = model.generate_content(prompt)
```

**Tools available:**
- `query_portfolio(filters)` – executes parameterised query against ClickHouse retail_accounts table
- `aggregate_breach_stats(results)` – groups by state, account type, missing field
- `generate_impact_summary(stats)` – formats output for downstream agents

**ClickHouse query constructed and run:**
```sql
SELECT
    state,
    COUNT(*)                          AS breach_count,
    SUM(COUNT(*)) OVER ()             AS total_breach,
    groupArray(account_id)[1:5]       AS sample_ids
FROM retail_accounts
WHERE account_type    = 'retail'
  AND delivery_method = 'electronic'
  AND consent_obtained = false
  AND active           = true
GROUP BY state
ORDER BY breach_count DESC
```

**Output:**
```json
{
  "total_breach": 12400,
  "by_state": {
    "CA": 4200, "TX": 3100, "NY": 2800, "FL": 1400, "other": 900
  },
  "sample_account_ids": ["acc-0042", "acc-1187", "acc-2934"]
}
```

---

### Agent 4 – LLM Judge Agent

**Trigger:** Portfolio scan results from Agent 3

**Responsibility:** Validate the finding before the alert fires. Check for exemptions, confirm Reg BI applicability to the specific account types returned, and return a confidence score.

**DeepMind API call – structured output, no tools:**
```python
judge_prompt = f"""
You are a compliance expert reviewing an AI agent's Reg BI impact assessment.

Regulation text (relevant excerpt): {regulation_excerpt}
Agent's finding: {scan_output}

Evaluate:
1. Does Reg BI (Rule 15l-1) apply to all account types flagged? Are any institutional accounts incorrectly included?
2. Is the absence of consent_obtained = true sufficient evidence of a violation, or could consent be documented elsewhere?
3. Are there any carve-outs or safe harbours the agent may have missed?
4. Severity: CRITICAL / HIGH / MEDIUM?
5. Overall confidence: HIGH / MEDIUM / LOW

Return JSON only. No preamble.
"""

judge_response = model.generate_content(
    judge_prompt,
    generation_config={"response_mime_type": "application/json"}
)
```

**Output:**
```json
{
  "applicability_confirmed": true,
  "exemptions_found": false,
  "validated_breach_count": 12400,
  "severity": "CRITICAL",
  "confidence": "HIGH",
  "notes": "All flagged accounts are retail classification. consent_obtained field absence is the documented violation basis per 17 CFR 240.15l-1."
}
```

**Routing logic:**
- `confidence = HIGH` → alert fires automatically
- `confidence = MEDIUM` → alert fires with human-review flag
- `confidence = LOW` → held for manual compliance review, logged in audit_trail

---

### Agent 5 – Governance Update Agent

**Trigger:** Validated output from Agent 4

**Responsibility:** Create or update the governance control in ClickHouse, write audit evidence, trigger Datadog alert with owner assigned.

**DeepMind API call:**
```python
prompt = f"""
A validated compliance breach has been confirmed.
Regulation: {regulation_id}
Breach count: {validated_breach_count}
Severity: {severity}
Confidence: {confidence}

Use the available tools to:
1. Create or update governance control CTRL-SEC-001 with the correct threshold and owner
2. Write the breach event to the audit_trail table
3. Trigger the Datadog alert with the full impact summary
"""

response = model.generate_content(prompt)
```

**Tools available:**
- `create_or_update_control(control_def)` – upserts into ClickHouse governance_controls
- `write_audit_entry(event)` – inserts into ClickHouse audit_trail
- `trigger_datadog_alert(payload)` – posts to Datadog Events API

---

## ClickHouse Schema

### regulatory_documents
```sql
CREATE TABLE regulatory_documents (
    doc_id         UUID DEFAULT generateUUIDv4(),
    source         LowCardinality(String),
    regulation_id  String,
    title          String,
    chunk_text     String,
    embedding      Array(Float32),
    effective_date Date,
    published_date DateTime,
    version        String,
    INDEX emb_idx embedding TYPE usearch(L2Distance) GRANULARITY 1
) ENGINE = MergeTree()
ORDER BY (source, published_date);
```

### retail_accounts (synthetic – primary Case 2 asset)
```sql
CREATE TABLE retail_accounts (
    account_id           UUID DEFAULT generateUUIDv4(),
    account_type         LowCardinality(String),
    state                LowCardinality(String),
    opened_date          Date,
    delivery_method      LowCardinality(String),
    consent_obtained     Bool,
    consent_date         Nullable(Date),
    form_crs_delivered   Bool,
    form_crs_date        Nullable(Date),
    disclosure_version   LowCardinality(String),
    broker_dealer_id     String,
    active               Bool,
    created_at           DateTime DEFAULT now()
) ENGINE = MergeTree()
ORDER BY (state, account_type, opened_date);
```

Seeded with 50,000 rows. ~25% non-compliant (delivery_method = electronic, consent_obtained = false) weighted toward CA, TX, NY.

### governance_controls
```sql
CREATE TABLE governance_controls (
    control_id      String,
    regulation_id   String,
    title           String,
    description     String,
    query_template  String,
    threshold       Int32,
    owner           String,
    frequency       LowCardinality(String),
    active          Bool,
    created_at      DateTime,
    updated_at      DateTime
) ENGINE = MergeTree()
ORDER BY control_id;
```

### control_test_results
```sql
CREATE TABLE control_test_results (
    run_id           UUID DEFAULT generateUUIDv4(),
    control_id       String,
    run_at           DateTime DEFAULT now(),
    breach_count     Int32,
    status           LowCardinality(String),
    details          String,
    triggered_by     LowCardinality(String),
    agent_confidence LowCardinality(String)
) ENGINE = MergeTree()
ORDER BY (control_id, run_at);
```

### audit_trail
```sql
CREATE TABLE audit_trail (
    event_id       UUID DEFAULT generateUUIDv4(),
    event_type     String,
    control_id     Nullable(String),
    regulation_id  Nullable(String),
    account_count  Nullable(Int32),
    description    String,
    agent_id       String,
    confidence     LowCardinality(String),
    created_at     DateTime DEFAULT now()
) ENGINE = MergeTree()
ORDER BY created_at;
```

### agent_runs
```sql
CREATE TABLE agent_runs (
    run_id         UUID DEFAULT generateUUIDv4(),
    agent_name     String,
    trigger        String,
    output_summary String,
    duration_ms    Int32,
    status         LowCardinality(String),
    token_count    Int32,
    created_at     DateTime DEFAULT now()
) ENGINE = MergeTree()
ORDER BY (agent_name, created_at);
```

---

## DeepMind API Usage Summary

| Agent | Model | API Pattern | Purpose |
|---|---|---|---|
| Agent 1 | text-embedding-004 | Embedding endpoint | Generate vector for each regulatory chunk |
| Agent 2 | gemini-2.0-flash | Function calling | Analyse regulation, extract impact spec |
| Agent 3 | gemini-2.0-flash | Function calling | Construct portfolio scan query, aggregate results |
| Agent 4 | gemini-2.0-flash | Structured JSON output, no tools | Validate breach, score confidence |
| Agent 5 | gemini-2.0-flash | Function calling | Update controls, write audit trail, trigger alert |

---

## Build Sequence for Saturday

| Hour | Task |
|---|---|
| 0–1 | ClickHouse up. Schema created. 50,000 synthetic retail_accounts seeded. |
| 1–2 | Nimble configured on SEC and CFPB sources. Reg BI text ingested. |
| 2–3 | Agent 1 live – embeddings generated and stored in regulatory_documents. |
| 3–4 | Agent 2 live – impact specification produced from Reg BI text. |
| 4–5 | Agent 3 live – portfolio scan query running against retail_accounts. Breach count confirmed. |
| 5–6 | Agent 4 live – LLM judge validating, confidence score returned. |
| 6–7 | Agent 5 live – control updated, audit trail written, Datadog alert firing. |
| 7–8 | Dashboard UI connected to ClickHouse. Demo arc rehearsed. |

---

## The Demo Closing Line

> "Citigroup paid $1.975 million for a query that takes 4 seconds to run."
