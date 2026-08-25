# Enterprise Language Agent — Technical Architecture

> A deterministic-first language transformation pipeline for consistent enterprise terminology, contextual wording, validation, and traceability

## 📝 Summary 
The Enterprise Language Agent is a reference architecture for transforming domain-correct text into consistent, organization-specific language without changing its meaning. It follows a deterministic-first approach: fixed terminology is handled by rules, contextual wording is resolved through structured metadata, and an LLM is only used when interpretation or reformulation is actually required.

The architecture combines Aho-Corasick based dictionary search, a Knowledge Graph for context-dependent rules, a constrained LLM, and a final deterministic validation layer. This keeps generative AI within clearly defined boundaries while improving consistency, traceability, and explainability.

Versioned language rules and structured replacement logs make the system maintainable and auditable. The result is an enterprise-ready approach for controlled language transformation where governance, consistency, and reliability are more important than unrestricted text generation.

## 📌 At a Glance

| | |
|---|---|
| **Goal** | Transform already-correct domain content into consistent enterprise language |
| **Input** | Text payload + structured context metadata |
| **Core approach** | Deterministic rules first, LLM only where interpretation is required |
| **Key components** | Aho-Corasick search tree, Knowledge Graph, LLM, deterministic validator |
| **Governance** | Stateless request processing, versioned language rules, read-only runtime access, replacement log |

---

## ✅ Key Takeaways

| # | Takeaway |
|---|---|
| **1** | Deterministic rules come before probabilistic generation |
| **2** | Aho-Corasick provides one efficient search index for all known terms |
| **3** | The Knowledge Graph resolves context-dependent language before the LLM is needed |
| **4** | The LLM is intentionally constrained to the smallest possible interpretation scope |
| **5** | Deterministic validation is the final authority before a response leaves the system |
| **6** | Versioned language rules and a replacement log provide traceability and governance |
| **7** | The architecture changes linguistic form only — not domain content |

---

## ❓ What

The **Enterprise Language Agent** is a technical architecture for transforming an already domain-correct response into wording that consistently follows enterprise-specific language rules.

The design assumes that the upstream system already provides the required business context. The agent therefore does **not** make domain decisions. It only decides how the existing content should be expressed.

The enterprise language dictionary contains three types of terms:

1. **Deterministic terms** — one fixed replacement exists.
2. **Context-dependent terms** — the correct replacement depends on metadata such as target audience, channel, or formality.
3. **Prohibited terms without a fixed replacement** — the wording must be reformulated according to a rule.

The central design principle is:

> **If a decision can be made deterministically, do not delegate it to an LLM.**

Only wording that genuinely requires interpretation reaches the language model. Every final response is validated before leaving the system boundary.

---

## 🤔 Why

A single LLM prompt could theoretically rewrite an entire response into the desired language style.

The problem is that this would make deterministic rules unnecessarily probabilistic.

For terminology such as a fixed replacement, the desired result is already known. Using an LLM for that decision would introduce variation where none is required.

The architecture therefore separates language processing into increasingly flexible stages:

- fixed terminology is handled by lookup rules,
- context-dependent wording is resolved from structured rules,
- an LLM is used only for remaining interpretation,
- a deterministic validator checks the complete result.

This reduces unnecessary LLM usage while increasing consistency, explainability, and auditability.

---

## 🛠️ How

### High-level architecture

```mermaid
flowchart LR
    FS["Layer 0<br/>Domain System<br/>(provides text + context)"]
    FS -->|Request + Metadata| API

    subgraph Agent["System Boundary: Enterprise Language Agent"]
        API["REST API"] --> L1["Layer 1<br/>Tree / Aho-Corasick"]
        L1 -->|deterministic rule| Replace["Direct Replacement"]
        L1 --> L2["Layer 2<br/>Context Resolution"]
        L2 --> KG["Knowledge Graph"]
        KG --> L3["Layer 3<br/>LLM"]
        L3 --> L4["Layer 4<br/>Validator"]
        Replace --> L4
        L2 --> L4
        L4 --> Out["Validated Response"]
    end

    Out -->|Response in enterprise language| FS
```

The system boundary starts at the REST API and ends with the validated response.

The upstream domain system supplies:

- the text payload,
- target audience,
- communication channel,
- formality level.

These values are treated as structured context metadata and are passed through the pipeline rather than being re-inferred in every layer.

### Example API Call

The upstream system sends the text together with the context required for language transformation:

```json
{
  "text": "An Employee creates a Support Ticket after a Failure.",
  "context": {
    "target_audience": "external",
    "channel": "service_portal",
    "formality": "professional"
  }
}
```

The payload contains the domain-correct text. The `context` object is metadata supplied by the calling system and is reused throughout the pipeline.

---

## 🧱 Processing Layers

| Layer | Responsibility | Mechanism | Deterministic? |
|---|---|---|---|
| **0** | Provide text and context | Payload + metadata | Outside agent boundary |
| **1** | Find and replace unambiguous terms | Aho-Corasick + dictionary lookup | ✅ Yes |
| **2** | Resolve context-dependent rules | Knowledge Graph | ✅ Yes, when a rule matches |
| **3** | Reformulate where interpretation is required | Constrained LLM | ⚠️ No |
| **4** | Validate the final response | Dictionary / rule validation | ✅ Yes |

The architecture deliberately moves from the most deterministic processing step to the least deterministic one.

---

## 🌳 Layer 1 — Dictionary Search with Aho-Corasick

All known dictionary terms are indexed in a search tree. In this example, `Support Ticket`, `Employee`, and `Failure` are indexed and linked to their corresponding dictionary entries.

Instead of scanning the text once for every dictionary entry, an **Aho-Corasick automaton** can find many terms in a single traversal of the input text.

```mermaid
graph LR
    Start((Start))

    Start --> S["s"]
    S --> U["u"]
    U --> P["p"]
    P --> P2["p"]
    P2 --> O["o"]
    O --> R["r"]
    R --> T["t"]
    T --> ST(("Support Ticket"))

    Start --> E["e"]
    E --> M["m"]
    M --> P3["p"]
    P3 --> L["l"]
    L --> O2["o"]
    O2 --> Y["y"]
    Y --> EE(("Employee"))

    Start --> F["f"]
    F --> A["a"]
    A --> I["i"]
    I --> L2["l"]
    L2 --> U2["u"]
    U2 --> R2["r"]
    R2 --> FE(("Failure"))

    ST -.-> W1["W-014<br/>deterministic"]
    EE -.-> W2["W-030<br/>contextual"]
    FE -.-> W3["W-201<br/>prohibited_without_replacement"]
```

The tree only answers:

> **Which known term appears where in the text?**

It does **not** decide how that term should be handled.

Each match points to a versioned dictionary entry containing the term type and its language rule.

### Dictionary entry model

```mermaid
classDiagram
    class DictionaryEntry {
        +id: string
        +term: string
        +type: TermType
        +replacement: string
        +contextRules: ContextRule[]
        +instruction: string
        +version: string
        +status: Status
    }

    class TermType {
        <<enumeration>>
        deterministic
        contextual
        prohibited_without_replacement
    }

    class ContextRule {
        +condition: string
        +replacement: string
    }

    class Status {
        <<enumeration>>
        active
        deprecated
    }

    DictionaryEntry --> TermType
    DictionaryEntry --> Status
    DictionaryEntry "1" --> "0..*" ContextRule
```

This allows all dictionary entries to share one search index while the downstream logic decides which processing layer is responsible.

---

## 🕸️ Layer 2 — Context Resolution with a Knowledge Graph

Context-dependent terms are resolved using the metadata supplied by Layer 0.

Instead of storing every rule as an isolated list, the design models terms, rules, conditions, replacements, and relationships as a **Knowledge Graph**.

Example:

```mermaid
graph LR
    Term((Employee))
    Term -- has_rule --> R1["Rule 1"]
    Term -- has_rule --> R2["Rule 2"]

    R1 -- if --> C1[["Target audience = external"]]
    R1 -- then --> E1((Team Member))

    R2 -- if --> C2[["Rule requires interpretation"]]
    R2 -- then --> LLM["Layer 3: LLM"]
```

The graph can resolve a rule directly whenever the current context provides a unique match, for example `Employee` → `Team Member` when `target audience = external`.

Only rules that cannot be applied mechanically continue to Layer 3.

---

## 🤖 Layer 3 — Constrained LLM

The LLM is intentionally **not** the first processing stage.

It is only used when:

- a context rule still requires interpretation,
- a prohibited term has no fixed replacement,
- sentence-level reformulation is necessary.

The model receives only the relevant rule and the required context.

Its scope is limited to language transformation:

> **Change the wording, not the meaning.**

This minimizes the area in which probabilistic generation can affect the result.

---

## ✅ Layer 4 — Deterministic Validation

Every output is validated before it leaves the system.

```mermaid
flowchart LR
    A["Candidate Response"] --> B{"Prohibited terms<br/>remaining?"}
    B -->|Yes| Fail["Violation"]
    B -->|No| C{"Required replacements<br/>completed?"}
    C -->|No| Fail
    C -->|Yes| D{"Dictionary rules<br/>satisfied?"}
    D -->|No| Fail
    D -->|Yes| Pass["Validation passed"]

    Fail --> Retry["Return to Layer 2 / 3<br/>with violation details"]
    Pass --> User["Deliver Response"]
```

The validator, rather than the LLM, provides the final consistency guarantee.

### Example API Response

Only a successfully validated result is returned to the calling system:

```json
{
  "text": "A Team Member creates a Service Request after an unexpected service interruption.",
  "validation": {
    "status": "passed"
  },
  "replacements": [
    {
      "term": "Support Ticket",
      "entry_id": "W-014",
      "type": "deterministic",
      "replacement": "Service Request",
      "layer": 1
    },
    {
      "term": "Employee",
      "entry_id": "W-030",
      "type": "contextual",
      "rule": "target audience = external",
      "replacement": "Team Member",
      "layer": 2
    },
    {
      "term": "Failure",
      "entry_id": "W-201",
      "type": "prohibited_without_replacement",
      "instruction": "reformulate according to the communication context",
      "replacement": "unexpected service interruption",
      "layer": 3
    }
  ]
}
```

The transformed `text` is the user-facing result. Validation status and replacement metadata remain structurally separate from the text itself.

---

## 🔀 Decision Flow

The complete processing path can be summarized as a decision tree:

```mermaid
flowchart LR
    A["Search text<br/>Aho-Corasick"] --> B{"Known term?"}

    B -->|No| V["Validate"]
    B -->|Yes| C{"Term type?"}

    C -->|Deterministic| D["Direct replacement"]

    C -->|Contextual| E["Resolve rule<br/>Knowledge Graph"]
    E --> F{"Rule directly<br/>applicable?"}
    F -->|Yes| G["Apply rule"]
    F -->|No| H["LLM reformulation"]

    C -->|Prohibited<br/>without replacement| H

    D --> V
    G --> V
    H --> V

    V -->|Pass| OK["Return response"]
    V -->|Fail| Retry["Retry Layer 2 / 3"]
```

Each stage decides only what the previous stage could not already decide.

---

## 🔎 Traceability

The API response contains a structured `replacements` log alongside the transformed text.

Each entry records which dictionary rule was applied, which layer handled the term, and — where relevant — which context rule or reformulation instruction was used. The log therefore remains separate from the user-facing `text`, while still being available to the calling system.

It can support:

- explainability,
- troubleshooting,
- language-rule analytics,
- governance,
- auditing.

---

## 🛡️ Governance & Security

The design treats governance as part of the architecture rather than as a separate AI layer.

### Stateless processing

The agent does not require persistent storage of request or response text.
Each request contains the metadata required for its own processing.

### Controlled rule ownership

The enterprise dictionary and Knowledge Graph are external, versioned rule sources.
The runtime pipeline has **read-only access**.
Changes are made through a separate maintenance process owned by the responsible language / communication team.

### REST API boundary

The architecture assumes a known upstream system calling the agent inside a private system-to-system environment.
The proposed design therefore keeps access control deliberately simple and uses an API key for the defined caller.

### LLM control

The LLM is:

- used only when required,
- narrowly instructed,
- supplied with structured context,
- followed by deterministic validation.

The system changes language rather than making decisions about individuals or altering the underlying domain content.

---

## ⚖️ Design Trade-offs

### Consistency vs. flexibility

More deterministic rules improve consistency but reduce linguistic variation.

### Performance vs. control

A multi-stage pipeline is more complex than a single prompt, but most requests can be handled without invoking the LLM.

### Maintainability vs. governance

A growing dictionary requires continuous maintenance, but central rule ownership prevents the model from inventing new enterprise language conventions.

### Completeness vs. safety

Unknown or ambiguous terms are handled conservatively rather than replaced based on uncertain assumptions.

---

## 🚧 Unknown Terms

If a term is unknown or no reliable rule can be applied, the design prefers a conservative fallback:

- leave the term unchanged, or
- reformulate it neutrally.

The event can then be logged as a candidate for a future dictionary entry.
This allows the rule base to evolve without allowing the LLM to silently create new language standards.
