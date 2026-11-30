# Prompt Requirements Specification (`requirements.md`)

> Copy this template when preparing requirements for **Prompt Engineer and Optimizer**.
> Items marked **(Required)** must be completed before prompt generation or optimization.

---

## 1. Background Context Information (Required)
- **Purpose / Goal**: <!-- What should this prompt or AI Agent accomplish? -->
- **Target Platform & Model**: <!-- e.g., Kore.ai Artemis (Voice/Chat), Kore.ai Agent AI, Gemini/OpenAI/Claude API -->
- **Target Audience / Channel**: <!-- End customers (voice/chat), internal human agents, or backend API -->
- **Domain Context & Business Rules**: <!-- Key domain terminology, policies, or constraints -->

## 2. Required Inputs (Optional)
<!-- List dynamic variables, session context, or data passed at runtime -->
- `{{variable_or_context_path}}` (type, required/optional): <!-- Description and example value -->

## 3. Cases / Scenarios & Detailed Instructions (Required)
<!-- Describe every key scenario, edge case, and exact expected handling -->

### Scenario 1: Happy Path — <Name>
- **Condition / Trigger**:
- **Step-by-Step Instructions**:
- **Expected Behaviour**:

### Scenario 2: Edge Case / Ambiguity — <Name>
- **Condition / Trigger**:
- **Instructions**:

### Scenario 3: Error / Out-of-Scope / Fallback — <Name>
- **Condition / Trigger**:
- **Fallback / Escalation Behaviour**:

## 4. Possible Guardrails (Optional)
- **Prohibited Actions / Topics**:
- **PII / Compliance Rules**:
- **Grounding / Anti-Hallucination Rules**:
- **Escalation Triggers**:

## 5. Output Format (Required)
- **Format Type**: <!-- Plain spoken TTS text / Chat prose / Strict JSON / Markdown -->
- **Schema / Structure & Constraints**: <!-- Required fields, enums, sentence/word limits -->
- **Example Output**:
  ```text
  <!-- Provide at least one concrete ideal output -->
  ```

---

## Existing Prompt (Required ONLY for Optimize Mode)
<!-- Paste the current prompt, agent instructions, tool/agent descriptions, and guardrails verbatim -->

```text
<!-- Existing prompt text here -->
```

- **Known Pain Points / Optimization Goals**: <!-- What is failing, verbose, or inconsistent today? -->
