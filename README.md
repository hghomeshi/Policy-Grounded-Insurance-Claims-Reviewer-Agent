# AI-Powered Insurance Claims Agent

## Overview
This repository contains the design, implementation, and evaluation of an autonomous AI agent for Health Insurance Claims Processing. The system utilizes a **Graph-Based State Machine (LangGraph)** to deterministically route claims, enforce strict "Hard Rules" (e.g., eligibility), and leverage LLMs only for complex clinical reasoning ("Soft Rules").

The system was designed with a **"Safety-First" architecture**, prioritizing zero hallucinations and strict policy adherence over conversational fluency.

### Key Achievements
*   **100% Retrieval Hit Rate:** Custom structure-aware chunking (regex-based) ensures the correct policy section is always available.
*   **95% Action Accuracy:** Tested against a "Golden Dataset" of 20 high-fidelity scenarios, including adversarial "Traps" (e.g., Ambiguous Notes, Diabetes/Cast mismatches).
*   **Auditable Reasoning:** Every decision includes specific policy citations, graded by a GPT-4o "Judge" (Score: 3.6/5).

---

## File Structure

### 1. Documentation & Reports
*   **`1.Report.pdf`**: The comprehensive Design Report. It details the Agent Architecture (LangGraph), Retrieval Strategy (BM25 + Hierarchical Splitting), Prompt Engineering ("Hardened Auditor" Persona), and Failure Analysis.
*   **`evaluation_results.csv`**: The raw output of the 20-claim evaluation run. Contains the input claim, predicted action, ground truth, and the full text of the agent's reasoning trace.

### 2. Code & Implementation
*   **`InsuranceClaimReviewer.ipynb`**: The main Jupyter Notebook containing the end-to-end codebase:
    *   **Retrieval System:** `RecursiveCharacterTextSplitter` configured for legal documents.
    *   **Agent Logic:** LangGraph workflow with Triage, Pre-Approval, and Standard Claims nodes.
    *   **Evaluation Harness:** The offline testing loop and LLM-as-a-Judge function.
*   **`golden_dataset.json`**: The synthetic "Hold-Out" dataset used for evaluation. Contains 20 curated scenarios (Standard, Denial, Appeal, and Edge Cases) with strict ground-truth labels.

### 3. Logs & Data
*   **`judge_debug_logs.txt`**: Detailed logs from the LLM-as-a-Judge module. Shows the raw prompt and response for every "Reasoning Quality" grade, providing transparency into the scoring process.
*   ***TO RUN THE AGENT***, YOU NEED TO ADD: **`example_policy_document.pdf`**: The unstructured policy document used as the knowledge base for the agent.

---

## How to Run

1.  **Prerequisites:**
    *   Python 3.10+
    *   OpenAI API Key (Stored in environment as `OPENAI_API_KEY`)
    *   Required Libraries: `langchain`, `langgraph`, `pydantic`, `pandas`, `sklearn`

2.  **Execution:**
    *   Open `InsuranceClaimReviewer.ipynb` in Jupyter or VS Code.
    *   Ensure `example_policy_document.pdf` is in the same directory.
    *   Run all cells. The notebook will:
        1.  Ingest and chunk the PDF policy.
        2.  Build the LangGraph agent.
        3.  Run the `run_comprehensive_evaluation()` loop on the 20 test claims.
        4.  Print the Evaluation Report and save `evaluation_results.csv`.

---

## Architecture Highlights

### The "Hardened Auditor" Prompt
To prevent common LLM failures (hallucination, politeness bias), the system uses a specialized System Prompt that enforces:
*   **"If it isn't written, it didn't happen":** Explicit instruction to deny claims where evidence is "implied" but not stated.
*   **Quote Verification:** The agent is required to output an `evidence_quote` field (JSON) to prove it found the specific text in the provider notes.
*   **Separation of Concerns:** Uses `SystemMessage` for rules and `HumanMessage` for data to prevent instruction injection.

### Deterministic Triage Layer
Before invoking the LLM, a Python-based **Triage Node** checks binary constraints:
*   **Eligibility:** `status != "active"` → **Auto-Deny**.
*   **Risk:** `amount > $5,000` → **Auto-Route to Senior Reviewer**.

---

## Evaluation Metrics

| Metric | Result | Description |
| :--- | :--- | :--- |
| **Retrieval Hit Rate** | **100%** | The correct policy section (e.g., "5.1 MRI") was present in the context window for every claim. |
| **Action Accuracy** | **95%** | The agent correctly identified the Next Best Action (Approve/Deny/Request Info) in 19/20 cases. |
| **Reasoning Score** | **3.6/5** | Average quality score assigned by the GPT-4o Judge based on citation specificity. |

### Failure Analysis (The "Grey Zone")
The system achieved 100% accuracy on standard and "trap" cases but failed on **Conflicting Policy Scenarios** (e.g., Life-Saving vs. Experimental).
*   **The Scenario:** Impella Heart Pump for Cardiogenic Shock.
*   **The Result:** The agent routed to "Coding Review" (thinking it was a typo) instead of "Senior Review" (complex medical necessity).
*   **Implication:** The system successfully *blocked* the payment (Safe), but misclassified the escalation type. Future work will involve a specific "Conflict Detection" module.
