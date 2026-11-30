# RCA Report Template

Use this structure in **Step 5** (and **Step 6** *only* when `Fix Requested = Yes`).

---

## Analysis Report Format

```markdown
# Artemis Prompt RCA Report

## 1. Executive Summary
- **Analyzed Request**: `<request file path>` (<N> lines)
- **Analyzed Response**: `<response file path>`
- **Observed Behaviour**: <what the LLM actually generated>
- **Expected Behaviour**: <what was intended>
- **Primary Answer**: <2–3 sentence direct answer explaining WHY the LLM behaved this way>

---

## 2. Root Cause Breakdown

### Primary Cause 1: <Descriptive Title>
- **Severity**: Critical
- **Category**: <e.g., Contradictory Instructions / Missing Constraint / Example Mismatch>
- **Exact Prompt Line(s)**: `L<X>-L<Y>` (or `Absent near L<X>` if missing instruction)
  > <verbatim exact text from the request file — never paraphrased>
- **Evidence in Response**:
  > <exact excerpt from the LLM response demonstrating this effect>
- **LLM Reasoning Chain**:
  1. **Input Signal**: What the LLM read at `L<X>-L<Y>` (or noticed was absent).
  2. **Model Interpretation**: How the model prioritized or resolved ambiguity.
  3. **Resulting Behaviour**: Why this directly produced the observed response.

### Contributing Cause 1: <Descriptive Title> (if applicable)
- **Severity**: Contributing / Minor
- **Category**: <category>
- **Exact Prompt Line(s)**: `L<A>-L<B>`
  > <verbatim exact text>
- **Impact**: <how this amplified the primary cause or weakened desired behavior>

---

## 3. Diagnostic Pass Summary

| Diagnostic Area | Status | Notes |
| :--- | :--- | :--- |
| Structural & Role Framing | Pass / Finding | <brief note> |
| Instruction Clarity & Conflicts | Pass / Finding | <brief note> |
| Ordering & Attention Effects | Pass / Finding | <brief note> |
| Over- / Under-Specification | Pass / Finding | <brief note> |
| Context, Variables & Grounding | Pass / Finding | <brief note> |
| Few-Shot & Tool Alignment | Pass / Finding / N/A | <brief note> |
| Model Parameters & Channel Rules | Pass / Finding / N/A | <brief note> |
```

---

## Conditional Fix Section (ONLY if `Fix Requested = Yes`)

Append this section **strictly** when the user asked for a fix in Step 2. Omit
completely if `Fix Requested = No`.

```markdown
---

## 4. Suggested Fixes

### Fix 1 (Addresses Primary Cause 1)
- **Target**: `L<X>-L<Y>`
- **Before**:
  > <exact original lines>
- **After (Suggested)**:
  > <proposed replacement lines>
- **Why This Fixes It**: <how the edit alters the LLM's reasoning chain>
- **Trade-offs / Side Effects**: <any impact on other scenarios or edge cases>

> Would you like me to apply these suggested changes to `<request file path>`?
```

