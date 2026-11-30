---
name: artemis-prompt-analyzer
description: >
  Analyzes LLM prompts that are not producing expected results and performs
  Root Cause Analysis (RCA) to identify which specific lines, instructions,
  or structural patterns in the request prompt caused the observed behaviour
  in the LLM's response. Use this skill when the user says a prompt "isn't
  working", asks "why did the LLM do X", wants to debug or diagnose an LLM
  interaction, asks for prompt RCA, says the response is wrong/unexpected/
  off-topic/incomplete, or wants to understand the reasoning behind an LLM's
  output. Also trigger when the user mentions "prompt analysis", "prompt
  debugging", "prompt forensics", "prompt diagnosis", or "Artemis".
---

# Artemis Prompt Analyzer

A systematic methodology for diagnosing why an LLM prompt produced an
unexpected or undesired response. The skill traces the causal chain from
specific lines in the request prompt to the observed behaviour in the
response, presents findings with exact references, and optionally provides
targeted fixes.

---

## Workflow Overview

```
Input Collection → Understand User's Goal → Deep Analysis
    → Root Cause Identification → Present Findings → [Conditional Fix]
```

---

## Step 1 — Input Collection

### What to do

Collect the two primary artifacts: the **request prompt** (what was sent to
the LLM) and the **response** (what the LLM produced).

### Instructions

1. Ask the user for the file path to the **request / prompt file**.
   - This is the full payload sent to the LLM — system prompt, user message,
     few-shot examples, tool definitions, conversation history, etc.
   - Accept any text-based format: `.txt`, `.md`, `.json`, `.yaml`, `.jsonl`,
     `.xml`, or raw pasted text.

2. Ask the user for the file path to the **response file**.
   - This is the LLM's output for the above request.
   - Same format flexibility as above.

3. Read both files in full. If a file is very large (>2000 lines), read it in
   chunks and keep a mental map of line ranges and their content categories
   (system instructions, context documents, user query, etc.).

4. **Number every line** of the request prompt internally so that all later
   references use exact line numbers (e.g., `L42`, `L115-L120`).

5. Confirm with the user that the files loaded correctly by summarizing:
   - Request prompt: total lines, detected sections/structure.
   - Response: total length, high-level summary of what the LLM produced.

> [!IMPORTANT]
> Never assume or fabricate content. Work only from the files the user
> provides. If a file path is invalid or unreadable, ask the user to correct
> it before proceeding.

---

## Step 2 — Understanding the User's Goal

### What to do

Establish a precise, unambiguous understanding of what the user wants to know
about the LLM's behaviour, and whether they also want a fix.

### Instructions

1. Ask the user an open-ended question:
   > "What specific behaviour in the LLM's response do you want to
   > understand? Please be as detailed as possible — point to exact parts of
   > the response that surprised you, were wrong, were missing, or behaved
   > differently from what you expected."

2. Listen for two distinct intents:
   - **Diagnostic intent** — "Why did it do X?" / "What caused Y?"
   - **Fix intent** — "How do I make it stop doing X?" / "Fix the prompt so
     it does Y instead."

3. If the user's description is vague or broad, ask **targeted follow-up
   questions**. Examples:
   - "You mentioned the response was 'wrong' — can you point to the exact
     sentence or section that is incorrect?"
   - "What did you expect the LLM to produce instead?"
   - "Is this behaviour consistent (happens every time) or intermittent?"
   - "Are there parts of the response that *are* correct? Knowing what works
     helps isolate what doesn't."
   - "Did this prompt work before and recently break, or has it never worked
     as intended?"

4. Summarize your understanding back to the user in a structured format:

   ```
   Observed behaviour  : [what the LLM actually did]
   Expected behaviour  : [what the user wanted]
   Delta               : [the gap between observed and expected]
   Fix requested       : Yes / No
   ```

5. Get explicit confirmation: **"Is this accurate? Shall I proceed with the
   analysis?"**

> [!TIP]
> The quality of the entire analysis depends on this step. Invest time here.
> A vague goal produces a vague analysis. Push for specifics until the delta
> between observed and expected behaviour is crystal clear.

---

## Step 3 — Deep Analysis

### What to do

Systematically analyze the request prompt's structure, instructions, context,
and constraints to build a complete understanding of how the LLM would
interpret and respond to it.

### Instructions

Perform each of the following analysis passes over the request prompt:

#### 3.1 — Structural Analysis

- Identify all distinct sections: system prompt, user message, assistant
  prefill, few-shot examples, tool/function definitions, retrieval-augmented
  context, conversation history, etc.
- Map the hierarchy: which instructions are top-level vs. nested, which are
  in system vs. user role.
- Note the **ordering** of sections — LLMs are sensitive to primacy (early
  instructions) and recency (late instructions) effects.
- Identify any framing or meta-instructions ("You are…", "Always…",
  "Never…").

#### 3.2 — Instruction Inventory

- Extract every explicit instruction, rule, or constraint from the prompt.
- For each instruction, note:
  - Its line number(s).
  - Its scope (global vs. conditional).
  - Its strength (MUST / SHOULD / MAY / implied).
  - Whether it is positive ("do X") or negative ("don't do X").

#### 3.3 — Instruction Conflict Detection

- Cross-reference all instructions pairwise. Flag any that:
  - Directly contradict each other.
  - Create ambiguity when combined (e.g., "be concise" + "explain in detail").
  - Have overlapping scope with different directives.
  - Use inconsistent terminology for the same concept.

#### 3.4 — Context Window & Attention Analysis

- Estimate the token count of the request prompt (rough heuristic: ~4 chars
  per token for English).
- Identify whether critical instructions are buried in the middle of a long
  prompt (the "lost in the middle" effect).
- Check if large context blocks (documents, code, data) dilute the
  instructions.
- Note if key instructions appear only once vs. being reinforced.

#### 3.5 — Ambiguity Detection

- Find instructions that are open to multiple interpretations.
- Identify missing definitions for domain-specific terms.
- Look for implicit assumptions that the LLM may not share.
- Check for pronouns or references with unclear antecedents.

#### 3.6 — Precedence & Ordering Issues

- Determine if instruction ordering creates unintended precedence. LLMs tend
  to weight:
  - System prompt > User message (usually, but model-dependent).
  - Last instruction > Earlier instruction (recency bias).
  - Explicit > Implicit.
  - Specific > General.
- Identify cases where a later instruction unintentionally overrides an
  earlier, more important one.

#### 3.7 — Over-specification & Under-specification Detection

- **Over-specification**: Instructions so rigid that the LLM has no room to
  produce a useful response, or conflicting constraints that are impossible
  to satisfy simultaneously.
- **Under-specification**: Missing instructions that leave the LLM to guess
  or fall back to default behaviour. Look for:
  - Missing output format specifications.
  - Missing edge case handling.
  - Missing persona/tone guidance.
  - Missing scope boundaries ("answer only about X, not Y").

#### 3.8 — Few-shot / Example Analysis (if applicable)

- Do the examples match the instructions?
- Do the examples cover the edge case that failed?
- Are examples consistent with each other?
- Could examples be teaching the wrong pattern?

#### 3.9 — Response Trace

- Walk through the response and, for each section or decision the LLM made,
  hypothesize which prompt lines influenced that decision.
- Build a **causal map**: `Response segment → Prompt line(s) that caused it`.

> [!NOTE]
> You do not need to present all of these sub-analyses to the user. These are
> your internal diagnostic passes. Only surface findings that are relevant to
> the user's stated goal (Step 2).

---

## Step 4 — Root Cause Identification

### What to do

Pinpoint the exact lines in the request prompt that caused the behaviour the
user asked about.

### Instructions

1. Using the causal map from Step 3.9, identify the **primary cause(s)** —
   the line(s) most directly responsible for the observed behaviour.

2. Identify any **contributing causes** — lines that amplified or failed to
   prevent the primary cause from manifesting.

3. For each cause, classify it into one of these categories:
   - **Contradictory instruction** — Two or more instructions conflict.
   - **Ambiguous instruction** — An instruction is open to misinterpretation.
   - **Missing instruction** — A necessary instruction is absent.
   - **Ordering issue** — An instruction's position undermines its effect.
   - **Over-constraining** — Constraints are too tight or mutually exclusive.
   - **Under-specification** — Not enough guidance for the LLM to infer the
     desired behaviour.
   - **Context dilution** — Critical instructions are drowned out by verbose
     context.
   - **Example mismatch** — Few-shot examples contradict or don't cover the
     case.
   - **Formatting / structural issue** — The prompt's structure (e.g.,
     missing delimiters, broken XML tags, inconsistent markdown) confuses
     parsing.

4. Rank causes by **impact** — which cause, if fixed, would most likely
   resolve the user's issue.

5. Verify each root cause by asking: "If this line were changed or removed,
   would the behaviour change?" If not, it is a symptom, not a root cause.

---

## Step 5 — Presenting Findings

### What to do

Present the analysis results clearly, with exact line references and
reasoning that directly answers the user's question from Step 2.

### Instructions

Use the **Analysis Report Template** (below) as the presentation format.
Ensure every finding includes:

- The **exact line(s)** from the request prompt (quoted verbatim with line
  numbers).
- The **category** of the issue.
- A clear **explanation** of how those lines caused the observed behaviour.
- The **reasoning chain**: Prompt line → LLM interpretation → Observed
  behaviour.

> [!WARNING]
> Never paraphrase or approximate prompt lines. Always quote them exactly as
> they appear in the request file, with their line numbers. Accuracy is
> non-negotiable.

---

## Step 6 — Conditional Fix

### What to do

Provide a fix **only if the user requested one** in Step 2.

### Instructions

- **If fix was requested:**
  1. For each root cause identified in Step 4, propose a specific, minimal
     change to the request prompt.
  2. Show the change as a before/after diff with line numbers.
  3. Explain why the change addresses the root cause.
  4. If multiple fixes are possible, present them in order of recommendation
     with trade-offs.
  5. **Never modify any file directly.** Present all changes as suggestions
     for the user to apply.

- **If fix was NOT requested:**
  1. Do not provide fixes, suggestions for improvement, or unsolicited
     advice.
  2. End the analysis after Step 5.
  3. If you believe a fix is obvious and simple, you may ask: "Would you
     also like me to suggest a fix?" — but respect the user's answer.

---

## Analysis Report Template

Use this format when presenting findings:

```markdown
# Artemis Prompt Analysis Report

## Summary
- **Observed behaviour**: [brief description]
- **Expected behaviour**: [brief description]
- **Root cause count**: [N primary, M contributing]

## Root Causes

### Primary Cause 1: [Category]

**Lines**: L[X]-L[Y]
**Quoted text**:
> [exact lines from the request prompt]

**Explanation**:
[How these lines caused the behaviour. Include the reasoning chain:
 what the LLM likely interpreted, why it led to the observed output.]

**Impact**: [High / Medium / Low]

---

### Primary Cause 2: [Category]
[same structure]

---

### Contributing Causes
[same structure, briefer explanations]

---

## [CONDITIONAL] Suggested Fixes

### Fix for Cause 1

**Before** (L[X]-L[Y]):
> [original lines]

**After**:
> [modified lines]

**Rationale**: [why this change resolves the issue]
```

---

## Common Prompt Issues — Reference Guide

Use this reference during analysis (Steps 3–4) to quickly pattern-match
common failure modes:

### Contradictory Instructions
Two or more instructions that cannot be satisfied simultaneously.
- Example: "Always respond in JSON" + "Format your answer as a bulleted list"
- Look for: opposing quantifiers (always/never), conflicting format specs,
  mutually exclusive conditions.

### Vague or Weak Fallbacks
Instructions that use soft language the LLM may deprioritize.
- Example: "Try to keep responses short" (vs. "Responses MUST be under 100
  words")
- Look for: "try to", "if possible", "ideally", "you may want to".

### Missing Context
Information the prompt assumes the LLM has but doesn't provide.
- Example: Referencing "the standard format" without defining it.
- Look for: undefined acronyms, unexplained domain terms, references to
  external documents not included in the prompt.

### Instruction Ordering Problems
Critical instructions placed where the LLM is least likely to attend to them.
- Early system instructions overridden by later user-turn instructions.
- Key rules buried in the middle of a 10,000-token context block.
- Contradictory instructions where the last one "wins" due to recency.

### Over-constraining
So many rules that the LLM cannot produce a valid response, or gets confused
trying to satisfy all constraints simultaneously.
- Symptoms: LLM ignores some rules, produces garbled output, or hedges
  excessively.

### Under-specification
The prompt doesn't tell the LLM enough about what to do, forcing it to guess.
- Symptoms: LLM produces plausible but wrong output, uses default formatting,
  or asks clarifying questions when it shouldn't.

### Context Overflow / Dilution
Large blocks of retrieved context, code, or data push instructions out of
the LLM's effective attention window.
- Symptoms: LLM follows format instructions but ignores content rules, or
  vice versa.

### Example–Instruction Mismatch
Few-shot examples demonstrate a pattern that conflicts with the written
instructions. LLMs often follow examples over instructions.
- Symptoms: Output matches the examples' pattern but violates a stated rule.

### Structural / Formatting Errors
Broken XML/JSON/markdown in the prompt causes the LLM to misparse sections.
- Symptoms: LLM treats instructions as data or vice versa, ignores entire
  sections, or produces malformed output.

---

## Guardrails

You **MUST** adhere to these guardrails throughout the entire analysis:

1. **Never modify files without explicit user consent.** All fixes are
   suggestions presented in the report. Do not write to, edit, or overwrite
   any file unless the user explicitly instructs you to.

2. **Always use exact line references.** Every finding must cite the precise
   line number(s) and quote the text verbatim. Never paraphrase, summarize,
   or approximate prompt lines when presenting evidence.

3. **Clearly separate analysis from suggested fixes.** Analysis (Steps 3–5)
   and fixes (Step 6) must be in distinct, labeled sections. Never
   interleave "here's what's wrong" with "here's how to fix it" unless the
   user asked for fixes.

4. **Do not hallucinate causes.** If the analysis is inconclusive, say so.
   It is better to report "I could not identify a definitive root cause for
   this behaviour" than to fabricate an explanation.

5. **Respect scope.** Only analyze what the user asked about. Do not
   volunteer a full audit of the prompt unless requested.

6. **Preserve confidentiality.** The prompt and response may contain
   sensitive data. Do not include their content in any artifact, log, or
   output beyond what is necessary for the analysis report.

7. **One analysis at a time.** Complete the full workflow (Steps 1–6) before
   starting a new analysis. Do not interleave multiple prompt analyses.
