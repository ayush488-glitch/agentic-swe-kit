# agentic-swe-kit

A complete AI-native software engineering operating system for developers, students,
and teams building production-grade systems.

Not a chatbot wrapper. Not a tutorial. A cognitive infrastructure system that
drives you through every engineering layer — from cognitive design to continuous
learning — invoking the right domain knowledge at the right phase.

---

## What's Inside

7 domain skills (routing layers over deep engineering knowledge):
  - engineering-mindset     Quality decisions, trade-offs, pragmatism
  - modular-architecture    Boundaries, dependency direction, SOLID, clean layers
  - production-readiness    Stability patterns, timeouts, circuit breakers, operability
  - distributed-systems     Consistency, fault tolerance, naming, coordination
  - security-engineering    Threat modeling, crypto, access control, privacy
  - data-systems-engineering Storage, replication, partitioning, transactions, streaming
  - llmops-ai-agents        Agent architecture, RAG, evaluation, observability, guardrails

1 master orchestrator skill (agentic-swe-master):
  - 20-phase production lifecycle covering everything from cognitive design to CI/CD
  - Diagnostic protocol that tells you which skills to load for any problem
  - Fast routing table for 17 known cross-domain problem patterns
  - 9 cross-domain core rules that apply regardless of domain
  - 7 anti-patterns with explicit fixes

7 wiki domains (hundreds of concept pages extracted from canonical engineering texts):
  - pragmatic-programmer
  - release-it
  - clean-architecture
  - distributed-systems
  - designing-data-intensive-applications
  - security-engineering
  - llmops-ai-agents

---

## Quick Install

  git clone https://github.com/ayushsingh/agentic-swe-kit
  cd agentic-swe-kit
  ./install.sh

Then restart your shell (or source your shell config).

Requirements: Hermes Agent (https://hermes-agent.nousresearch.com)
The skills are SKILL.md files compatible with Hermes skill loading.

---

## How It Works

### 1. You describe a problem to your agent

  "I want to build an AI SDR agent that finds leads, researches them,
   generates personalized outreach, and books meetings."

### 2. agentic-swe-master triggers automatically

Its trigger conditions match production AI project descriptions. The agent loads
the master skill without you having to ask.

### 3. Master skill runs the diagnostic

It asks itself 5 questions:
  - New project, extension, or incident?
  - AI/LLM components involved?
  - Distributed / multi-service?
  - Auth or sensitive data involved?
  - Which phase is the project in?

### 4. Phase routing begins

For a new AI system: start at Phase 0 (Cognitive Design). The master skill
tells you which domain skills to load at each phase. You work through the 20
phases as your project progresses.

For a known problem type: use the Fast Routing Table. "Security-sensitive data
pipeline" -> load data-systems-engineering + security-engineering + production-readiness.

### 5. Domain skills invoke wiki pages for depth

Each domain skill has a Concept Map. When you need depth on a specific concept
(e.g., Circuit Breaker, or Hybrid RAG retrieval), the skill tells you which wiki
page to read. Wiki pages are full concept extractions — not summaries.

### 6. Gates keep you from skipping critical layers

Every phase has a gate — a list of things that must be true before you move on.
You cannot skip Phase 9 (Evaluation) and claim a production-ready AI system.
The gates enforce the quality bar.

---

## The 20-Phase Production Lifecycle

Phase 0   Cognitive Design          What thinking should the system perform?
Phase 1   System Architecture       Boundaries, style, service graph
Phase 2   Frontend Engineering      Streaming UI, HITL, agent transparency
Phase 3   Backend & API             State machines, service modules
Phase 4   Workflow Orchestration    Topology, checkpointing, span-of-control
Phase 5   LLM & Reasoning           Model routing, structured outputs, context budget
Phase 6   Memory Architecture       Short/long-term, RAG, hybrid retrieval
Phase 7   Tooling & Sandboxing      Tool registry, permissions, sandboxing
Phase 8   Multi-Agent Systems       Roles, coordination, failure management
Phase 9   Evaluation Systems        Golden datasets, LLM-as-judge, regression gates
Phase 10  Observability             Traces, token cost, alerts, prompt inspection
Phase 11  Security Architecture     Threat model, prompt injection, Zero Trust
Phase 12  Reliability Engineering   Circuit breakers, idempotency, checkpointing
Phase 13  Infrastructure            Containers, queues, model serving, caching
Phase 14  Data Engineering          Pipelines, encoding, schema evolution
Phase 15  Governance & Compliance   Audit trails, GDPR/HIPAA, explainability
Phase 16  Economics                 Token cost attribution, routing efficiency
Phase 17  Developer Experience      Playgrounds, trace viewers, replay systems
Phase 18  CI/CD for AI              Prompt versioning, eval gates, shadow + canary
Phase 19  Human-in-the-Loop         Approval workflows, escalation, uncertainty
Phase 20  Continuous Learning       Feedback loops, reflection vs learning, convergence

---

## Example: Building a Production AI Agent

Load the master skill. It routes you through:
  Phase 0  -> engineering-mindset (define cognitive job, autonomy level, failure modes)
  Phase 1  -> modular-architecture + distributed-systems (service graph, boundaries)
  Phase 4  -> llmops-ai-agents + distributed-systems (orchestration topology)
  Phase 6  -> llmops-ai-agents + data-systems-engineering (memory + RAG)
  Phase 9  -> llmops-ai-agents + engineering-mindset (evaluation system)
  Phase 11 -> security-engineering + distributed-systems (prompt injection, RBAC)
  ...

Each domain skill then points to specific wiki concept pages as the work demands depth.

See examples/ for full walkthroughs.

---

## Adding New Skills (Contributing)

See CONTRIBUTING.md. The short version:

  1. Process a book or domain into wiki concept pages
  2. Drop wiki pages into wiki/<domain>/concepts/
  3. Write SKILL.md using SKILL_TEMPLATE.md
  4. Add your skill to skills/<category>/<name>/SKILL.md
  5. Add one row to the agentic-swe-master routing table
  6. Open a PR

---

## Project Layout

  agentic-swe-kit/
    install.sh                   One-command installer
    README.md                    This file
    CONTRIBUTING.md              How to add new skills and wiki domains
    SKILL_TEMPLATE.md            Template for new skill authors
    skills/
      orchestrator/
        agentic-swe-master/      Master orchestrator skill
      swe-foundations/           7 domain skills
      mlops/                     LLMOps and agent skills
    wiki/                        Concept pages (hundreds of pages)
    examples/                    Real project walkthroughs

---

## License

MIT. Use it, fork it, teach with it, build on it.
