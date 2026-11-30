---
name: prompt-to-visual-explanation
description: >
  Converts LLM prompts into rich visual explanations using Mermaid diagrams.
  Decomposes every element of a prompt — role definitions, task instructions,
  decision branches, guardrails, fallback behaviors, input/output flows, and
  edge cases — into clear, color-coded flowcharts and diagrams that reveal
  exactly how an LLM reasons about and generates its response. The output is a
  standalone `visual-explanation.md` file placed alongside the input prompt,
  ready for review and sharing.
---

# Prompt to Visual Explanation

This skill takes an LLM prompt file as input and produces a visual explanation
of its logic, structure, and decision flow using Mermaid diagrams. The goal is
to make the prompt's behavior immediately understandable to anyone — developers,
reviewers, stakeholders — without reading the raw prompt text line by line.

---

## When to Use This Skill

- A user wants to understand how a complex prompt works.
- A user wants to document or review a prompt's logic visually.
- A user says "visualize this prompt", "explain this prompt visually",
  "show me how this prompt flows", or similar.
- A user wants to audit decision branches, guardrails, or fallback paths in a
  prompt.

## When NOT to Use This Skill

- The user wants to *write* or *improve* a prompt (use prompt-engineering
  skills instead).
- The input is not an LLM prompt (e.g., it is source code, data, or
  documentation).
- The user wants a runtime trace or token-level visualization of an actual LLM
  inference run.

---

## Step-by-Step Procedure

### Step 1 — Input Collection

1. Ask the user for the **file path** of the prompt they want to visualize.
   - Example: *"Please provide the path to the prompt file you'd like me to
     visualize."*
2. Read the file contents in full. If the file is very large (>500 lines),
   confirm with the user before proceeding.
3. Identify the file's parent directory — the output file will be written there.

### Step 2 — Deep Prompt Understanding

Read **every line** of the prompt file. Do not skim or summarize. Systematically
extract the following elements. For each element found, note the line range(s)
it comes from.

#### 2.1 Role / Persona Definition

- What role or persona is the LLM told to adopt?
- Are there explicit identity statements ("You are a …")?
- Are there behavioral modifiers ("Be concise", "Use formal language")?

#### 2.2 Task Definition

- What is the LLM being asked to do?
- Is there a single task or multiple tasks/subtasks?
- Are the tasks sequential, parallel, or conditional?

#### 2.3 Decision Branches

Map out **every** conditional path:

- Explicit if/else or when/then conditions.
- Implicit branches ("If the user asks about X, do Y; otherwise do Z").
- Multi-way branches (classifications, categorizations, routing).
- Nested conditions (decisions inside decisions).

#### 2.4 Input → Processing → Output Flows

- What inputs does the prompt expect (user query, context, data, files)?
- What processing steps are described (extract, analyze, classify, format)?
- What outputs are produced (text, JSON, list, table, code)?
- Are there intermediate outputs that feed into later steps?

#### 2.5 Guardrails and Constraints

- What is the LLM told **not** to do?
- Are there safety checks, content filters, or topic restrictions?
- Are there format constraints (max length, required fields, schema)?
- Are there scope boundaries ("Only answer questions about …")?

#### 2.6 Fallback Behaviors

- What happens when the LLM cannot fulfill the request?
- Are there default responses, escalation paths, or error messages?
- What happens with ambiguous, incomplete, or out-of-scope input?

#### 2.7 Scenarios and Cases

- Are there explicitly listed scenarios or examples?
- Are there edge cases or special cases called out?
- Are there different user types or input categories that trigger different
  flows?

### Step 3 — Visual Generation

Create a file named **`visual-explanation.md`** in the **same directory** as the
input prompt file. Do not place it anywhere else.

### Step 4 — Visual Content

Populate `visual-explanation.md` with the content described in the
[Output File Format](#output-file-format) section below.

---

## Prompt Decomposition Framework

Use this framework to systematically break any prompt into visual components.
Every prompt, regardless of complexity, can be decomposed into these layers:

### Layer 1 — The Skeleton

Identify the **primary flow**: Input → Core Processing → Output. This is the
backbone of your diagram.

```
User Input → [Role Activation] → [Task Execution] → Final Output
```

### Layer 2 — The Branches

Overlay **decision points** onto the skeleton. Every condition in the prompt
becomes a diamond node that splits the flow.

Questions to ask:
- "Does the prompt say 'if … then …'?"
- "Are there different categories of input that lead to different behavior?"
- "Are there checks that gate whether processing continues?"

### Layer 3 — The Guardrails

Add **constraint checkpoints** as hexagonal nodes. These are gates that the
flow must pass through. They can block, redirect, or modify the flow.

Questions to ask:
- "What is the LLM told to refuse or avoid?"
- "Are there validation steps before output?"
- "Are there safety or policy checks?"

### Layer 4 — The Fallbacks

Add **fallback paths** branching off from decision points and guardrails. These
show what happens when the happy path cannot be followed.

Questions to ask:
- "What does the prompt say to do when it can't answer?"
- "Are there default or generic responses?"
- "Is there an escalation or handoff path?"

### Layer 5 — The Details

Add **subgraphs** to group related logic. Add notes and annotations. Refine
node labels to be specific and clear.

---

## Mermaid Diagram Guidelines

### Diagram Types

Use only these supported diagram types:

| Type | Syntax | When to Use |
|---|---|---|
| Top-down flowchart | `flowchart TD` | Default for most prompts. Best for sequential and branching flows. |
| Left-right flowchart | `flowchart LR` | When the flow is more linear/pipeline-like. |
| Sequence diagram | `sequenceDiagram` | When the prompt describes multi-turn interactions or conversations. |
| State diagram | `stateDiagram-v2` | When the prompt describes states and transitions (e.g., conversation state management). |

> **Do NOT use** any other diagram types (timeline, gantt, pie, mindmap, etc.).
> They are not reliably supported.

### Color Coding Conventions

Apply consistent color coding using Mermaid `style` directives:

| Color | Hex | Meaning | Example |
|---|---|---|---|
| **Green** | `#2ecc71` (fill), `#27ae60` (stroke) | Happy path / success flow | Successful classification, valid output |
| **Orange** | `#f39c12` (fill), `#e67e22` (stroke) | Edge cases / special handling | Ambiguous input, partial match |
| **Red** | `#e74c3c` (fill), `#c0392b` (stroke) | Guardrails / blocks / refusals | Safety block, out-of-scope refusal |
| **Blue** | `#3498db` (fill), `#2980b9` (stroke) | Inputs and outputs | User query, final response |
| **Gray** | `#95a5a6` (fill), `#7f8c8d` (stroke) | Fallback / default paths | Default response, escalation |
| **Purple** | `#9b59b6` (fill), `#8e44ad` (stroke) | Role / persona definition | "You are a customer support agent" |

Apply styles at the end of the diagram:

```mermaid
flowchart TD
    A[/User Input/] --> B{Valid?}
    B -->|Yes| C[Process]
    B -->|No| D[Reject]

    style A fill:#3498db,stroke:#2980b9,color:#fff
    style C fill:#2ecc71,stroke:#27ae60,color:#fff
    style D fill:#e74c3c,stroke:#c0392b,color:#fff
```

### Node Shape Conventions

| Shape | Mermaid Syntax | Use For |
|---|---|---|
| Rounded rectangle | `A(Process step)` | Processing steps, actions, transformations |
| Diamond | `A{Decision?}` | Decision points, conditions, branches |
| Parallelogram | `A[/Input or Output/]` | Inputs (user query, data) and outputs (response, result) |
| Hexagon | `A{{Guardrail}}` | Guardrails, constraints, safety checks |
| Stadium/pill | `A([Fallback])` | Fallback actions, default behaviors |
| Rectangle | `A[State or Label]` | General labels, intermediate states |
| Subroutine | `A[[Sub-process]]` | Reusable sub-processes, function calls |
| Circle | `A((Start/End))` | Start and end points |

### Subgraph Grouping

Group related nodes into subgraphs for clarity. Use these standard group names
when applicable:

```mermaid
flowchart TD
    subgraph ROLE["🎭 Role & Persona"]
        R1[Adopt persona]
        R2[Set tone and style]
    end

    subgraph INTAKE["📥 Input Processing"]
        I1[/Receive user input/]
        I2{Input valid?}
    end

    subgraph TASK["⚙️ Core Task"]
        T1[Step 1]
        T2[Step 2]
    end

    subgraph GUARDRAILS["🛡️ Guardrails"]
        G1{{Safety check}}
        G2{{Scope check}}
    end

    subgraph FALLBACK["🔄 Fallback"]
        F1([Default response])
        F2([Escalate])
    end

    subgraph OUTPUT["📤 Output"]
        O1[/Final Response/]
    end
```

### Mermaid Syntax Rules (Avoid Errors)

Follow these rules strictly to avoid rendering failures:

1. **Quote labels containing special characters.** If a label contains
   parentheses, brackets, colons, quotes, pipes, or other special characters,
   wrap the entire label in double quotes:
   ```
   A["Process (step 1)"]
   B["Check: is input valid?"]
   ```

2. **Do NOT use HTML tags** in node labels. No `<br>`, `<b>`, `<i>`, etc.
   Use line breaks via the Mermaid-native approach if needed, or keep labels
   on one line.

3. **Keep node IDs simple.** Use short alphanumeric IDs (`A`, `B1`, `check1`).
   Avoid special characters in IDs.

4. **Escape or avoid problematic characters.** Characters like `#`, `&`, `<`,
   `>` in labels should be quoted or avoided.

5. **Use `---` (triple dash) for bold links** only. For normal links, use
   `-->`, `-.->` (dotted), or `==>` (thick).

6. **Maximum diagram complexity.** If a single diagram would have more than
   ~40 nodes, split it into multiple diagrams with clear labels for how they
   connect. Prefer clarity over completeness in a single diagram.

7. **Test node connections.** Every node should be connected to at least one
   other node. No orphan nodes.

---

## Common Prompt Patterns and Their Visual Representations

### Pattern 1 — Classification Prompt

A prompt that categorizes input into one of several classes.

```mermaid
flowchart TD
    INPUT[/User Message/] --> PARSE(Parse and understand input)
    PARSE --> CLASSIFY{Classify input}

    CLASSIFY -->|Category A| HA(Handle Category A)
    CLASSIFY -->|Category B| HB(Handle Category B)
    CLASSIFY -->|Category C| HC(Handle Category C)
    CLASSIFY -->|Unknown| FALLBACK([Ask for clarification])

    HA --> FORMAT(Format response)
    HB --> FORMAT
    HC --> FORMAT
    FALLBACK --> OUTPUT[/Response/]
    FORMAT --> OUTPUT

    style INPUT fill:#3498db,stroke:#2980b9,color:#fff
    style HA fill:#2ecc71,stroke:#27ae60,color:#fff
    style HB fill:#2ecc71,stroke:#27ae60,color:#fff
    style HC fill:#2ecc71,stroke:#27ae60,color:#fff
    style FALLBACK fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style OUTPUT fill:#3498db,stroke:#2980b9,color:#fff
```

### Pattern 2 — Multi-Step Reasoning Prompt

A prompt that chains multiple reasoning steps.

```mermaid
flowchart TD
    INPUT[/User Query/] --> S1(Step 1: Extract key entities)
    S1 --> S2(Step 2: Analyze relationships)
    S2 --> S3(Step 3: Synthesize findings)
    S3 --> VALIDATE{Output valid?}

    VALIDATE -->|Yes| FORMAT(Format final answer)
    VALIDATE -->|No| RETRY(Retry with refined approach)
    RETRY --> S2

    FORMAT --> OUTPUT[/Final Answer/]

    style INPUT fill:#3498db,stroke:#2980b9,color:#fff
    style S1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style S2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style S3 fill:#2ecc71,stroke:#27ae60,color:#fff
    style RETRY fill:#f39c12,stroke:#e67e22,color:#fff
    style OUTPUT fill:#3498db,stroke:#2980b9,color:#fff
```

### Pattern 3 — Guardrail / Safety Check Flow

A prompt with safety and policy gates.

```mermaid
flowchart TD
    INPUT[/User Input/] --> G1{{Content safety check}}

    G1 -->|Safe| G2{{Scope check}}
    G1 -->|Unsafe| BLOCK[/"⛔ Refuse: Safety violation"/]

    G2 -->|In scope| PROCESS(Process request)
    G2 -->|Out of scope| REDIRECT[/"↩️ Redirect: Out of scope"/]

    PROCESS --> G3{{Output validation}}

    G3 -->|Valid| OUTPUT[/Response/]
    G3 -->|Invalid| SANITIZE(Sanitize output)
    SANITIZE --> OUTPUT

    style INPUT fill:#3498db,stroke:#2980b9,color:#fff
    style G1 fill:#e74c3c,stroke:#c0392b,color:#fff
    style G2 fill:#e74c3c,stroke:#c0392b,color:#fff
    style G3 fill:#e74c3c,stroke:#c0392b,color:#fff
    style BLOCK fill:#e74c3c,stroke:#c0392b,color:#fff
    style REDIRECT fill:#f39c12,stroke:#e67e22,color:#fff
    style PROCESS fill:#2ecc71,stroke:#27ae60,color:#fff
    style SANITIZE fill:#f39c12,stroke:#e67e22,color:#fff
    style OUTPUT fill:#3498db,stroke:#2980b9,color:#fff
```

### Pattern 4 — Fallback Handling Flow

A prompt with graceful degradation paths.

```mermaid
flowchart TD
    INPUT[/User Request/] --> UNDERSTAND{Understood?}

    UNDERSTAND -->|Fully| PROCESS(Process normally)
    UNDERSTAND -->|Partially| CLARIFY(Ask clarifying questions)
    UNDERSTAND -->|Not at all| DEFAULT([Provide default guidance])

    CLARIFY --> RETRY[/Clarified Input/]
    RETRY --> UNDERSTAND

    PROCESS --> CONFIDENT{Confident in answer?}

    CONFIDENT -->|High| RESPOND[/Direct Response/]
    CONFIDENT -->|Medium| CAVEAT(Respond with caveats)
    CONFIDENT -->|Low| ESCALATE([Suggest alternatives or escalate])

    CAVEAT --> RESPOND
    ESCALATE --> RESPOND
    DEFAULT --> RESPOND

    style INPUT fill:#3498db,stroke:#2980b9,color:#fff
    style PROCESS fill:#2ecc71,stroke:#27ae60,color:#fff
    style CLARIFY fill:#f39c12,stroke:#e67e22,color:#fff
    style DEFAULT fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style CAVEAT fill:#f39c12,stroke:#e67e22,color:#fff
    style ESCALATE fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style RESPOND fill:#3498db,stroke:#2980b9,color:#fff
    style RETRY fill:#3498db,stroke:#2980b9,color:#fff
```

---

## Output File Format

The generated `visual-explanation.md` file **must** follow this structure:

### 1. Title

```markdown
# Visual Explanation: [Prompt Name or Summary]
```

Use a descriptive title derived from the prompt's purpose.

### 2. Brief Summary

A short paragraph (3-5 sentences) summarizing:
- What the prompt does (its purpose).
- Who it is for (its intended audience or use case).
- The key logic patterns present (classification, multi-step, guarded, etc.).

### 3. Mermaid Diagram(s)

One or more Mermaid diagrams that together cover the full logic of the prompt.

**Organization guidelines:**

- If the prompt is simple (fewer than ~20 logical nodes), use a **single
  diagram**.
- If the prompt is complex, split into multiple diagrams by logical section:
  - **Overview diagram**: High-level flow showing major stages.
  - **Detail diagrams**: One per major section (e.g., "Input Validation",
    "Core Logic", "Output Formatting").
- Each diagram should have a descriptive heading:
  ```markdown
  ## Overview Flow
  ```mermaid
  flowchart TD
      ...
  ```

  ## Input Validation Detail
  ```mermaid
  flowchart TD
      ...
  ```
  ```

### 4. Legend

A section at the end that explains the visual conventions used:

```markdown
## Legend

| Visual Element | Meaning |
|---|---|
| 🟢 Green nodes | Happy path / successful processing |
| 🟠 Orange nodes | Edge cases / special handling required |
| 🔴 Red nodes | Guardrails / safety blocks / refusals |
| 🔵 Blue nodes | Inputs and outputs |
| ⚪ Gray nodes | Fallback / default behavior |
| 🟣 Purple nodes | Role / persona definition |
| ◇ Diamond | Decision point |
| ▱ Parallelogram | Input or output |
| ⬡ Hexagon | Guardrail or constraint |
| ⊂ ⊃ Stadium | Fallback action |
```

Adjust the legend to include only the elements actually used in the diagram(s).

---

## Quality Checklist

Before writing the output file, verify:

- [ ] **Every line** of the input prompt has been accounted for in the
      decomposition.
- [ ] All decision branches are represented — no missing paths.
- [ ] All guardrails and constraints are shown as explicit checkpoints.
- [ ] All fallback behaviors are represented.
- [ ] Node labels are specific and meaningful (not generic like "Process" or
      "Check") — they should reflect the actual prompt language.
- [ ] Color coding is applied consistently per the conventions above.
- [ ] Node shapes follow the conventions above.
- [ ] Subgraphs group related logic clearly.
- [ ] The diagram is readable without referring back to the raw prompt.
- [ ] No orphan nodes (every node connects to at least one other).
- [ ] Labels with special characters are quoted.
- [ ] No HTML tags in labels.
- [ ] The legend matches the visual elements actually used.
- [ ] The output file is placed in the **same directory** as the input prompt
      file.

---

## Tips for High-Quality Visualizations

1. **Use the prompt's own language.** Node labels should echo the terminology
   used in the prompt itself — don't paraphrase into generic terms.

2. **Show the "why" behind decisions.** Edge labels on decision branches should
   explain the condition, not just say "Yes" or "No". For example:
   `-->|"User asks about pricing"| PricingFlow`.

3. **Don't over-simplify.** The whole point is to reveal the prompt's
   complexity. If a prompt has 8 branches, show all 8 — don't collapse them
   into 3.

4. **Don't over-complicate.** If a single diagram becomes too dense to read
   (~40+ nodes), split it. A clear set of connected diagrams is better than
   one unreadable diagram.

5. **Call out implicit logic.** Many prompts have unstated defaults ("if none
   of the above conditions match, the LLM will…"). Make these explicit in the
   diagram with gray fallback nodes.

6. **Annotate guardrails prominently.** Safety and constraint nodes should be
   visually distinct (red hexagons) and impossible to miss.

7. **Think like a reviewer.** The person reading the visual explanation is
   trying to answer: "What does this prompt do in every possible scenario?"
   Make sure the diagram answers that question completely.
