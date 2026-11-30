# Mermaid Visual Conventions & Syntax Rules

Standards for **Prompt to Visual Explanation** ensuring every generated diagram
is visually consistent, readable, and guaranteed to render cleanly.

---

## 1. Supported Diagram Types

| Type | Syntax | When to Use |
| :--- | :--- | :--- |
| Top-down flowchart | `flowchart TD` | Default for prompts, decision trees, and guardrail gates |
| Left-right flowchart | `flowchart LR` | Linear multi-stage pipelines or wide parallel classifications |
| Sequence diagram | `sequenceDiagram` | Multi-turn conversations, user ↔ agent ↔ tool interactions |
| State diagram | `stateDiagram-v2` | Explicit slot-filling or conversation state transitions |

> [!WARNING]
> Never use unsupported diagram types (`timeline`, `journey`, `mindmap`, `gantt`,
> `pie`) — they fail to render in many Markdown viewers.

---

## 2. Color Coding Palette

Apply `style` directives consistently at the bottom of each flowchart:

| Semantic Role | Hex Fill / Stroke / Text | Mermaid Directive |
| :--- | :--- | :--- |
| **Role / Persona** | `#9b59b6` / `#8e44ad` / `#fff` | `style ID fill:#9b59b6,stroke:#8e44ad,color:#fff` |
| **Inputs & Outputs** | `#3498db` / `#2980b9` / `#fff` | `style ID fill:#3498db,stroke:#2980b9,color:#fff` |
| **Happy Path / Process** | `#2ecc71` / `#27ae60` / `#fff` | `style ID fill:#2ecc71,stroke:#27ae60,color:#fff` |
| **Decisions / Edge Cases** | `#f39c12` / `#e67e22` / `#fff` | `style ID fill:#f39c12,stroke:#e67e22,color:#fff` |
| **Guardrails / Refusals** | `#e74c3c` / `#c0392b` / `#fff` | `style ID fill:#e74c3c,stroke:#c0392b,color:#fff` |
| **Fallback / Escalation** | `#95a5a6` / `#7f8c8d` / `#fff` | `style ID fill:#95a5a6,stroke:#7f8c8d,color:#fff` |

---

## 3. Node Shape Conventions

| Semantic Meaning | Shape | Mermaid Syntax (Quoted Safe) |
| :--- | :--- | :--- |
| **Processing Step / Action** | Rounded Rectangle | `S1("Step 1: Parse request")` |
| **Decision / Condition** | Diamond | `D1{"Intent identified?"}` |
| **Input / Output Payload** | Parallelogram | `I1[/"User Message + Context"/]` |
| **Guardrail / Hard Gate** | Hexagon | `G1{{"PII & Scope Check"}}` |
| **Start / End / Fallback** | Stadium (Pill) | `F1(["Transfer to Human Agent"])` |
| **Reusable Sub-Flow** | Subroutine | `SUB1[["Run Verification Flow"]]` |

---

## 4. Subgraph Grouping

Group related logic into clear subgraphs (quote subgraph titles containing
spaces or special characters):

- `ROLE["Role and Persona"]`
- `INPUT["Input and Context"]`
- `GUARDRAILS["Guardrails and Safety Gates"]`
- `CORE["Core Reasoning and Decisions"]`
- `FALLBACK["Fallback and Escalation"]`
- `OUTPUT["Response Formatting"]`

---

## 5. Multi-Diagram Splitting Strategy

Keep each single diagram under **25–30 nodes** and max path depth under **10
nodes**. When a complex prompt exceeds this:

1. **Overview Diagram**: High-level stages using subroutine nodes (`[["..."]]`)
   showing how inputs route into scenarios and guardrails.
2. **Scenario / Section Detail Diagrams**: Dedicated flowcharts for complex
   branches (e.g., `## Detail: Verification & Retry Logic`).
3. *(Optional for Agents)* **Multi-Turn Sequence Diagram**: Pair the flowchart
   with a `sequenceDiagram` showing `User → Agent → Tool → Agent → User` turn
   order.

---

## 6. Strict Syntax Safety Checklist

1. **Always double-quote labels with special characters**: Parentheses, colons,
   brackets, pipes, slashes, `?`, `&`, `#` inside unquoted shapes cause Mermaid
   syntax errors. Write `A("Check: card (last 4)")`, NOT `A(Check: card (last 4))`.
2. **Zero HTML tags**: Never use `<br>`, `<b>`, `<i>`, `<span>`, etc. Keep
   labels single-line and concise (≤40 characters). Put rich detail in Breakdown
   Notes.
3. **Simple alphanumeric IDs**: Use `START`, `G1`, `D_SCOPE`, `OUT_ERR` — never
   spaces or punctuation in node IDs.
4. **Label every branch**: All outgoing edges from a diamond or guardrail gate
   must carry descriptive labels (`-->|"Ambiguous input"|`).
5. **Fencing inside Markdown**: When documenting Markdown containing Mermaid
   blocks, wrap the outer example in four backticks (` ````markdown `) so inner
   triple backticks do not close early.
