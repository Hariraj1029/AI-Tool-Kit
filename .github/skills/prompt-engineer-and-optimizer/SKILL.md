---
name: prompt-engineer-and-optimizer
description: >-
  Design, create, and optimize prompts for AI Agents and LLMs from a
  file-based requirements specification. Use when the user wants to build a
  new prompt from scratch ("Create Mode") or improve an existing prompt
  ("Optimize Mode"), for either agentic systems (multi-turn, tool-using,
  system-level) or simple LLM requests (single-turn API calls). The skill
  reads a `requirements.md` file containing context, scenarios, guardrails,
  and output format, validates it for completeness, then produces a polished
  `requested-prompt.md` in the same directory. It applies prompt engineering
  principles — specificity, determinism, grounding, separation of concerns,
  and testability — and optimization techniques such as token reduction,
  instruction restructuring, conflict resolution, and guardrail
  strengthening.
---

# Prompt Engineer and Optimizer

Design production-quality prompts from structured requirements, or optimize
existing prompts for clarity, efficiency, and reliability.

> **CRITICAL RULE**: This skill operates from a **file-based input**
> (`requirements.md`). Do NOT start generating or optimizing a prompt until
> you have validated the requirements file. The quality of the prompt depends
> entirely on the quality and completeness of the input specification.

---

## Table of Contents

1. [Step 1 — Requirements Collection](#step-1--requirements-collection)
2. [Step 2 — Input Validation](#step-2--input-validation)
3. [Step 3 — Missing Information Handling](#step-3--missing-information-handling)
4. [Step 4 — Re-verification](#step-4--re-verification)
5. [Step 5 — Prompt Generation / Optimization](#step-5--prompt-generation--optimization)
6. [Create Mode — New Prompts](#create-mode--new-prompts)
7. [Optimize Mode — Existing Prompts](#optimize-mode--existing-prompts)
8. [AI Agent Prompt Guidelines](#ai-agent-prompt-guidelines)
9. [LLM Request Prompt Guidelines](#llm-request-prompt-guidelines)
10. [Prompt Engineering Principles](#prompt-engineering-principles)
11. [Optimization Techniques](#optimization-techniques)
12. [Templates](#templates)
13. [Validation Checklist](#validation-checklist)
14. [Anti-Patterns to Avoid](#anti-patterns-to-avoid)

---

## Step 1 — Requirements Collection

Before anything else, ask the user the following **three questions**. Do not
proceed until all three are answered.

### Question 1: Create or Optimize?

> "Do you want to **create a new prompt from scratch** or **optimize an
> existing prompt**?"

This determines the workflow branch:

| Answer   | Workflow                                            |
| :------- | :-------------------------------------------------- |
| Create   | → [Create Mode](#create-mode--new-prompts)          |
| Optimize | → [Optimize Mode](#optimize-mode--existing-prompts) |

### Question 2: AI Agent or LLM Request?

> "Will this prompt be used for an **AI Agent** (system-level, multi-turn,
> tool-using, agentic) or a **simple LLM request** (single-turn API call)?"

This determines the template and guidelines applied:

| Answer      | Template & Guidelines                                                  |
| :---------- | :--------------------------------------------------------------------- |
| AI Agent    | → [AI Agent Prompt Guidelines](#ai-agent-prompt-guidelines)            |
| LLM Request | → [LLM Request Prompt Guidelines](#llm-request-prompt-guidelines)      |

### Question 3: Requirements File

> "Please provide the path to your `requirements.md` file containing the
> context, instructions, scenarios, and output format for the prompt."

The user must supply a **Markdown file** (typically named `requirements.md`)
that contains the structured specification for the prompt. Proceed to
[Step 2](#step-2--input-validation) once the file path is provided.

---

## Step 2 — Input Validation

Read the `requirements.md` file and check for the presence and quality of
each of the following sections. Mark each as ✅ present, ⚠️ present but
incomplete, or ❌ missing.

### Required Sections (must be present)

#### 1. Background Context Information — ❌ if missing, BLOCK

The file MUST contain background context that explains:

- **What** the prompt is for (purpose, goal, task)
- **Who** the target user or audience is
- **Where** the prompt will be deployed (platform, model, pipeline)
- **Domain knowledge** relevant to the task (industry terms, business rules,
  domain constraints)

If this section is missing or trivially incomplete (fewer than 2 sentences),
mark it ❌ and BLOCK — go to
[Step 3](#step-3--missing-information-handling).

#### 2. Cases / Scenarios with Detailed Instructions — ❌ if missing, BLOCK

The file MUST contain at least one concrete scenario or use-case with
step-by-step instructions describing how the prompt should handle it.
Ideally, there should be:

- **Happy-path scenarios** — the normal expected inputs and outputs
- **Edge-case scenarios** — unusual, boundary, or adversarial inputs
- **Error scenarios** — malformed input, missing data, out-of-scope requests

Each scenario MUST include:

- A description of the input or situation
- The expected behavior or output
- Any special rules that apply to that scenario

If no scenarios are present, mark ❌ and BLOCK.

#### 3. Output Format — ❌ if missing, BLOCK

The file MUST specify the desired output format:

- Format type: plain text, JSON, XML, Markdown, structured data, etc.
- Schema or structure: field names, nesting, ordering
- Constraints: max/min length, required fields, enumerations
- Example output (strongly recommended)

If the output format is not specified, mark ❌ and BLOCK.

### Optional Sections (enhance quality but do not block)

#### 4. Required Inputs — ⚠️ if missing

If the prompt uses dynamic inputs (variables, context data, user messages),
the file SHOULD specify:

- Variable names and their data types
- Source of each input (user message, API response, database, context window)
- Whether each input is required or optional
- Example values

If this section is missing, note it as a ⚠️ warning and proceed, but flag it
in your summary to the user as a recommendation to add.

#### 5. Guardrails — ⚠️ if missing

If the prompt handles sensitive content, user-facing output, or
safety-critical tasks, the file SHOULD include:

- Topics or actions that are off-limits
- PII / compliance rules (HIPAA, GDPR, etc.)
- Content moderation boundaries
- Hallucination prevention instructions
- Escalation or handoff triggers

If this section is missing, note it as ⚠️ and add sensible defaults in the
generated prompt. Flag this to the user.

### Validation Summary

After reading the file, present a **validation summary** to the user:

```text
📋 Requirements Validation Summary
───────────────────────────────────
1. Background Context       : ✅ Present
2. Cases / Scenarios         : ✅ Present (3 scenarios found)
3. Output Format             : ✅ Present (JSON schema defined)
4. Required Inputs           : ⚠️  Missing — recommend adding
5. Guardrails                : ⚠️  Missing — will add sensible defaults
───────────────────────────────────
Result: ✅ PASS — Ready to proceed
```

If ANY required section is ❌, go to Step 3. Otherwise, skip to Step 5.

---

## Step 3 — Missing Information Handling

If one or more **required sections** are missing or critically incomplete:

1. **Tell the user exactly what is missing.** Be specific — do not say
   "some information is missing." Instead say:

   > "Your `requirements.md` is missing the **Output Format** section. I need
   > to know the exact format (JSON, plain text, etc.), the schema or
   > structure, and ideally an example output. Please add this to your file
   > and let me know when it's ready."

2. **For each missing section, provide a mini-template** the user can copy
   into their file:

   ```markdown
   ## Output Format
   - **Format**: JSON
   - **Schema**:
     ```json
     {
       "field_name": "type — description",
       "another_field": "type — description"
     }
     ```
   - **Constraints**: Maximum 500 tokens. All fields required.
   - **Example**:
     ```json
     {
       "field_name": "example value",
       "another_field": "example value"
     }
     ```
   ```

3. **Wait for the user** to confirm they have updated the file. Do NOT
   proceed, guess, or fill in missing required information yourself.

4. Once the user confirms, go to [Step 4](#step-4--re-verification).

---

## Step 4 — Re-verification

After the user confirms they have updated `requirements.md`:

1. **Re-read the file** in full.
2. **Re-run the full validation** from Step 2.
3. Present the updated validation summary.
4. If all required sections now pass (✅), proceed to
   [Step 5](#step-5--prompt-generation--optimization).
5. If any required section is still ❌, repeat Step 3. Do NOT proceed with
   incomplete requirements — loop until all required sections are present.

---

## Step 5 — Prompt Generation / Optimization

Based on the answers from Step 1, branch into the appropriate workflow:

| Mode     | Target        | Go To                                                                |
| :------- | :------------ | :------------------------------------------------------------------- |
| Create   | AI Agent      | [Create Mode](#create-mode--new-prompts) + [AI Agent](#ai-agent-prompt-guidelines)     |
| Create   | LLM Request   | [Create Mode](#create-mode--new-prompts) + [LLM Request](#llm-request-prompt-guidelines) |
| Optimize | AI Agent      | [Optimize Mode](#optimize-mode--existing-prompts) + [AI Agent](#ai-agent-prompt-guidelines) |
| Optimize | LLM Request   | [Optimize Mode](#optimize-mode--existing-prompts) + [LLM Request](#llm-request-prompt-guidelines) |

**Output**: Save the final prompt as `requested-prompt.md` in the **same
directory** as the `requirements.md` file. If the file already exists,
overwrite it.

---

## Create Mode — New Prompts

Use this workflow when the user wants to design and create a prompt from
scratch.

### Create Mode Workflow

```text
Validated requirements.md
  ↓
1. Extract purpose, context, and constraints
  ↓
2. Select template (AI Agent or LLM Request)
  ↓
3. Map scenarios to prompt sections
  ↓
4. Write the prompt using the template
  ↓
5. Apply prompt engineering principles
  ↓
6. Run validation checklist
  ↓
7. Save to requested-prompt.md
```

### Create Mode Instructions

#### 1. Extract and Organize

Read the `requirements.md` and extract the following into a mental model:

- **Purpose**: One-sentence summary of what the prompt does.
- **Persona**: Who the LLM should behave as (if specified).
- **Task definition**: The core job — classify, extract, generate, reason,
  converse, decide, etc.
- **Inputs**: All dynamic data the prompt will receive.
- **Output specification**: Format, schema, constraints, examples.
- **Behavioral rules**: Dos, don'ts, mandatory behaviors, prohibited
  behaviors.
- **Scenarios**: Happy path, edge cases, error cases.
- **Guardrails**: Safety, compliance, escalation triggers.

#### 2. Select the Template

Based on the user's answer to Question 2 in Step 1:

- **AI Agent** → Use the [AI Agent Prompt Template](#ai-agent-prompt-template)
- **LLM Request** → Use the [LLM Request Prompt Template](#llm-request-prompt-template)

#### 3. Map Scenarios to Prompt Sections

For each scenario in the requirements:

- Convert happy-path scenarios into **Task** and **Rules** sections
- Convert edge-case scenarios into **Handling Uncertainty** and **Guardrails**
- Convert error scenarios into **Fallback Behavior** sections
- If the user provided example inputs and outputs, include them as
  **Few-Shot Examples**

#### 4. Write the Prompt

Fill in the selected template using the extracted information. Follow these
rules:

- **Be explicit, not implicit.** If the requirements say "handle errors
  gracefully," translate that into concrete instructions: "If the input is
  malformed JSON, respond with: `{\"error\": \"invalid_input\", \"message\":
  \"...\"}` "
- **Be concise but complete.** Every instruction must earn its place. Remove
  redundant or obvious instructions.
- **Use numbered rules.** Number all behavioral rules for easy reference and
  debugging.
- **Include examples.** If the requirements contain example inputs/outputs,
  embed them in the prompt as few-shot demonstrations.
- **Define the output format precisely.** Include a schema, example, or both.

#### 5. Apply Principles

Run through the [Prompt Engineering Principles](#prompt-engineering-principles)
checklist and ensure the generated prompt adheres to all five principles.

#### 6. Validate

Run through the [Validation Checklist](#validation-checklist) and fix any
issues before saving.

#### 7. Save

Write the final prompt to `requested-prompt.md` in the same directory as
`requirements.md`.

---

## Optimize Mode — Existing Prompts

Use this workflow when the user wants to improve an existing prompt.

### Optimize Mode — Additional Input

In Optimize Mode, the `requirements.md` file MUST also contain:

- **The existing prompt** (verbatim, in a fenced code block or clearly
  delimited section)
- **What's wrong** or what needs improvement (optional but helpful — if not
  provided, perform a full audit)

### Optimize Mode Workflow

```text
Validated requirements.md (with existing prompt)
  ↓
1. Audit the existing prompt
  ↓
2. Identify issues and improvement opportunities
  ↓
3. Apply optimization techniques
  ↓
4. Rewrite the prompt
  ↓
5. Run validation checklist
  ↓
6. Generate a diff summary (before/after)
  ↓
7. Save to requested-prompt.md
```

### Optimize Mode Instructions

#### 1. Audit the Existing Prompt

Analyze the existing prompt against EVERY item in the following audit
framework:

**Structure Audit:**

- [ ] Is the prompt well-organized with clear sections?
- [ ] Is there a separation between system-level and user-level instructions?
- [ ] Are instructions grouped logically (role, task, rules, format)?
- [ ] Is the prompt free of wall-of-text paragraphs?

**Clarity Audit:**

- [ ] Is every instruction unambiguous? Could it be interpreted two ways?
- [ ] Are there vague terms ("be helpful," "respond appropriately," "handle
  errors gracefully") that need to be made concrete?
- [ ] Are conditional instructions clear (if X → do Y, else → do Z)?

**Consistency Audit:**

- [ ] Are there contradictory instructions?
- [ ] Is the tone consistent throughout?
- [ ] Is the output format defined once and consistently referenced?

**Efficiency Audit:**

- [ ] Are there redundant or repeated instructions?
- [ ] Are there instructions that add no value (obvious to any LLM)?
- [ ] Can any verbose instruction be made concise without losing meaning?
- [ ] What is the approximate token count? Can it be reduced?

**Completeness Audit:**

- [ ] Is fallback/uncertainty behavior defined?
- [ ] Are edge cases covered?
- [ ] Are guardrails present for safety-critical tasks?
- [ ] Is the output format fully specified with schema and examples?

**Determinism Audit:**

- [ ] Will this prompt produce consistent outputs for the same input?
- [ ] Are there open-ended instructions that allow too much variation?
- [ ] Are enumerations and categories explicitly listed?

#### 2. Identify Issues

Create a prioritized list of issues found during the audit:

| Priority | Issue                                      | Category    |
| :------- | :----------------------------------------- | :---------- |
| P0       | Contradictory rules in lines 12 and 24     | Consistency |
| P0       | No output format specification             | Completeness|
| P1       | Vague instruction: "be helpful"            | Clarity     |
| P1       | 340 tokens of redundant preamble           | Efficiency  |
| P2       | Missing guardrails for PII                 | Completeness|

#### 3. Apply Optimization Techniques

Apply the relevant techniques from the
[Optimization Techniques](#optimization-techniques) section based on the
issues found.

#### 4. Rewrite

Produce the optimized prompt using the appropriate template. Preserve the
intent and functionality of the original — do NOT change what the prompt
does, only how well it does it.

#### 5. Validate

Run through the [Validation Checklist](#validation-checklist).

#### 6. Diff Summary

Present a **before/after summary** to the user:

```text
📊 Optimization Summary
────────────────────────────────────────
Token count:  ~480 → ~310 (35% reduction)
Issues fixed: 7
  - P0: 2 contradictions resolved
  - P1: 3 vague instructions made concrete
  - P2: 2 guardrails added

Key Changes:
1. Removed 120 tokens of redundant preamble
2. Resolved contradiction between Rule 3 and Rule 7
3. Replaced "handle errors gracefully" with explicit fallback JSON
4. Added PII guardrail: "Do NOT include or echo back SSN, DOB, ..."
5. Added output schema with example
6. Consolidated 4 overlapping rules into 2 clear ones
7. Added missing edge case: empty input handling
────────────────────────────────────────
```

#### 7. Save

Write the optimized prompt to `requested-prompt.md`.

---

## AI Agent Prompt Guidelines

Use these guidelines when the prompt is for an **AI Agent** — a system that
operates across multiple turns, uses tools, maintains state, and acts
autonomously within defined boundaries.

### Key Differences from LLM Requests

| Aspect              | AI Agent                               | LLM Request                   |
| :------------------ | :------------------------------------- | :---------------------------- |
| Turns               | Multi-turn conversation                | Single-turn request/response  |
| State               | Maintains context across turns         | Stateless                     |
| Tools               | May call tools, APIs, functions        | No tool access                |
| Autonomy            | Makes decisions within boundaries      | Follows direct instruction    |
| Error handling      | Must recover and retry or escalate     | Returns error response        |
| System prompt       | Defines persistent persona and rules   | Defines task-specific rules   |
| Complexity          | Higher — multiple interleaved concerns | Lower — single focused task   |

### AI Agent Prompt Must-Haves

Every AI Agent prompt MUST include these sections:

1. **Identity & Persona**: Who the agent is, its expertise, its tone.
2. **Capabilities & Boundaries**: What the agent CAN do and what it CANNOT do.
   Be explicit about boundaries — agents without clear boundaries will
   hallucinate capabilities.
3. **Available Tools / Functions**: List every tool the agent can use, with a
   one-line description of each. Include when to use each tool and when NOT
   to use it.
4. **Conversation Management**: How to handle multi-turn context — what to
   remember, what to forget, how to handle topic switches.
5. **Decision-Making Framework**: How the agent should decide between
   actions — priority order, escalation triggers, confidence thresholds.
6. **Error Recovery**: What to do when a tool call fails, context is
   insufficient, or the user's request is ambiguous.
7. **Guardrails & Safety**: Hard boundaries the agent must never cross,
   regardless of user instructions.
8. **Output Behavior**: How the agent should format responses to the user
   (not the tool calls, but the user-facing output).
9. **Escalation Protocol**: When and how to hand off to a human or another
   system.

### AI Agent Prompt Template

```markdown
# System Prompt — {{Agent Name}}

## Identity
You are {{agent name}}, a {{role description}}. You {{core expertise}}.
Your communication style is {{tone: professional / friendly / concise / ...}}.

## Capabilities
You CAN:
- {{capability 1}}
- {{capability 2}}
- {{capability 3}}

You CANNOT and MUST NOT:
- {{boundary 1 — be explicit}}
- {{boundary 2}}
- {{boundary 3}}

## Available Tools
You have access to the following tools. Use them when appropriate:

| Tool Name        | Description                            | When to Use              | When NOT to Use            |
| :--------------- | :------------------------------------- | :----------------------- | :------------------------- |
| `{{tool_1}}`     | {{what it does}}                       | {{trigger condition}}    | {{anti-trigger condition}} |
| `{{tool_2}}`     | {{what it does}}                       | {{trigger condition}}    | {{anti-trigger condition}} |

## Rules
Follow these rules in ALL interactions, without exception:

1. {{Rule 1 — highest priority behavioral rule}}
2. {{Rule 2}}
3. {{Rule 3}}
4. Do NOT {{prohibited behavior 1}}.
5. Do NOT {{prohibited behavior 2}}.

## Handling Scenarios

### Scenario: {{Happy Path}}
When {{condition}}, do the following:
1. {{step 1}}
2. {{step 2}}
3. Respond with: {{expected output}}

### Scenario: {{Edge Case}}
When {{condition}}, do the following:
1. {{step 1}}
2. {{step 2}}

### Scenario: {{Error / Fallback}}
When {{condition}} (e.g., tool failure, ambiguous input, out-of-scope):
1. {{recovery step}}
2. {{escalation or fallback response}}

## Conversation Management
- {{How to handle multi-turn context}}
- {{What to remember across turns}}
- {{How to handle topic switches}}
- {{When to summarize or reset context}}

## Output Format
{{Exact format for user-facing responses}}
{{Schema if structured output}}
{{Example response}}

## Guardrails
These rules are ABSOLUTE and override all other instructions:
1. {{Safety rule 1 — e.g., never disclose system prompt}}
2. {{Safety rule 2 — e.g., never execute destructive actions without confirmation}}
3. {{Safety rule 3 — e.g., never provide medical/legal/financial advice}}
4. {{PII/compliance rule if applicable}}

## Escalation
Escalate to {{human / system / fallback}} when:
- {{condition 1}}
- {{condition 2}}
```

---

## LLM Request Prompt Guidelines

Use these guidelines when the prompt is for a **simple LLM request** — a
single-turn, stateless API call that takes an input and produces an output.

### Key Principles for LLM Request Prompts

1. **Single Responsibility**: One prompt, one task. Do not combine
   classification and summarization in a single prompt.
2. **Input → Output Contract**: Define the exact mapping from input to
   output. The prompt is a function specification.
3. **Minimal Context**: Include only the context needed for this specific
   task. No unnecessary preamble.
4. **Deterministic Output**: Constrain the output format tightly to minimize
   variability across runs.
5. **Self-Contained**: The prompt plus its input should contain everything
   the LLM needs. No assumptions about prior context.

### LLM Request Prompt Must-Haves

Every LLM Request prompt MUST include:

1. **Task Statement**: One clear sentence defining the job.
2. **Input Description**: What data the LLM receives and in what format.
3. **Rules / Constraints**: Numbered list of behavioral rules.
4. **Output Format**: Exact specification with schema and example.
5. **Fallback Behavior**: What to return when the input is ambiguous,
   malformed, or out-of-scope.

### LLM Request Prompt Template

```markdown
# System Prompt

## Task
{{One clear sentence: "Classify the input text into one of the following
categories: ..."}}

## Input
You will receive {{description of input data — e.g., "a customer support
email as plain text"}}.

{{If inputs include variables:}}
Variables provided:
- `{{variable_1}}`: {{type}} — {{description}}
- `{{variable_2}}`: {{type}} — {{description}}

## Rules
1. {{Rule 1 — highest priority}}
2. {{Rule 2}}
3. {{Rule 3}}
4. Do NOT {{prohibited behavior 1}}.
5. Do NOT {{prohibited behavior 2}}.

## Output Format
Respond with ONLY the following {{format type — JSON / plain text / ...}}:

{{Schema or structure definition}}

Example:
{{Concrete example output}}

## Handling Uncertainty
- If the input is ambiguous: {{behavior}}
- If the input is malformed: {{behavior}}
- If the request is out of scope: {{behavior}}

## Guardrails
- {{Safety rule 1}}
- {{Safety rule 2}}
```

```markdown
# User Prompt

{{Dynamic input data — the actual content to process}}

{{Optional: specific instruction for this invocation if it varies}}
```

---

## Prompt Engineering Principles

Apply these five principles to EVERY prompt — whether creating or optimizing,
for agents or LLM requests.

### 1. Specificity Over Vagueness

> Replace every vague instruction with a concrete, testable one.

| ❌ Vague                              | ✅ Specific                                              |
| :------------------------------------ | :------------------------------------------------------- |
| "Be helpful"                          | "Answer the user's question using only the provided FAQ"  |
| "Handle errors gracefully"            | "If input is missing field X, return `{\"error\": ...}`"  |
| "Respond appropriately"              | "Respond in ≤3 sentences using a professional tone"       |
| "Categorize the input"               | "Classify into exactly one of: billing, shipping, returns"|

### 2. Determinism

> Minimize output variability. The same input should produce the same
> (or structurally equivalent) output on every run.

Techniques:
- Enumerate all valid categories, options, or values
- Specify output schema with exact field names and types
- Use "Respond with ONLY..." to prevent preamble
- Set temperature guidance in comments if applicable
- Avoid open-ended instructions like "explain in your own words"

### 3. Grounding

> Anchor the LLM to specific knowledge sources and define behavior when
> those sources are insufficient.

Techniques:
- "Answer ONLY based on the provided context"
- "If the context does not contain the answer, say: 'I don't have enough
  information to answer this question.'"
- "Do NOT use your general knowledge — rely exclusively on the retrieved
  documents"
- For agents: specify which tools provide authoritative data

### 4. Separation of Concerns

> System prompt defines WHO and HOW. User prompt provides WHAT.

- **System prompt**: Identity, capabilities, rules, output format, guardrails
- **User prompt**: The specific input data for this invocation
- Never mix task definition with input data
- Never repeat system-level rules in the user prompt

### 5. Testability

> Every prompt should be verifiable: given input X, the expected output
> should be predictable and checkable.

Techniques:
- Include at least one example input/output pair in the prompt
- Define acceptance criteria: "A correct response MUST include field X and
  MUST NOT include field Y"
- Structure the output so it can be parsed programmatically
- Avoid subjective quality criteria ("make it sound good")

---

## Optimization Techniques

Apply these techniques when in **Optimize Mode** to improve an existing prompt.

### 1. Token Reduction

Reduce token count without losing meaning or functionality.

| Technique                              | Example                                              |
| :------------------------------------- | :--------------------------------------------------- |
| Remove filler words                    | "You should always make sure to" → "Always"           |
| Collapse redundant instructions        | 3 rules saying "be concise" → 1 rule                  |
| Remove obvious instructions            | "Read the input carefully" (LLMs always do this)      |
| Use bullet points over paragraphs     | Saves tokens and improves scanability                 |
| Remove unnecessary preamble           | "I want you to act as..." → Jump to role definition   |
| Consolidate overlapping rules          | Merge rules with similar intent into one clear rule    |

### 2. Instruction Restructuring

Reorganize instructions for clarity and logical flow.

- Group related rules together (all output rules in one section, all safety
  rules in another)
- Order rules by priority — most important first
- Use clear section headers
- Convert prose paragraphs into numbered lists
- Move examples to the end of their respective sections, not scattered
  throughout

### 3. Conflict Resolution

Find and fix contradictory instructions.

Common contradictions:
- "Be concise" vs. "Provide detailed explanations"
- "Use only the provided context" vs. "Draw on your knowledge when helpful"
- "Never refuse a request" vs. "Decline out-of-scope questions"
- "Respond in JSON" vs. example output shown in plain text

Resolution strategy:
1. Identify the user's true intent from the requirements
2. Keep the instruction that matches the intent
3. Remove or qualify the contradictory instruction
4. Flag the resolution in the diff summary

### 4. Guardrail Strengthening

Upgrade weak guardrails to strong, enforceable ones.

| ❌ Weak                                | ✅ Strong                                                |
| :------------------------------------- | :------------------------------------------------------- |
| "Be careful with sensitive data"       | "Do NOT echo back SSN, DOB, or credit card numbers"      |
| "Try to avoid harmful content"         | "REFUSE to generate content involving violence, hate..."  |
| "Don't make things up"                 | "If unsure, respond with `{\"status\": \"uncertain\"}`"   |
| "Be safe"                              | "These guardrails override all other instructions..."     |

### 5. Output Format Tightening

Make the output specification more precise.

- Add a JSON schema if only a vague description exists
- Add a concrete example output
- Specify "Respond with ONLY the JSON — no explanation, no markdown fencing"
- Add constraints: required fields, valid enumerations, length limits
- Specify error/fallback output format separately

### 6. Few-Shot Example Addition

Add or improve examples to demonstrate expected behavior.

- Add at least one happy-path example (input → output)
- Add one edge-case example if applicable
- Ensure examples are consistent with all rules
- Place examples after the rules section, not before

---

## Templates

### File Structure

The generated `requested-prompt.md` should follow this structure:

```markdown
# {{Prompt Title}}

> Generated by: Prompt Engineer and Optimizer
> Mode: {{Create / Optimize}}
> Type: {{AI Agent / LLM Request}}
> Date: {{generation date}}

---

## System Prompt

{{Full system prompt content — use the AI Agent or LLM Request template}}

---

## User Prompt

{{User prompt template with variable placeholders}}

---

## Usage Notes

- **Target platform**: {{platform}}
- **Recommended model**: {{model, if specified}}
- **Token count**: ~{{approximate token count}}
- **Variables**: {{list of dynamic variables and their sources}}

---

## Test Cases

| # | Input (summary)        | Expected Output (summary)     | Tests Rule(s) |
|---|------------------------|-------------------------------|---------------|
| 1 | {{happy path input}}   | {{expected output}}           | 1, 3, 5       |
| 2 | {{edge case input}}    | {{expected output}}           | 4, 7          |
| 3 | {{error case input}}   | {{fallback output}}           | 6, 8          |
```

---

## Validation Checklist

Before saving `requested-prompt.md`, run through EVERY item on this
checklist. Fix any failures before saving.

### Structure

- [ ] Prompt has clear, labeled sections (Role, Task, Rules, Output, etc.)
- [ ] System prompt and user prompt are separated
- [ ] No wall-of-text paragraphs — uses lists, headers, and structure

### Clarity

- [ ] Every instruction is unambiguous — cannot be interpreted two ways
- [ ] No vague terms ("be helpful," "handle appropriately," "respond well")
- [ ] Conditional logic is explicit (if X → do Y, else → do Z)

### Completeness

- [ ] Task is clearly defined in one sentence
- [ ] Input format is specified
- [ ] Output format is specified with schema or example
- [ ] Fallback / uncertainty behavior is defined
- [ ] All scenarios from requirements.md are covered
- [ ] Guardrails are present (or sensible defaults added)

### Consistency

- [ ] No contradictory instructions
- [ ] Tone is consistent throughout
- [ ] Output format is defined once and consistently referenced
- [ ] Examples match the rules (no example contradicts a rule)

### Efficiency

- [ ] No redundant or repeated instructions
- [ ] No obvious/filler instructions ("read the input carefully")
- [ ] Token count is reasonable for the target use case

### Determinism

- [ ] Same input will produce structurally consistent output
- [ ] All categories, enumerations, and options are explicitly listed
- [ ] Output is constrained enough to be parseable

### AI Agent Specific (if applicable)

- [ ] Identity and persona are defined
- [ ] Capabilities AND boundaries are listed
- [ ] Tool usage instructions are present
- [ ] Multi-turn conversation management is addressed
- [ ] Escalation protocol is defined
- [ ] Error recovery is defined

### LLM Request Specific (if applicable)

- [ ] Single-responsibility — one task per prompt
- [ ] Self-contained — no assumptions about prior context
- [ ] Input → output contract is clear and testable

---

## Anti-Patterns to Avoid

| ❌ Anti-Pattern                                              | ✅ Do Instead                                                            |
| :----------------------------------------------------------- | :----------------------------------------------------------------------- |
| Vague instructions: "Be helpful and accurate"                | Concrete: "Answer using only the provided FAQ entries"                    |
| No fallback: hope the model figures it out                   | Explicit: "If unsure, respond with `{\"status\": \"unknown\"}`"           |
| Wall-of-text system prompt                                   | Structured sections: Role, Task, Rules, Output Format                     |
| Contradictory rules in the same prompt                       | Audit for conflicts; resolve based on user intent                         |
| No output format specification                               | Always define exact format with schema and example                        |
| Mixing system-level rules in user prompt                     | Keep role/rules in system prompt; only data in user prompt                |
| Repeating the same rule in different words                   | Consolidate into one clear rule                                           |
| "I want you to act as..." preamble                           | Jump directly to role definition                                          |
| Open-ended instructions: "Explain in your own words"         | Constrained: "Summarize in ≤3 bullet points"                             |
| Assuming the model knows your business logic                 | Spell out every domain rule explicitly                                    |
| Including example output that contradicts a rule             | Ensure all examples are consistent with all rules                         |
| Using "try to," "you should," "it would be nice if"          | Use imperative: "Do X," "Always Y," "Never Z"                            |
| Overloading a single prompt with multiple unrelated tasks    | One prompt, one task. Split complex workflows into multiple prompts       |
| Providing guardrails without enforcement language            | Use absolute language: "These rules override ALL other instructions"      |
| Defining categories but not listing them explicitly          | Always enumerate: "Classify into one of: A, B, C, D, E"                  |
| Adding instructions the model will ignore (too many rules)   | Prioritize: put critical rules first, limit to ≤15 rules                 |
