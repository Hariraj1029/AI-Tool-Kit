# Failure Patterns & Kore.ai Artemis Diagnostics

Reference guide for **Artemis Prompt Analyzer** Steps 3 and 4. Use these
patterns to diagnose why an LLM or Kore.ai Artemis prompt behaved unexpectedly.

---

## 1. Core Prompt Failure Categories

| Category | Mechanism | Common Symptoms in Response | Diagnostic Check |
| :--- | :--- | :--- | :--- |
| **Contradictory Instructions** | Two rules cannot both be satisfied simultaneously | Model drops one rule silently, alternates formats, or hedges | Pairwise check `always`/`never`, format vs. style rules |
| **Ambiguous Instruction** | Phrase supports multiple valid interpretations | Output takes unintended angle, tone, or scope | Look for subjective terms (`"appropriate"`, `"clear"`, `"short"`) |
| **Weak / Soft Modality** | Suggestive wording (`"try to"`, `"if possible"`) loses to competing priors | Rule works sometimes, ignored under complex inputs | Scan for weak verbs vs. strict `MUST` / `NEVER` |
| **Missing Instruction (Default Prior)** | Prompt omits a rule, so RLHF/training defaults take over | Unwanted greetings, markdown in voice, disclaimers, guessing | Identify where rule *should* sit (System Rules / Fallback) |
| **Ordering / Attention Decay** | Critical rule buried in middle of long context; later instruction wins | Model follows prompt intro & ending, ignores middle rule | Check primacy (top), recency (bottom), and user-turn overrides |
| **Over-Constraining** | Too many competing rules (>12–15 hard constraints) or impossible targets | Garbled output, dropped rules, rigid refusal | Count simultaneous constraints; test feasibility |
| **Context Dilution** | Large retrieved chunks / history drown out core instructions | Model answers based on context tone/format rather than rules | Measure instruction-to-context token ratio |
| **Example–Rule Mismatch** | Few-shot examples contradict written instructions | Output mimics examples while violating stated rules | Compare every few-shot output against every rule |
| **Structural / Delimiter Breakage** | Broken XML/JSON/Markdown allows user/context text to look like instructions | Prompt injection, skipped sections, malformed schema | Verify balanced tags/fences and clear data delimiters |
| **Unclear Knowledge Boundaries** | Grounding not constrained exclusively to provided context | Hallucinated facts, external trivia mixed into domain answers | Look for explicit `"Use ONLY..."` + unknown fallback |

---

## 2. Kore.ai Artemis & LLM API Diagnostic Checklist

When analyzing prompts from **Kore.ai Artemis (XO Platform)**, **AI for Service
(Agent AI)**, or raw **JSON LLM API payloads**, check these platform-specific
root causes:

### Template & Context Variable Issues

- **Unresolved placeholders**: Literal `{{context.entities.x}}`, `undefined`,
  `null`, or empty string injected into the prompt causes the LLM to hallucinate
  values or misinterpret missing user data.
- **Stale conversation history**: `{{context.history}}` includes prior assistant
  turns that violate a newly added rule; in-context learning causes the model to
  repeat its own previous pattern despite updated system rules.

### Voice vs. Chat Channel Mismatches

- **Markdown / formatting leakage in TTS**: System prompt omits explicit negative
  rules (`"No markdown, bullets, asterisks, URLs, or numbered lists"`), or
  includes markdown-formatted examples that the LLM mimics in voice output.
- **Overly verbose voice responses**: Missing sentence/word limit, or competing
  instruction like `"Explain thoroughly"` overriding voice conciseness.

### AI Agent & Tool-Using Diagnostics

- **Wrong agent or tool selected**: Agent/tool description is overly broad or
  overlaps with another tool, lacks negative triggers (`"Do NOT use when..."`),
  or omits required parameter constraints.
- **Agent AI (Auto-Assist) speaking directly to customer**: Prompt says `"Answer
  the customer"` instead of `"Draft a suggested response for the human agent"`.
- **Premature or missed escalation**: Trigger conditions are subjective (`"if
  frustrated"`) rather than concrete (`"2 consecutive negative turns or explicit
  request for a human"`).

### API Request Payload Parameters (JSON Requests)

- **`system` vs. `user` role inversion**: Instructions placed in the `user`
  message carry lower authority or collide with user input.
- **`temperature` / `top_p` too high**: Causes non-deterministic format drift
  or creative hallucination on strict extraction/classification tasks.
- **`max_tokens` truncation**: Output cuts off mid-JSON or mid-sentence due to
  token cap rather than prompt wording.
- **`response_format` vs. prompt mismatch**: Prompt asks for conversational
  explanation while API enforces `json_object`, or schema keys differ.

