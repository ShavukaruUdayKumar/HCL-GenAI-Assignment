# Travel Reimbursement Approval Agent
### HCL GenAI Developer Assignment — shavukaru_udaykumar

An AI-powered agent that evaluates employee travel reimbursement claims against company policy and returns a structured decision for each claim.

---

## What It Does

The agent reviews 5 employee travel claims and returns one of four decisions per claim:

| Decision | Meaning |
|---|---|
| `APPROVE` | All items eligible, receipts present, within per-diem limits |
| `PARTIAL_APPROVE` | Some items exceed per-diem caps — approved up to the cap |
| `REJECT` | All items are ineligible (e.g. spa, minibar) |
| `MANUAL_REVIEW` | Missing receipts, business-class airfare, late submission, or total > $2000 |

---

## How It Works

```
Claim Data → Agent → Tools → Pipeline → Decision + Explanation
```

- **Agent** decides which tools to call and in what order — genuine agentic behavior
- **Tools** do all the math and policy checks — LLM never computes numbers
- **Pipeline** verifies the agent's decision against tool outputs and overrides if needed
- **LLM** only writes the human-readable explanation

### The 3 Composite Tools

| Tool | What it checks | LLM calls |
|---|---|---|
| `initial_investigation` | Policy rules + receipt check + timeliness + duplicate (all 4 at once) | 1 |
| `calculate_amounts` | Eligibility and per-diem caps → approved/deducted amounts | 1 |
| `determine_approval_tier` | Which approval tier applies to the approved amount | 1 |

**Why composite tools?** The first 4 checks are fully independent — batching them into one tool cuts LLM API calls from ~8 down to ~3-4 per claim, while the agent still decides which tools to call.

---

## Tech Stack

| Component | Choice |
|---|---|
| LLM | Groq — Llama-3.3-70B-Versatile |
| Framework | LangChain tool-calling agent |
| Tools | 3 composite tools (batching 6 internal checks) |
| Validation | Pydantic |
| Dashboard | Matplotlib |
| Storage | In-memory Python dicts/lists |

---

## Setup & How to Run

### Step 1 — Get a free Groq API key
Go to [https://console.groq.com](https://console.groq.com) and sign up for a free account.

### Step 2 — Create a `.env` file
In the same folder as the notebook, create a file named `.env` with:
```
GROQ_API_KEY=your_key_here
```

### Step 3 — Install dependencies
The notebook installs everything automatically in Section 2. Or run manually:
```bash
pip install langchain==0.3.7 langchain-groq==0.2.0 langchain-core==0.3.61 groq==0.37.1 pydantic==2.13.4 python-dotenv==1.2.2 matplotlib==3.11.0 numpy==1.26.4 ipython==9.15.0
```

### Step 4 — Run the notebook
Open `shavukaru_udaykumar.ipynb` in Jupyter and click **Run All** (or run cells top to bottom).

---

## What to Look For When It Runs

- Each claim prints a **live trace** showing which tools the agent called and what they returned
- After all 5 claims: a **results summary table**, **audit trail**, and **agent vs policy-floor agreement log**
- Section 11 generates a **visual dashboard** saved as `UI_SS_1.png`
- Section 12 prints the **final JSON output** for all 5 claims

### Example trace output (CLM-001):
```
==============================================================
  CLM-001 | A. Rivera
  Attend 2-day industry conference
==============================================================

  Agent reasoning trace:
  1. [initial_investigation]  all receipts present; on time (8 days); no duplicate
  2. [calculate_amounts]  approved $1110.00 / deducted $0.00
  3. [determine_approval_tier]  manager tier — APPROVE (POL-APR-02)

  DECISION: APPROVE  |  Approved $1110.00  |  Deducted $0.00  |  Confidence 1.0
```

---

## Sample Results (5 Claims)

| Claim | Employee | Purpose | Decision | Approved | Deducted |
|---|---|---|---|---|---|
| CLM-001 | A. Rivera | 2-day industry conference | APPROVE | $1110.00 | $0.00 |
| CLM-002 | B. Osei | Weekend hotel stay | REJECT | $0.00 | $380.00 |
| CLM-003 | C. Nakamura | Client site visit | PARTIAL_APPROVE | $840.00 | $100.00 |
| CLM-004 | D. Fischer | International vendor negotiation | MANUAL_REVIEW | $600.00 | $0.00 |
| CLM-005 | E. Haddad | Client dinner / business development | MANUAL_REVIEW | $75.00 | $145.00 |

---

## Policy Rules Applied

| Rule ID | Description |
|---|---|
| POL-CAT-01 | Eligible categories: airfare (economy), lodging, meals, ground transport, conference fees |
| POL-CAT-02 | Ineligible: spa, minibar, alcohol, gym, entertainment, personal expenses |
| POL-PD-01 | Meals cap: $75/day |
| POL-PD-02 | Lodging cap: $200/night |
| POL-PD-03 | Ground transport cap: $50/day |
| POL-AIR-01 | Economy class only — business/first class → Manual Review |
| POL-RCT-01 | Receipt required for items > $25; always required for airfare and lodging |
| POL-RCT-02 | Missing receipt → Manual Review (not auto-reject) |
| POL-APR-01 | Auto-approve tier: total ≤ $500 |
| POL-APR-02 | Manager approval tier: $500–$2000 |
| POL-APR-03 | Director tier: > $2000 → Manual Review |
| POL-TIME-01 | Claims must be submitted within 30 days of trip end |

---

## Confidence Score

Computed by Python (not the LLM). Starts at 1.0, deducts for each risk factor:

| Risk Factor | Deduction |
|---|---|
| Missing receipt | −10 |
| Late submission | −15 |
| Duplicate claim | −20 |
| Business class airfare | −15 |
| Ineligible items | −10 |
| Director tier (> $2000) | −10 |

Minimum score: **0.40**

---

## Key Design Decisions

| Decision | Why |
|---|---|
| Agent chooses its own tools | Prompt tells the agent what each tool checks but never scripts the call order — genuine agentic behavior |
| 3 composite tools instead of 6 individual ones | Batches independent checks into one call, cutting LLM round-trips ~50% without removing agent autonomy |
| All math stays in Python | LLMs can silently miscalculate — Python guarantees correct per-diem arithmetic |
| Pipeline verifies the agent's decision | After the agent returns, the pipeline recomputes decision/amounts from tool outputs and overrides if needed |
| `max_iterations=3` | One iteration per composite tool — bounded and predictable |
| Prefer `MANUAL_REVIEW` over guessing | When evidence is missing or conflicting, route to a human |
| Pydantic validation | Catches wrong types or missing fields after every claim |
| Deterministic confidence score | Rule-based deduction is auditable; LLM-guessed score is not |

---

## Assumptions

- All amounts are in USD
- The `days` field on each item is correct as supplied — not recalculated from trip dates
- Business/first-class airfare routes to Manual Review (not auto-rejected) because a pre-approval may already exist (POL-AIR-01)
- Conference fees have no per-diem cap
- The 30-day window is measured from trip end date, not trip start
- If `airfare_class` is not specified, it defaults to economy
- `temperature=0` keeps the agent consistent run-to-run, but minor wording variation is still possible

## Limitations

- Receipt is a boolean flag — no OCR or amount matching
- All storage is in-memory — nothing persists after the notebook session ends
- Duplicate detection is session-scoped only — not database-backed
- Policy rules are hardcoded Python dicts — not versioned or externally managed
- `max_iterations=3` matches the 3 composite tools — if the agent tries more rounds it will stop early

## To Improve Further

- Add receipt OCR and amount matching
- Persist audit trail to a database
- Load policy rules from a versioned config file
- Add a web UI for claim submission
- Process claims async in parallel
- Integrate with HR systems
- Add email notifications on decisions
