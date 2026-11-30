# Prompt Flow Pattern Examples

Syntax-verified Mermaid templates representing common LLM and AI Agent prompt
architectures. Adapt node labels directly to the wording of the analyzed prompt.

---

## Pattern 1: Classification & Routing Prompt

```mermaid
flowchart TD
    START(["Persona: Support Classifier"]) --> IN[/"Receive User Message"/]
    IN --> GUARD{{"Scope and Empty Input Check"}}
    GUARD -->|"Empty or Invalid"| ERR[/"Return Invalid Input JSON"/]
    GUARD -->|"Valid Text"| PARSE("Analyze Intent Signals")
    PARSE --> CLS{"Match Category?"}
    CLS -->|"Billing"| OUT_B[/"Output: billing"/]
    CLS -->|"Technical"| OUT_T[/"Output: technical"/]
    CLS -->|"Account"| OUT_A[/"Output: account"/]
    CLS -->|"Low Confidence / Other"| FB(["Output: unknown + confidence 0"])

    style START fill:#9b59b6,stroke:#8e44ad,color:#fff
    style IN fill:#3498db,stroke:#2980b9,color:#fff
    style GUARD fill:#e74c3c,stroke:#c0392b,color:#fff
    style ERR fill:#e74c3c,stroke:#c0392b,color:#fff
    style PARSE fill:#2ecc71,stroke:#27ae60,color:#fff
    style CLS fill:#f39c12,stroke:#e67e22,color:#fff
    style OUT_B fill:#3498db,stroke:#2980b9,color:#fff
    style OUT_T fill:#3498db,stroke:#2980b9,color:#fff
    style OUT_A fill:#3498db,stroke:#2980b9,color:#fff
    style FB fill:#95a5a6,stroke:#7f8c8d,color:#fff
```

---

## Pattern 2: Multi-Step LLM Reasoning & Grounding

```mermaid
flowchart TD
    START(["Persona: Grounded Q&A Analyst"]) --> IN[/"Query + Retrieved Context"/]
    IN --> S1("Step 1: Identify Key Entities")
    S1 --> S2("Step 2: Locate Supporting Facts")
    S2 --> CHK{"Context Sufficient?"}
    CHK -->|"Yes"| S3("Step 3: Synthesize Answer")
    CHK -->|"No"| FB(["Return Insufficient Context Fallback"])
    S3 --> GATE{{"No-Fabrication and Format Check"}}
    GATE -->|"Pass"| OUT[/"Return Grounded Response"/]
    GATE -->|"Unverified Claim Detected"| RETRY("Strip Unverified Claims")
    RETRY --> OUT

    style START fill:#9b59b6,stroke:#8e44ad,color:#fff
    style IN fill:#3498db,stroke:#2980b9,color:#fff
    style S1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style S2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style CHK fill:#f39c12,stroke:#e67e22,color:#fff
    style S3 fill:#2ecc71,stroke:#27ae60,color:#fff
    style FB fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style GATE fill:#e74c3c,stroke:#c0392b,color:#fff
    style RETRY fill:#f39c12,stroke:#e67e22,color:#fff
    style OUT fill:#3498db,stroke:#2980b9,color:#fff
```

---

## Pattern 3: Layered Guardrail Gate Flow

```mermaid
flowchart TD
    IN[/"Receive User Utterance"/] --> G1{{"PII and Credential Check"}}
    G1 -->|"Sensitive Data Exposed"| B1(["Mask PII and Warn"])
    G1 -->|"Clean"| G2{{"Topic Scope Check"}}
    G2 -->|"Out of Scope"| B2[/"Politely Redirect to Scope"/]
    G2 -->|"In Scope"| G3{{"Safety and Policy Check"}}
    G3 -->|"Policy Violation"| B3[/"Refuse Request Safely"/]
    G3 -->|"Safe"| PROC("Execute Core Prompt Task")
    PROC --> OUT[/"Return Final Response"/]

    style IN fill:#3498db,stroke:#2980b9,color:#fff
    style G1 fill:#e74c3c,stroke:#c0392b,color:#fff
    style B1 fill:#e74c3c,stroke:#c0392b,color:#fff
    style G2 fill:#e74c3c,stroke:#c0392b,color:#fff
    style B2 fill:#f39c12,stroke:#e67e22,color:#fff
    style G3 fill:#e74c3c,stroke:#c0392b,color:#fff
    style B3 fill:#e74c3c,stroke:#c0392b,color:#fff
    style PROC fill:#2ecc71,stroke:#27ae60,color:#fff
    style OUT fill:#3498db,stroke:#2980b9,color:#fff
```

---

## Pattern 4: Fallback, Clarification & Escalation Flow

```mermaid
flowchart TD
    IN[/"User Request + History"/] --> UND{"Request Understood?"}
    UND -->|"Clear & Complete"| PROC("Execute Task")
    UND -->|"Ambiguous"| ATT{"Retry Count Below 2?"}
    ATT -->|"Yes"| CLARIFY[/"Ask One Clarifying Question"/]
    ATT -->|"No (Max Retries)"| ESC(["Transfer to Human Agent"])
    UND -->|"Explicit Human Request"| ESC
    PROC --> CONF{"Confidence High?"}
    CONF -->|"Yes"| OUT[/"Deliver Direct Response"/]
    CONF -->|"No / Tool Failed"| ESC

    style IN fill:#3498db,stroke:#2980b9,color:#fff
    style UND fill:#f39c12,stroke:#e67e22,color:#fff
    style PROC fill:#2ecc71,stroke:#27ae60,color:#fff
    style ATT fill:#f39c12,stroke:#e67e22,color:#fff
    style CLARIFY fill:#f39c12,stroke:#e67e22,color:#fff
    style ESC fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style CONF fill:#f39c12,stroke:#e67e22,color:#fff
    style OUT fill:#3498db,stroke:#2980b9,color:#fff
```

---

## Pattern 5: Multi-Turn AI Agent / Tool-Use Flow (Voice/Chat)

```mermaid
flowchart TD
    subgraph ROLE["Role and Channel"]
        START(["Agent: Banking Voice Specialist"])
    end

    subgraph INTAKE["Turn Intake & State"]
        IN[/"Utterance + context.history"/] --> SLOT{"Required Slots Present?"}
    end

    subgraph TOOLS["Tool Execution"]
        SLOT -->|"Missing Slot"| ASK("Ask for One Missing Slot")
        SLOT -->|"All Slots Confirmed"| TOOL{{"Call Account Lookup API"}}
        TOOL -->|"API Success"| ANS("Draft Answer from Tool Data")
        TOOL -->|"API Error"| ESC(["Escalate with Handoff Summary"])
    end

    subgraph OUTPUT["Channel Formatting"]
        ANS --> TTS{{"Voice TTS Check: Plain Sentences Only"}}
        TTS -->|"Compliant"| OUT[/"Speak Response (Max 3 Sentences)"/]
        ASK --> OUT
    end

    START --> IN

    style START fill:#9b59b6,stroke:#8e44ad,color:#fff
    style IN fill:#3498db,stroke:#2980b9,color:#fff
    style SLOT fill:#f39c12,stroke:#e67e22,color:#fff
    style ASK fill:#f39c12,stroke:#e67e22,color:#fff
    style TOOL fill:#e74c3c,stroke:#c0392b,color:#fff
    style ANS fill:#2ecc71,stroke:#27ae60,color:#fff
    style ESC fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style TTS fill:#e74c3c,stroke:#c0392b,color:#fff
    style OUT fill:#3498db,stroke:#2980b9,color:#fff
```

