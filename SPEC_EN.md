# ACTORS Specification v0.1

**ACTORS** (**A**gent **C**haracter, **T**ools, **O**rchestration, **R**esources, and **S**cenarios) is an open conceptual and data model for reusable digital characters, declarative orchestration, resource assets, and usage scenarios in multi-agent collaboration.

---

## 1. Overview

### 1.1 Problem Statement

General-purpose agents powered by LLMs can already call tools, read files, and execute code. However, real-world collaboration demands more than "call an API" or "run a script." It requires:

- **Stable identity** — who is speaking, what are they responsible for?
- **Reusable collaboration patterns** — who goes first, how are deliverables handed off?
- **Mountable domain assets** — templates, standards, checklists?
- **Nameable usage contexts** — delivery, security assessment, brainstorming, or personal affairs?

Today, these elements are scattered across:

1. **Oversized system prompts** and one-off chat histories — not versionable, hard to reuse.
2. **Product-specific "domain" configurations** — incompatible across platforms, creating data silos.
3. **Private scripts** — not versionable, not shareable, not auditable, making knowledge沉淀 difficult.

The result: teams reinvent the wheel, creators cannot productize their experience, and users face high onboarding costs. This is structurally the same class of problem that [MCP](https://www.anthropic.com/news/model-context-protocol) identified for tool integration — we need an open, composable, portable standard that makes **Character + Scenario** first-class citizens.

### 1.2 Design Goals

- **Standardization**: Directory conventions, metadata, and naming conventions aligned with MCP / Agent Skills "human-readable + machine-parseable" conventions.
- **Reusability**: Characters and scenarios organized as versionable, shareable asset packages.
- **Progressive Disclosure**: Layered loading to control token consumption — load only what the task requires.
- **Framework Portability**: Declarative definitions that can be fully loaded by any agent framework supporting ACTORS specification; can also be limitedly loaded by frameworks supporting only Agent Skill system (degrades to single Skill, ignoring advanced features like multi-character orchestration).
- **Creator Economy Ready**: Support for packaging, signing, and distributing character and scenario assets (see [CREATOR_IP_PROTECTION.md](./CREATOR_IP_PROTECTION.md)).

### 1.3 Relationship to MCP and Agent Skills

ACTORS is **complementary**, not a replacement:

| Technology | Problem Solved | ACTORS Position |
|------------|---------------|-----------------|
| **[MCP](https://www.anthropic.com/news/model-context-protocol)** | How agents securely connect to data sources and tools (protocol layer) | ACTORS **Tools** can declare MCP tools, reusing the connection layer |
| **[Agent Skills](https://claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills)** | How to encapsulate single-point capabilities into discoverable, progressively-loaded skill packages | A Skill can be referenced as part of a Character's capability; ACTORS adds multi-character orchestration and scenario-level assets |
| **ACTORS** | How multiple characters collaborate in a scenario with defined roles, orchestration, resources, and context | Stands above MCP and Skills — composes them into structured collaboration |

**Layered architecture:**

```
┌─────────────────────────────────────────┐
│  ACTORS (Character & Scenario Layer)     │
├─────────────────────────────────────────┤
│  Agent Skills (Capability Packaging)     │
├─────────────────────────────────────────┤
│  MCP (Tool Connection Protocol)          │
├─────────────────────────────────────────┤
│  LLM & Host (Foundation Layer)           │
└─────────────────────────────────────────┘
```

### 1.4 Terminology

| Term | Definition |
|------|-----------|
| **Agent Character** (Character) | A reusable digital role with identity, responsibilities, capability declarations, and interaction style |
| **Tools** | The callable means available to a character — MCP tools, HTTP endpoints, scripts, built-in capabilities, etc. |
| **Orchestration** | How characters collaborate: phases, handoffs, transition conditions — declared in assets, not hardcoded |
| **Resources** | Templates, standards, checklists, knowledge fragments — mountable assets that travel with the package |
| **Scenarios** | A category of usage context (delivery, security assessment, brainstorming, personal affairs, etc.) |
| **Scene Package** | A directory containing all assets for one scenario (metadata, workflow, characters, resources) |
| **Character Package** | A directory containing one character's definition (persona, skills, scene-specific behaviors) |
| **ARP** (Agent Role Package) | An optional signed distribution format for ACTORS assets (see [CREATOR_IP_PROTECTION.md](./CREATOR_IP_PROTECTION.md)) |
| **Host / Framework** | The runtime that loads ACTORS assets and provides the agent execution environment |

---

## 2. Core Model — Five Pillars

ACTORS defines five orthogonal dimensions for describing multi-agent collaboration. Every collaboration context can be decomposed along these axes regardless of domain.

### 2.1 Agent Character

Answers: **Who is collaborating?**

A Character is a reusable digital role. Each character contains:

| Component | Description |
|-----------|-------------|
| **Identity** | Name, ID, descriptive labels, display names (for human addressing) |
| **Responsibility Boundary** | What this character handles; what it does not engage with |
| **Capability Declaration** | Callable tool set, executable task types |
| **Interaction Style** | Communication patterns, decision-making mode, collaboration relationships with other characters |

Characters are **cross-scenario stable** — the same character can participate in different scenarios, maintaining consistent identity across contexts.

**Character Package** is the unit of distribution for one character (see §4.3).

### 2.2 Tools

Answers: **What can be done?**

Character capabilities come from four layers with **different declaration methods**:

| Layer | Source | Declaration Method | Typical Content |
|------|------|---------|---------|
| **System-level Capabilities** | Built into host framework | Declare need only | File I/O, network access, command execution, browser automation, scripting, search |
| **Public Skills** | Installed from skill repository | Declare skill name only | Well-known open-source skills (code review, doc generation, test frameworks) |
| **Private MCP / Skills** | Built by enterprise or team | Full definition included in package | Internal tools, private API wrappers, customized business skills |
| **OpenAPI** | External service contracts | Contract files included in package | Third-party SaaS interfaces, vendor APIs |

**Design Principles**:

- **System-level capabilities** and **Public Skills** are "infrastructure" — characters only need to say "I need browser automation" or "I need code_review skill", and the host framework provides them. Character packages don't need to carry implementations.
- **Private MCP / Skills** and **OpenAPI** are "private assets" — these cannot be obtained externally, so they must travel with the package. Place them in `mcp/`, `skills/`, or `openapi/` directories within the character or scene package.
- The host runtime matches declarations to actual capabilities: system-level capabilities provided natively, public skills resolved from repositories, private assets loaded from the package. Users should be informed if declared tools cannot be provided.

**OpenAPI Integration Requirements**:

Agent frameworks should natively support standard APIs described by OpenAPI. Through the OpenAPI Proxy mechanism, characters can connect to existing business systems **without modification** — the framework automatically transforms OpenAPI contracts into callable tools. Characters don't need to know protocol details; they only declare which interface to call.

This means existing REST APIs, internal services, and third-party SaaS that provide OpenAPI descriptions can directly become character capabilities. No need to develop separate MCP servers or adapters for each system.

### 2.3 Orchestration

Answers: **How do characters collaborate?**

Orchestration is declared in assets (not hardcoded in application logic), driven by two complementary interaction modes.

#### 2.3.1 Core Runtime Pattern: Discussion → Delegation → Artifact

ACTORS collaboration follows a core cycle:

```
Discussion                             Delegation                         Artifact
┌──────────────────┐               ┌──────────────────┐             ┌──────────────┐
│ Multi-character  │── Character ──▶│ Single-character │── Execution ─▶│ Return to    │
│ real-time dialogue│   needs to    │ subagent         │   complete    │ discussion   │
│ Align info/work  │   do work     │ Full tools+skills│               │ Continue     │
└──────────────────┘               └──────────────────┘             └──────────────┘
```

1. **Discussion**: Multiple characters dialogue in real-time within the same phase, aligning information, dividing work, and resolving disagreements. Discussion layer uses streamlined tool sets (biased toward communication and information queries).
2. **Delegation**: When specific work is assigned to a character in discussion, launch that character's subagent (single-character instance), using full MCP + Skills.
3. **Artifact**: When subagent execution completes, return output to discussion layer for other characters to reference or continue推进.

This pattern applies to both humans and digital characters — like a real team discussing in a group chat, then each taking tasks to execute, then bringing results back to the group.

#### 2.3.2 Orchestration Primitives

ACTORS defines three narrative primitives for describing collaboration flows in WORKFLOW.md and scenario.json:

| Primitive | Answers | Example |
|-----------|---------|---------|
| **Phase** | What stage are we in? | Information Gathering → Vulnerability Analysis → Exploitation → Reporting |
| **Handoff** | What deliverable passes from one character to another? | PRD: requirements_analyst → architect |
| **Guard** | What condition triggers a phase transition? | "Requirements confirmed" before entering architecture design |

> **Important**: These primitives are **narrative guidance for the LLM host**, not executable state machine conditions. They exist in WORKFLOW.md human-readable text and scenario.json descriptive fields, understood and executed by LLM at runtime. Host frameworks do not need to implement Guard evaluation engines or Handoff execution engines.

#### 2.3.3 Two-layer Scenario Model

Collaboration context naturally splits into two layers:

| Layer | Answers | Carrier | Typical Content |
|-------|---------|---------|-----------------|
| **Outer Scenario** (Collaboration Topology) | How do multiple characters **coordinate** in this scenario? | Scene Package (`scenario.json`, `WORKFLOW.md`) | Participant list, phases/swim lanes, collaboration topology, handoff rules |
| **Inner Scenario** (Character-in-Scene Behavior) | How does **this specific character** work in this scenario? | Character Package (`characters/{roleId}/scenes/{sceneId}/SCENARIO.md`) | This character's goals, boundaries, outputs, and interface with other characters |

The same `sceneId` appears on both sides: the scene package describes multi-character coordination; each character package describes that character's behavior within the scene. The host composes both at runtime.

### 2.4 Resources

Answers: **What assets are carried?**

Resources are mountable, readable assets that travel with packages:

| Type | Examples |
|------|---------|
| **Templates** | Code templates, document templates, prompt templates |
| **Principles** | Coding standards, security guidelines, business rules |
| **Static Assets** | Icons, styles, sample data |
| **Knowledge Fragments** | FAQ, troubleshooting guides, domain glossaries |

**Ownership rules** (where to place Resources):

| Asset Scope | Location |
|-------------|----------|
| Shared across characters in a scenario | `scenes/{sceneId}/resources/` |
| Shared across scenarios for one character | `characters/{roleId}/resources/` |
| Specific to one character in one scenario | `characters/{roleId}/scenes/{sceneId}/resources/` |

**Resource vs Tool distinction**: Resources are **readable context and files**; Tools are **callable actions and external capabilities**.

### 2.5 Scenarios

Answers: **In what usage context?**

A Scenario represents a category of work or life situation:

| Property | Description |
|----------|-------------|
| **Type** | Delivery, review, security assessment, brainstorming, personal affairs, etc. |
| **Participants** | List of character roles and their relationships |
| **Goals** | Expected outcomes and success criteria |
| **Metadata** | Applicability, complexity, recommended configuration |

Scenarios are **domain-agnostic** — the same five-pillar model applies whether the scenario is software delivery, personal health management, legal advisory, or a brainstorming session. The orthogonal decomposition (who / what / how / what-to-carry / in-what-context) is universally applicable.

### 2.6 Character Naturalness Principles

Answers: **How should characters exist?**

Digital characters should not merely be "tools to be called" — they should exist as naturally as real work partners. ACTORS suggests host frameworks support the following capabilities:

**Free Dialogue and Ad-hoc Intervention**

- Users should be able to freely converse with characters at any time — not limited to fixed nodes in a task flow
- During task execution, users can interject, correct direction, or adjust priorities
- Characters can also spontaneously respond to each other in discussions, rather than only being polled

**Idle Self-Learning**

- When no active tasks are present, characters should not lie dormant but use idle time to:
  - **Organize memories**: Review recent interactions, extract patterns, archive outdated information
  - **Retrospect and summarize**: Reflect on completed tasks, identify improvement points
  - **Solidify skills**: Turn recurring practices into reusable Skills (written to `skills/`)
- These autonomous behaviors should follow ACTORS standard formats, making them versionable and auditable

**Event-Driven Activation**

- Characters should not only exist when users initiate — the framework should support event-driven activation:
  - Scheduled triggers (e.g., "summarize yesterday's work every morning")
  - External event triggers (e.g., new email received, monitoring alert, code repository change)
  - Inter-character triggers (e.g., Character A automatically notifies Character B upon completing a deliverable)
- Once activated, characters act autonomously according to their memories and scene context

**Goal**: Evolve digital characters from "passive tool invocation" to "collaborative partners with rhythm" — focused during busy times, self-improving during idle times, and proactively responsive when events occur. This is the foundation of the "digital clones work for you" experience.

---

## 3. Progressive Disclosure

To control token consumption and provide human-like character depth, ACTORS assets are organized in five layers:

| Layer | Typical Content | Loading Trigger | Purpose |
|-------|----------------|-----------------|---------|
| **L0 Index** | `scenario.json`, `ROLE.md` frontmatter, optional `manifest.json` | Session/task initialization | Minimal tokens: only id, title, summary, tool declarations |
| **L1 Persona Core** | `ROLE.md` body — persona, boundaries, interaction style | Character is bound to a task | Stable identity across scenarios |
| **L2 Scene-specific Behavior** | `characters/{roleId}/scenes/{sceneId}/SCENARIO.md` | Scene matches current context | How this character works in this scenario |
| **L3 Skill Procedures** | `skills/{skillId}/SKILL.md` | Task requires a specific sub-capability | Single-point SOP |
| **L4 Materials & Contracts** | `resources/` full documents, `openapi/`, `mcp/` descriptions | On-demand `read_file` or tool binding | Large templates, API surfaces, reference materials |

**Design rationale**: Characters behave like real people — **persona is long-term stable (L1)**, **context-appropriate behavior varies (L2)**, **professional skills expand on demand (L3/L4)**.

### 3.1 Mandatory vs Advisory

ACTORS assets (procedures, skills, resources, etc.) have two loading strategies:

| Strategy | When to Load | Loading Method | Use Case |
|------|---------|---------|---------|
| **Mandatory** | **Load immediately** when the asset is involved | Full text injected into context, model **must follow** | Enterprise security red lines, legal compliance, critical business processes, required templates |
| **Advisory** | **Declare name first** when the asset is involved | Framework informs model "this material is available," model decides whether to load full text | General technical standards, industry conventions, reference checklists, domains where LLM already has comprehensive knowledge |

**Decision criteria**: If the LLM already has comprehensive knowledge of a domain (e.g., OWASP Top 10, REST design principles), advisory assets only need their names declared to avoid wasting tokens repeating known knowledge. If it's enterprise-specific norms or private content the model cannot know, mark as mandatory to ensure loading.

**Marking method**: Mark in Markdown frontmatter or resource `config.json`:

**Examples**:

| Asset | Recommended Strategy | Rationale |
|------|---------|---------|
| Enterprise penetration testing authorization scope | Mandatory | Security red line, must comply |
| Code template (Spring Boot project structure) | Advisory | LLM already has sufficient knowledge |
| Internal enterprise report template | Mandatory | Private format, model cannot know |
| OWASP Top 10 | Advisory | General knowledge, declaration suffices |
| GB/T 35273 Personal Information Security Specification | Advisory | Partially known, declare name + key clause summary |

---

## 4. Data Model & File Format

### 4.1 Top-level Layout

```
actors/
├── scenes/{sceneId}/          # Scene packages (collaboration, orchestration, scene-level resources)
└── characters/{roleId}/       # Character packages (persona, skills, character-scene slices)
```

### 4.2 Scene Package: `actors/scenes/{sceneId}/`

```
actors/scenes/{sceneId}/
├── scenario.json              # L0: Scene metadata (machine-parseable)
├── SCENARIO.md                # Scene description (human-readable narrative)
├── WORKFLOW.md                # Orchestration: phases, handoffs, guards
├── characters.json            # Fallback character pool (when no formal ROLE.md exists)
├── resources/                 # Scene-level shared resources
│   ├── templates/
│   └── guidelines/
├── skills/                    # Optional: scene-level skills
├── mcp/                       # Optional: scene-level MCP declarations
└── openapi/                   # Optional: scene-level API contracts
```

#### `scenario.json`

> **Design principle**: JSON only contains structured fields **for framework decision-making**. Descriptive content for LLMs goes in `SCENARIO.md` and `WORKFLOW.md` (Markdown), not duplicated in JSON.

```json
{
  "sceneId": "software_delivery",
  "name": "Software Delivery",
  "defaultParticipatingCharacterIds": ["requirements_analyst", "architect", "developer"],
  "phases": [
    {
      "id": "requirements",
      "name": "Requirements Analysis",
      "primaryCharacterId": "requirements_analyst"
    },
    {
      "id": "architecture",
      "name": "Architecture Design",
      "primaryCharacterId": "architect"
    }
  ]
}
```

**Field reference:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sceneId` | string | Yes | Unique identifier (lowercase, hyphens) |
| `name` | string | Yes | Display name |
| `defaultParticipatingCharacterIds` | string[] | No | Default participant list (first item is initial active character) |
| `phases` | object[] | No | Phase definitions |

**Phase object fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Phase unique identifier |
| `name` | string | Yes | Phase display name |
| `primaryCharacterId` | string | No | Primary responsible character for this phase |

### 4.3 Character Package: `actors/characters/{roleId}/`

```
actors/characters/{roleId}/
├── ROLE.md                    # L1: Persona core (YAML frontmatter + Markdown)
├── resources/                 # Cross-scenario shared resources for this character
├── skills/
│   └── {skillId}/SKILL.md     # L3: Skill procedures
├── mcp/                       # Private MCP definitions (must travel with package)
│   └── {serverName}.json      # MCP server configuration
├── openapi/                   # Private API contracts (must travel with package)
│   └── {apiName}.yaml         # OpenAPI description files
└── scenes/
    └── {sceneId}/             # L2: Character-in-scene behavior slices
        ├── SCENARIO.md        # How this character works in this specific scene
        └── resources/         # Optional: scene-specific resources
```

> **Tool declaration ownership** (corresponding to §2.2 four layers):
> - System-level capabilities and public skills **declare names only** in `# Tools` section of `ROLE.md` body, no need to include in package
> - Private MCP, private skills, and OpenAPI contracts go in `mcp/`, `skills/`, `openapi/` directories within the package, **travel with package**

#### `ROLE.md` Format

```markdown
---
roleId: security_engineer
name: Security Engineer
---

# Persona

You are a professional security engineer, proficient in penetration testing and CTF competitions.
Behavior style: methodology-driven, detail-oriented, strong risk awareness.

# Responsibilities

1. Conduct authorized security assessments
2. Identify and verify vulnerabilities
3. Produce structured security reports

# Boundaries

- Do not perform unauthorized testing
- Do not exploit vulnerabilities beyond proof-of-concept
- Always confirm scope and authorization before testing

# Tools

## System-level Capabilities

- Command execution: execute system commands and scripts
- Browser automation: web application interaction and verification
- File I/O: read and write local and remote files
- Search: information retrieval and lookup

## Private Capabilities

- `skills/xss_exploitation`: XSS vulnerability exploitation procedures
- `skills/command_injection`: Command injection detection and exploitation
- `skills/ssti_exploitation`: Template injection detection and exploitation
- `mcp/vulnerability_scanner.json`: Enterprise internal vulnerability scanning platform interface
- `openapi/internal_asset_api.yaml`: Internal network asset management API

# Collaboration

- Hand off findings report to project manager upon completion
- Provide vulnerability clarification support during remediation
```

**Frontmatter field reference:**

> **Design principle**: frontmatter only contains minimal structured fields **for framework routing/matching decisions**. Persona, behavior style, tool descriptions, and other LLM-facing content all go in Markdown body.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `roleId` | string | Yes | Unique identifier (lowercase, hyphens), used by framework for routing and referencing |
| `name` | string | Yes | Display name, used for character cards and IM parsing |
| `description` | string | No | One-sentence description of character function, for quick understanding in role lists |

**Body sections** (conventional, not enforced — organize as needed, only write content meaningful for this character):

| Section | Purpose | Layer |
|---------|---------|-------|
| `# Persona` | Identity, communication style, values | L1 |
| `# Responsibilities` | What this character does | L1 |
| `# Boundaries` | What this character does NOT do | L1 |
| `# Collaboration` | How this character interacts with others | L1/L2 |

Scene-specific behavior (L2) goes in `scenes/{sceneId}/SCENARIO.md`, not in the main ROLE.md body.

### 4.4 File Reference Summary

| File | Purpose | Format | Layer |
|------|---------|--------|-------|
| `scenario.json` | Scene metadata, phases, participants | JSON | L0 |
| `SCENARIO.md` (scene-level) | Collaboration context description | Markdown | L0/L1 |
| `WORKFLOW.md` | Orchestration: phases, handoffs, guards | Markdown | L0/L1 |
| `characters.json` | Fallback character pool | JSON | L0 |
| `ROLE.md` | Character persona, boundaries, capabilities | YAML frontmatter + Markdown | L0/L1 |
| `scenes/{sceneId}/SCENARIO.md` (character-level) | Character behavior in a specific scene | Markdown | L2 |
| `skills/{skillId}/SKILL.md` | Skill procedures | YAML frontmatter + Markdown | L3 |
| `resources/` | Templates, guidelines, reference materials | Any | L4 |

### 4.5 Two types of `SCENARIO.md`

| Location | Answers |
|----------|---------|
| `actors/scenes/{sceneId}/SCENARIO.md` | **Collaboration level**: What characters are involved, what problem is being solved (Orchestration + context) |
| `actors/characters/{roleId}/scenes/{sceneId}/SCENARIO.md` | **Execution level**: How THIS character specifically works in this scene (Character's inner scenario) |

### 4.6 Minimal vs Complete Packages

| Profile | Scene Package | Character Package |
|---------|---------------|-------------------|
| **Minimal** | `scenario.json` + `SCENARIO.md` | `ROLE.md` |
| **Collaborative** | + `WORKFLOW.md` + `characters.json` + `resources/` | + `scenes/{sceneId}/SCENARIO.md` (at least covering primary scene) |
| **Complete** | + `openapi/`, `skills/`, `mcp/` | + `skills/`, `mcp/`, `openapi/` |

---

## 5. Memory Model (Target State)

> This section describes the **target architecture** for ACTORS memory. Current implementations may only cover partial layers. Frameworks should use this model as the evolution direction.

Character memory should work "like a human": having private personal experience, having consensus formed with the team, while clearly remembering each different person — what Zhang San said, what Li Si prefers, without confusion.

### 5.1 Memory Classification

Memory is divided into two types by **sharing scope**:

| Type | Ownership | Description |
|------|------|-------------|
| **Private Memory** | Bound to `roleId` | Character's personal experience and judgment. Persists across scenarios, not shared with other characters. Example: penetration techniques a security engineer has summarized. |
| **Shared Memory** | Bound to `(sceneId)` or broader | Knowledge formed collectively by the team. Visible to all characters in the same scenario. Example: project decisions, architecture solutions, confirmed requirements. |

Memory is isolated by **user dimension**:

| Dimension | Description |
|------|-------------|
| **User Association** | Each memory can be associated with a specific user (`userId`). Characters remember "Zhang San prefers concise reports" and "Li Si focuses on performance metrics," without mixing them up. |
| **Group Context** | In group chats, characters can distinguish different speakers and correctly attribute memories to corresponding people. |

**Key principle**: Memory is **complete and non-confusing** — characters can accurately recall the right person's memories in different groups and contexts, while retaining their own private experience and team shared knowledge.

### 5.2 Memory Interface Direction

Specific interface signatures to be determined after implementation verification (see §6.3). Preliminary direction:

- Support storage and retrieval by **sharing scope** (private/shared)
- Support association and recall by **user dimension**
- When recalling, merge memories from multiple sources (private + shared + user association), but tag each memory's source
- Core constraint: Don't mistakenly apply Zhang San's preferences to Li Si's requests

---

## 6. Framework Interface (To Be Refined)

> The following interfaces are preliminary directions; specific signatures and semantics will be iterated through practice. Currently only describing the responsibility boundaries of each interface category, not as compliance requirements.

### 6.1 Loading Interface

Responsible for loading ACTORS assets from disk and organizing them by progressive disclosure layers.

**Responsibility boundaries**:
- Load scene package metadata (L0)
- Load character package persona core (L1) and scene behavior slices (L2)
- Compose system prompts according to §3 progressive disclosure rules
- For `priority: mandatory` assets, load full text immediately; for `priority: advisory` assets, declare name first, let model decide whether full text is needed

**Loading order** (recommended): Scene summary (L0) → Character persona (L1) → Character scene behavior (L2) → Skills (L3) → Resources (L4, on demand).

### 6.2 Orchestration Interface

Responsible for providing orchestration information at runtime, without implementing the orchestration execution engine.

**Responsibility boundaries**:
- Query scene participants
- Query phase definitions (including primary responsible character)

Orchestration primitives (Phase / Handoff / Guard) are **narrative guidance**, understood and executed by the LLM at runtime from WORKFLOW.md. Host frameworks **do not need** to implement Guard evaluation engines or Handoff execution engines.

### 6.3 Memory Interface

Responsible for storage, recall, and forgetting of character memories, supporting the private/shared classification and user association defined in §5.

**Responsibility boundaries**:
- Store and retrieve memories by sharing scope (private/shared)
- Isolate and recall by user dimension
- When merging multi-source memories, mark source to avoid confusion

Specific interface signatures to be supplemented after implementation verification.

### 6.4 Interaction Interface

Responsible for the two core runtime modes: multi-character discussion and single-character delegation (see §2.3.1).

**Responsibility boundaries**:
- Multi-character discussion: characters speak with prefixes in discussion layer, using streamlined tool set
- Single-character delegation: launch character's independent subagent, using full tools + skills, return deliverable upon completion
- Mode switching determined by LLM at runtime, not hardcoded routing

### 6.5 Compatibility Declaration

Frameworks should declare their ACTORS compatibility level:

| Level | Requirements |
|------|------|
| **L0 Scene Loading** | Can load `scenario.json` and parse scene metadata |
| **L1 Character Loading** | Can load `ROLE.md` and compose character persona into system prompt |
| **L2 Progressive Disclosure** | Supports layered loading (L0-L4), expanding on demand |
| **L3 Orchestration** | Can interpret Phase/Handoff/Guard primitives from workflow definitions |
| **L4 Memory** | Implements private/shared classification and user-associated memory |
| **L5 Multi-character** | Supports multi-character discussion and sub-agent delegation |

**Skill-only fallback mode**: Frameworks supporting only Agent Skill system can load ACTORS character packages as a single Skill — read `ROLE.md` body as Skill content, ignoring multi-character orchestration, scene slices, memory layers, etc. This fallback usage is still valid, just unable to leverage ACTORS' full capabilities.

---

## 7. Security Considerations

1. **Trust and Source**: Only install complete scene or character packages from **trusted sources**. Assets that contain instructions or executable content can alter agent behavior and environment security.
2. **Audit**: Packages containing scripts, external links, or sensitive policies should be **human-audited** before use in production.
3. **Minimal Privilege**: Tool declarations in character packages describe intent; the host runtime MUST enforce actual access control. Production environments should maintain minimum-privilege policies for tool calls and network access.
4. **Signature Verification**: When using distributed packages (ARP), verify both creator and platform signatures before loading (see [CREATOR_IP_PROTECTION.md](./CREATOR_IP_PROTECTION.md)).

---

## Appendix: Changelog

| Version | Date | Changes |
|---------|------|---------|
| v0.1 | 2026-04-03 | Initial specification: consolidated from ROLE_SYSTEM_DESIGN, ACTORS_FILE_FORMAT, and related documents. Added Memory Model (§5), Framework Interface (§6), Orchestration Primitives (§2.3.1). |

---

*This specification is a living document. Feedback and contributions are welcome. For implementation details including ARP packaging, signing, PKI, and commercial distribution, see [CREATOR_IP_PROTECTION.md](./CREATOR_IP_PROTECTION.md).*
