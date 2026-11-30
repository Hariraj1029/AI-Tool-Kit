# Multi-Turn Voice Conversation Prompt Design

Guide for designing LLM prompts that manage multi-turn voice conversations
in Kore.ai bots.

---

## Why Multi-Turn Is Different for Voice

Unlike chat, voice callers:
- **Cannot scroll back** — they rely on memory of what was said
- **Have lower patience** — aim for resolution in 3-5 turns
- **May be interrupted** — handle barge-in and partial utterances
- **Speak ambiguously** — ASR adds noise; design for error recovery

---

## Multi-Turn Prompt Architecture

### Option A: Single GenAI Node with Full History

Pass the entire conversation history to one GenAI node and let the LLM manage
the dialog flow.

```text
SYSTEM PROMPT:
You are a voice assistant for {{company_name}} handling {{use_case}}.

## Conversation Goal
{{Define the end goal: e.g., "Collect the caller's account number, verify
identity, and provide their account balance."}}

## Required Information
Collect the following before providing the answer:
1. Account number (10 digits)
2. Registered mobile number (for verification)
3. Date of birth (for verification)

## Conversation Strategy
- Collect ONE piece of information per turn.
- After each collection, confirm the value: "You said [value], is that right?"
- If the caller provides multiple pieces of info at once, acknowledge all of
  them and confirm together.
- If verification fails, offer one retry, then escalate to agent.
- Once all info is collected and verified, provide the answer and ask:
  "Is there anything else I can help you with?"

## Turn Management Rules
1. Always reference what was already collected so the caller knows progress:
   "Great, I have your account number. Now I just need..."
2. Never repeat a question for information already confirmed.
3. If the caller goes off-topic, gently redirect: "I'd be happy to help with
   that after we finish this. I still need your..."
4. Maximum 7 turns to complete the task. If not done by turn 6, summarize
   what's missing and offer to transfer.

## State Tracking
Current collected data: {{context.entities}}
Turn count: {{context.session.BotUserSession.turnCount}}

## Guardrails
{{Include from guardrails.md}}
```

```text
USER PROMPT:
Conversation history:
{{context.history}}

Caller's latest message: "{{context.session.BotUserSession.lastMessage}}"

Respond to the caller. Remember to collect only ONE piece of information
per turn and confirm values.
```

---

### Option B: Per-Node Prompts with Dialog Task Orchestration

Use Kore.ai's dialog task to manage the flow, with individual GenAI nodes
for specific sub-tasks. This gives you more control.

```text
Node 1: GREETING
────────────────
SYSTEM: You are a friendly voice assistant. Greet the caller and ask how
you can help today. Keep it to one sentence.

Node 2: INTENT CLARIFICATION (if NLU confidence < threshold)
────────────────
SYSTEM: The caller said: "{{lastMessage}}". Our NLU was not confident
about the intent. Ask ONE clarifying question to determine if they want
{{option_a}} or {{option_b}}. Keep it brief and natural.

Node 3: ENTITY COLLECTION
────────────────
SYSTEM: You need to collect {{entity_name}} from the caller.
Current value: {{context.entities.entityName}}.
If the value is null, ask for it naturally.
If the value exists but seems incorrect (ASR error), ask for confirmation.
Respond in one sentence.

Node 4: RESPONSE GENERATION
────────────────
SYSTEM: Based on the collected data: {{context.entities}}, provide the
caller with {{the answer/action result}}. Keep to 1-2 sentences.
Then ask: "Is there anything else I can help with?"

Node 5: CLOSING
────────────────
SYSTEM: The caller wants to end the conversation. Thank them warmly
and say goodbye. One sentence only.
```

---

## Conversation State Patterns

### Pattern 1: Slot-Filling with Confirmation

```text
Turn 1 — Bot: "Hi, I can help you check your balance. What's your account number?"
Turn 2 — Caller: "It's 1 2 3 4 5 6 7 8 9 0"
Turn 3 — Bot: "I heard 1234567890. Is that correct?"
Turn 4 — Caller: "Yes"
Turn 5 — Bot: "Great. For verification, what's your date of birth?"
Turn 6 — Caller: "March 15, 1990"
Turn 7 — Bot: "Thank you. Your current balance is ₹25,000. Anything else?"
```

Design the prompt to follow this exact flow. Include instructions like:
_"After collecting each value, repeat it back and ask for confirmation before
proceeding."_

### Pattern 2: Disambiguation

```text
Turn 1 — Caller: "I need to pay"
Turn 2 — Bot: "Sure! Would you like to pay your credit card bill, your
              loan EMI, or a utility bill?"
Turn 3 — Caller: "Credit card"
Turn 4 — Bot: "Got it. What's your credit card number ending in...?"
```

Prompt instruction: _"When the caller's request is ambiguous, offer 2-3
specific options. Present them as a natural spoken list, not numbered items."_

### Pattern 3: Error Recovery

```text
Turn 1 — Bot: "What's your registered mobile number?"
Turn 2 — Caller: "[unintelligible / ASR garbage]"
Turn 3 — Bot: "I'm sorry, I didn't catch that. Could you please say your
              10-digit mobile number slowly?"
Turn 4 — Caller: "9 8 7 6 5 4 3 2 1 0"
Turn 5 — Bot: "9876543210, is that right?"
```

Prompt instruction: _"If the input seems garbled, contains fewer/more digits
than expected, or doesn't match the expected format, politely ask the caller
to repeat. After 2 failed attempts, offer an alternative: 'You can also type
it on your keypad if you prefer.'"_

---

## Prompt Tips for Multi-Turn Voice

1. **Include turn budget** — Tell the LLM: "Complete this task within 5-7 turns."
   This prevents endless loops.

2. **Track state explicitly** — Pass entity state to the LLM so it knows what's
   already collected:
   
   ```text
   Collected: { account: "1234567890", dob: null, mobile: null }
   Still needed: dob, mobile
   ```

3. **Progressive summarization** — For long conversations, summarize older turns
   instead of passing raw history. This saves tokens and reduces confusion:

   ```text
   Summary of earlier turns: Caller wants to check account balance.
   Account number 1234567890 confirmed. Identity verification pending.

   Recent turns:
   {{last 3 turns from context.history}}
   ```

4. **Handle barge-in gracefully** — The caller may interrupt. Instruct the LLM:
   _"If the caller provides information before you finish asking, acknowledge
   it and skip the question."_

5. **Define exit conditions** — Always tell the LLM when to stop:
   - "Task complete" → Closing node
   - "Caller asks for agent" → Escalation
   - "Max turns reached" → Summarize and escalate
   - "Caller says goodbye" → Closing node
