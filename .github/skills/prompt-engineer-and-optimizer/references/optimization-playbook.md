# Prompt Optimization Playbook

Use this playbook whenever **Mode = Optimize**. Preserve the original intent
and required functionality while systematically improving clarity, reliability,
guardrails, descriptions, and token efficiency.

---

## 1. Six-Axis Audit Rubric

Evaluate the existing prompt (plus Agent/Tool Descriptions if **AI Agent**)
against all six axes and prioritize findings (`P0` Critical → `P2` Minor):

| Axis | Diagnostic Questions |
| :--- | :--- |
| **1. Structure & Attention** | Are system/user concerns separated? Are critical rules at the top/bottom rather than buried mid-prompt? Are walls of text broken into clear sections? |
| **2. Clarity & Specificity** | Are vague directives (`"be helpful"`, `"handle appropriately"`) replaced with measurable rules? Are conditionals explicit (`If X → Y, else → Z`)? |
| **3. Consistency & Conflicts** | Do any instructions, tone statements, or few-shot examples contradict each other? Is the output format defined once consistently? |
| **4. Routing & Descriptions** *(AI Agent)* | Do agent/tool descriptions clearly state positive triggers, negative triggers (`Do NOT use when...`), and prerequisites to prevent misrouting? |
| **5. Completeness & Guardrails** | Are fallback paths, edge cases, grounding (`"ONLY from context"`), PII protection, and escalation rules enforced with absolute language? |
| **6. Determinism & Token Efficiency** | Are categories enumerated? Are redundant rules, filler phrases (`"You should make sure to always"`), and obvious LLM truisms eliminated? |

---

## 2. Eight Core Optimization Techniques

1. **Token Reduction Without Semantic Loss**: Strip conversational filler
   (`"I want you to act as..."`, `"Remember to carefully read..."`) and merge
   duplicate rules into single authoritative statements.
2. **Instruction Restructuring**: Organize into crisp sections (`Identity`,
   `Rules`, `Scenarios`, `Output Format`, `Guardrails`, `Fallback/Escalation`).
   Put highest-priority constraints first and non-negotiable guardrails last.
3. **Conflict Resolution**: Eliminate contradictory requirements using
   `requirements.md` as the source of truth; explicitly specify rule precedence
   when exceptions exist.
4. **Agent & Tool Description Sharpening** *(AI Agent)*: Rewrite vague
   descriptions into structured `Purpose + Use when + Do NOT use when` clauses
   so orchestrators route accurately.
5. **Constraint & Guardrail Hardening**: Upgrade soft modals (`"try to"`,
   `"if possible"`, `"avoid"`) to enforceable imperatives (`MUST`, `NEVER`,
   `DO NOT`) and add explicit override clauses on safety/PII rules.
6. **Output Contract Tightening**: Replace prose format descriptions with exact
   schemas, allowed enum lists, length caps, or voice TTS-safe rules (`"plain
   spoken sentences, no markdown/bullets/URLs"`).
7. **Fallback & Recovery Formalization**: Define exact outputs/behaviors for
   missing context, malformed inputs, low confidence, and max retry limits.
8. **Few-Shot Alignment**: Ensure every example strictly obeys all rules
   (especially channel format, JSON validity, and tone); add an edge-case
   example if ambiguity persists.

---

## 3. Optimization Diff Summary Template

Present this alongside `requested-prompt.md` in Optimize Mode:

```markdown
## Optimization Report

### Audit Summary
- **Mode / Target**: Optimize — <AI Agent / LLM Request>
- **Estimated Tokens**: ~<before> → ~<after> (<delta%>)
- **Issues Resolved**: <P0 count> critical, <P1 count> high, <P2 count> minor

### Key Changes

| # | Area | Technique Applied | Before | After | Why It Improves Behaviour |
| :- | :--- | :--- | :--- | :--- | :--- |
| 1 | <section/line> | <technique> | "<short quote>" | "<short quote>" | <impact on accuracy/routing/tokens> |
```

