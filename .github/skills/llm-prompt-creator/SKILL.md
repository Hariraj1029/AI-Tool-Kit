---
name: llm-prompt-creator
description: >-
  Generates high-quality, production-ready LLM prompts for any platform or use
  case. Use when the user asks to create, write, improve, review, or
  troubleshoot system prompts, user prompts, or instruction templates for
  chatbots, voice bots, agentic systems, GenAI nodes, RAG pipelines, AI
  assistants, or any LLM-powered application. This skill MUST gather detailed
  requirements from the user before generating any prompt. Also covers prompt
  templates for summarization, classification, entity extraction, rewriting,
  guardrails, and multi-turn conversation design.
---

# LLM Prompt Creator

Generate high-quality, production-ready LLM prompts tailored to the user's
exact use case — for any platform (Kore.ai Artemis, AI for Service, OpenAI,
Google Gemini, Anthropic Claude, custom pipelines, or any LLM-powered system).

> **CRITICAL RULE**: NEVER jump straight into prompt generation. ALWAYS complete
> the Requirements Gathering phase first. The quality of the prompt depends
> entirely on how well you understand what the user needs.

---

## Phase 1: Requirements Gathering (MANDATORY)

Before writing a single line of prompt, you MUST ask the user the following
questions. Present them in a natural conversational flow — do not dump all
questions at once. Start with the essential questions (Group A), then ask
the refinement questions (Group B) based on the answers.

### Group A — Essential Questions (Always Ask)

Ask these questions first. Do not proceed to prompt generation until all of
Group A is answered.

#### 1. Purpose & Task Definition
> "What is the exact job of this prompt? What should the LLM do when it
> receives this prompt?"

Understand the core task: Is it classification, extraction, generation,
summarization, rewriting, reasoning, decision-making, conversational dialog,
code generation, or something else?

#### 2. Input & Output Specification
> "What is the input data the prompt will receive, and what should the output
> look like? Do you need a specific format (plain text, JSON, XML, CSV,
> single word, etc.)?"

Clarify:
- What data gets passed in the user/input section of the prompt
- Whether the output is structured (JSON, table) or unstructured (free text)
- Any field names, keys, or schema the output must follow
- Maximum/minimum output length constraints

#### 3. Fallback & Uncertainty Handling
> "How should the model respond when it doesn't have enough context, the input
> is ambiguous, or the question is outside scope?"

Options to present:
- Return a specific fallback message (get the exact wording)
- Return a structured error/null response
- Ask a clarifying question
- Escalate to a human / trigger a handoff
- Refuse to answer and explain why

#### 4. Dos and Don'ts (Behavioral Rules)
> "What are the specific dos and don'ts for this prompt? What must the model
> always do, and what must it never do?"

Probe for:
- Mandatory behaviors (always confirm, always cite sources, always be concise)
- Prohibited behaviors (never make up data, never give medical/legal advice,
  never mention competitors, never use jargon)
- Tone and personality constraints
- Content restrictions

#### 5. Target Platform & Model
> "Where will this prompt run? (e.g., Kore.ai Artemis GenAI node, AI for
> Service Agent AI, OpenAI API, Gemini API, a custom RAG pipeline, etc.)
> And which model will it use if you know?"

This determines:
- Context variable syntax (Kore.ai `{{context.*}}`, custom `{variables}`, etc.)
- Token/length constraints
- Model-specific capabilities and limitations
- Platform-specific features (function calling, tools, structured output mode)

---

### Group B — Refinement Questions (Ask Based on Context)

After Group A, ask the RELEVANT follow-ups based on what you learned.
Skip questions that don't apply.

#### 6. Persona & Tone
> "Should the LLM adopt a specific persona or tone? (e.g., professional
> customer service agent, friendly assistant, technical expert, empathetic
> counselor)"

If the user says "just professional" or similar, don't over-probe. Move on.

#### 7. Context & Knowledge Sources
> "What context or knowledge will be provided to the LLM? (e.g., conversation
> history, retrieved documents, database records, API responses, user profile)"

This determines what goes in the user prompt section and how grounding
instructions should be written.

#### 8. Multi-Turn or Single-Turn
> "Is this a single-turn prompt (one input → one output) or part of a
> multi-turn conversation? If multi-turn, how should the model track state
> across turns?"

If multi-turn, refer to the
[Multi-Turn Voice Guide](./references/voice-multi-turn.md) for conversation
architecture patterns.

#### 9. Voice or Text Channel
> "Will the output be delivered as spoken voice (TTS), text chat, displayed
> in a UI, or used as internal data for another system?"

If voice: apply voice-specific rules (no markdown, concise, TTS-safe).
If internal/API: focus on structured output reliability.

#### 10. Examples & Edge Cases
> "Can you give me an example of a good input and the ideal output? And are
> there any tricky edge cases I should know about?"

Few-shot examples dramatically improve prompt quality. Always encourage the
user to provide at least one.

#### 11. Safety & Compliance
> "Are there any safety, compliance, or regulatory requirements? (e.g., PII
> handling, HIPAA, GDPR, financial regulations, content moderation)"

If yes, incorporate from the [Guardrails Reference](./references/guardrails.md).

#### 12. Evaluation Criteria
> "How will you judge whether this prompt is working well? What does success
> look like, and what would a failure look like?"

This helps write validation instructions and self-check criteria into the
prompt itself.

---

### Gathering Strategy

Follow this flow — adapt naturally based on the conversation:

```text
Start → Ask Q1 (Purpose) → Ask Q2 (Input/Output) → Ask Q3 (Fallback)
  → Ask Q4 (Dos/Don'ts) → Ask Q5 (Platform)
  → [Based on answers, pick relevant questions from Q6-Q12]
  → Summarize understanding back to user
  → Get confirmation → Proceed to Phase 2
```

**Rules for gathering:**

- Ask 2-3 questions at a time maximum — don't overwhelm the user.
- If the user provides a detailed brief upfront that already answers several
  questions, acknowledge what you understood and only ask what's missing.
- If the user says "just generate it" or seems impatient, ask at minimum Q1,
  Q2, and Q3 — then proceed with sensible defaults and note your assumptions.
- Always **summarize your understanding** back to the user before generating
  the prompt. Example:

  > "Here's what I understand:
  > - **Task**: Classify customer support emails into 5 categories
  > - **Input**: Raw email text; **Output**: JSON with category and confidence
  > - **Fallback**: Return `{"category": "unknown", "confidence": 0}`
  > - **Rules**: Never hallucinate categories; only use the 5 defined ones
  > - **Platform**: Kore.ai Artemis GenAI node
  >
  > Does this look right, or would you like to adjust anything?"

---

## Phase 2: Prompt Generation

Once requirements are confirmed, generate the prompt using the structure below.
Adapt the template based on the target platform.

### Universal Prompt Template

```text
SYSTEM PROMPT:
──────────────────────────────────────────
{{persona_statement}}

## Role
{{Role definition — who is the LLM, what expertise does it have}}

## Task
{{Exact task description from Q1 — be specific and unambiguous}}

## Input Description
{{What the LLM will receive in the user message — from Q2}}

## Rules
{{Numbered list of dos and don'ts from Q4, plus:}}
1. {{Mandatory behavior 1}}
2. {{Mandatory behavior 2}}
3. {{Prohibited behavior 1 — frame as "Do NOT..."}}
4. {{Prohibited behavior 2}}

## Output Format
{{Exact format specification from Q2 — include schema if JSON}}
{{Include an example output if the user provided one in Q10}}

## Handling Uncertainty
{{Fallback behavior from Q3}}

## Guardrails
{{Safety and compliance rules from Q11, or sensible defaults}}
──────────────────────────────────────────

USER PROMPT:
──────────────────────────────────────────
{{Dynamic input section — reference platform-specific variables or
describe what data gets inserted here}}

{{The specific instruction for this invocation}}
──────────────────────────────────────────
```

### Platform-Specific Adaptations

#### Kore.ai Artemis (XO Platform)

- Use Kore.ai context variables: `{{context.session.*}}`,
  `{{context.entities.*}}`, `{{context.history}}`
- For voice channels: add _"Respond in plain spoken language. No markdown,
  bullets, numbering, URLs, or special characters."_
- Match output format to what downstream nodes (script, service, message) expect
- See [Kore.ai Context Variables](#quick-reference-koreai-context-variables)

#### Kore.ai AI for Service (Agent AI)

- **Auto-Assist**: Frame as "suggest a response the agent can send"
- **Coaching**: Frame as advisory — "suggest what the agent should do next"
- Always include: _"This suggestion is for the human agent's review. Do not
  address the customer directly."_

#### OpenAI / Gemini / Claude / Generic API

- Use standard `{variable}` placeholder syntax
- Leverage model-specific features if applicable (e.g., JSON mode, tool use)
- Note token limits for the target model

#### Custom / RAG Pipeline

- Include instructions for handling retrieved context chunks
- Add grounding instructions: "Answer ONLY based on the provided context"
- Define behavior when no relevant context is retrieved

---

## Phase 3: Review & Refine

After generating the prompt, always:

1. **Present the full prompt** to the user with clear `SYSTEM PROMPT` and
   `USER PROMPT` sections.

2. **Run through the validation checklist:**
   - [ ] Task is clearly and unambiguously defined
   - [ ] Input/output format is explicitly specified
   - [ ] Fallback behavior is defined for edge cases
   - [ ] Dos and don'ts are concrete (not vague like "be helpful")
   - [ ] No contradictory instructions
   - [ ] Voice-safe if targeting voice channel (no markdown/special chars)
   - [ ] Guardrails present if handling sensitive data
   - [ ] Length is reasonable (system prompt ideally under 500 tokens for
         voice, up to 1500 for complex text use cases)
   - [ ] Example output included if the user provided one

3. **Ask for feedback:**
   > "Here's the prompt. Would you like to adjust anything — the tone, add
   > more rules, change the output format, or add example inputs/outputs?"

4. **Iterate** until the user is satisfied.

---

## Quick Reference: Kore.ai Context Variables

Use these when the target platform is Kore.ai:

| Variable                                        | Description                          |
| :---------------------------------------------- | :----------------------------------- |
| `context.session.BotUserSession.lastMessage`    | The caller's latest utterance        |
| `context.entities.<entityName>`                 | Extracted entity values              |
| `context.history`                               | Conversation history array           |
| `context.session.BotUserSession.channel`        | Current channel (voice, chat, etc.)  |
| `context.session.UserContext.customData`        | Custom metadata passed from channel  |
| `context.intent`                                | Detected intent name                 |
| `context.session.BotUserSession.lastUserInput`  | Raw user input before NLU            |

---

## Prompt Category Templates

For common use cases, refer to the ready-made templates in the `examples/`
directory. Use these as starting points after the requirements gathering phase:

| Category           | Template                                              |
| :----------------- | :---------------------------------------------------- |
| Summarization      | [examples/summarization.md](./examples/summarization.md)    |
| Classification     | [examples/classification.md](./examples/classification.md)  |
| Extraction         | [examples/extraction.md](./examples/extraction.md)          |
| Rewriting          | [examples/rewriting.md](./examples/rewriting.md)            |

For guardrails and safety patterns:
[references/guardrails.md](./references/guardrails.md)

For multi-turn voice conversation design:
[references/voice-multi-turn.md](./references/voice-multi-turn.md)

---

## Core Principles

Apply these universally to every prompt you generate:

1. **Specificity Over Vagueness** — "Classify into one of these 5 categories"
   beats "categorize the input". Concrete instructions produce consistent output.
2. **Determinism** — Use constraints and explicit formatting rules to minimize
   output variability across runs.
3. **Grounding** — Always instruct the LLM on what knowledge sources to use
   and what to do when those sources are insufficient.
4. **Separation of Concerns** — System prompt defines WHO and HOW; User prompt
   provides WHAT (the input data for this specific invocation).
5. **Testability** — Every prompt should be verifiable: given input X, the
   expected output should be predictable and checkable.

---

## Anti-Patterns to Avoid

| ❌ Don't                                        | ✅ Do Instead                                          |
| :---------------------------------------------- | :----------------------------------------------------- |
| Vague: "Be helpful and accurate"                | Specific: "Answer using only the provided FAQ entries"  |
| No fallback: hope the model figures it out      | Explicit: "If unsure, respond with {defined fallback}"  |
| Giant wall of text in system prompt              | Structured sections: Role, Task, Rules, Output Format  |
| "Respond with a bulleted list" (for voice)      | "Respond in a single concise sentence"                  |
| Contradictory rules in the same prompt          | Review for conflicts before finalizing                  |
| No output format specification                  | Always define exact expected format with example        |
| Skipping requirements gathering                  | Always ask before generating — garbage in, garbage out  |

| Assuming the model knows your business logic    | Spell out every domain rule explicitly                  |
| Skipping requirements gathering                  | Always ask before generating — garbage in, garbage out  |
