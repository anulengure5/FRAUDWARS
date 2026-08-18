# FRAUDWAR

## Project

FRAUDWAR is an adversarial AI laboratory for payment fraud.

Core thesis:

> FRAUDWAR continuously red-teams payment defenses by identifying,
> generating, simulating and evolving realistic fraud attacks, while
> using the resulting attacks to strengthen the defensive system.

The system implements the following closed loop:

IDENTIFY
    ↓
ATTACK GENOME
    ↓
GENERATE
    ↓
SIMULATE
    ↓
DEFEND
    ↓
EVALUATE
    ↓
EVOLVE
    ↓
NEW ATTACK
    └──────────────→ ATTACK GENOME


## Primary Attack Domains

FRAUDWAR investigates three primary implementation domains:

1. Identity Fraud
2. Payment / Transaction Fraud
3. Agentic Payment Fraud

The Identify stage may contain a broader attack taxonomy than the
three implemented domains.


# Architecture Principles

FRAUDWAR is primarily a stateful payment simulation environment with
AI/ML components integrated into it.

The system consists of:

1. Payment World
2. Simulation Engine
3. Red Team
4. Generative Engine
5. Blue Team
6. Attack Evaluator
7. Evolution Engine
8. Web Interface


## Important Architectural Distinction

The payment world is NOT the frontend.

The payment world consists of:

- persistent state in PostgreSQL
- in-memory simulation state
- Python simulation logic
- entities such as customers, accounts, devices, merchants,
  transactions and agents

The React frontend is only a visualization and control interface
for this world.


# Technology Stack

Preferred technologies:

Language:
- Python 3.11

Backend:
- FastAPI
- Pydantic
- SQLAlchemy
- Alembic

Database:
- PostgreSQL

Simulation:
- Python
- deterministic random generators
- state machines
- asyncio where useful

Synthetic generation:
- SDV
- CTGAN
- other generative models only when justified

Machine learning:
- scikit-learn
- LightGBM
- XGBoost where useful

Graph:
- NetworkX initially

Threat memory:
- Qdrant

LLM:
- configured external LLM API

Frontend:
- React
- TypeScript
- Vite

Visualization:
- Recharts
- Cytoscape.js where graph visualization is required

Communication:
- REST
- WebSockets for live simulation events

Deployment:
- Docker
- Docker Compose


# Architectural Constraints

Do NOT introduce additional infrastructure unless explicitly approved.

In particular, do not introduce:

- Kafka
- Kubernetes
- Celery
- Redis
- Neo4j
- microservices
- distributed systems
- cloud infrastructure

unless there is a demonstrated requirement for them.

Prefer a modular monolith for the first implementation.

Keep the architecture simple enough for a small hackathon team
to understand and debug.


# AI Responsibilities

Do not use AI models for tasks that can be handled reliably by
deterministic software.

LLM:
- attack research
- attack hypothesis generation
- attack strategy generation
- attack mutation suggestions
- threat-memory reasoning

Generative model / CTGAN:
- realistic transaction/event generation
- statistical distribution modelling

Simulation engine:
- time
- state transitions
- entity relationships
- event ordering
- attack lifecycle

ML models:
- fraud detection
- risk scoring
- novelty detection

NetworkX:
- graph construction
- graph feature extraction

Evolution engine:
- attack mutation
- attack selection
- fitness optimization


# Development Rules

1. Do not implement the entire project at once.

2. Implement one subsystem at a time.

3. Before implementing a major subsystem:
   - inspect the relevant design document
   - explain the proposed implementation
   - identify files that will be created or modified
   - identify assumptions
   - wait for approval when the task involves an architectural decision

4. Do not silently change the architecture.

5. If an implementation decision conflicts with a design document,
   explain the conflict before changing it.

6. Prefer simple implementations over abstractions.

7. Do not create unnecessary classes, interfaces or frameworks.

8. Keep randomness deterministic when reproducibility matters.

9. Write tests for core simulation and attack logic.

10. Run relevant tests after implementation.

11. Do not modify tests merely to make them pass unless the test
    itself is demonstrably incorrect.

12. Do not add dependencies without explaining why they are required.

13. Keep secrets out of source code.

14. Never commit .env files or API keys.

15. Use type hints throughout Python code.

16. Keep functions reasonably small and testable.


# Development Workflow

The project should be developed in vertical slices.

Preferred order:

1. Payment World
2. Simulation Engine
3. First attack scenario
4. Baseline Blue Team
5. Attack evaluation
6. Generative engine
7. Attack Genome
8. Evolution engine
9. Additional attack domains
10. Agentic payment domain
11. Threat intelligence / Qdrant / LLM
12. Web interface
13. Integration
14. Evaluation and demo


# Current Development Phase

We are currently in DESIGN PHASE.

Do NOT begin implementing the full system yet.

The immediate objective is to finalize:

- attack taxonomy
- payment-world model
- database schema
- event schema
- Attack Genome
- simulation lifecycle
- Red Team architecture
- Blue Team architecture
- generative architecture
- evolution algorithm
- evaluation metrics
- API boundaries
- frontend requirements


# Documentation Authority

The following files contain the detailed design:

docs/vision.md
docs/architecture.md
docs/world.md
docs/attack-genome.md
docs/simulation.md
docs/red-team.md
docs/blue-team.md
docs/generation.md
docs/evolution.md
docs/evaluation.md

CLAUDE.md defines project-wide constraints.

The detailed design documents define subsystem behavior.

If information is missing, do not invent a complex architecture.
Ask or propose the simplest reasonable option.


# Code Quality

Prioritize:

- correctness
- reproducibility
- simplicity
- testability
- observability
- clear data flow

over:

- abstraction
- premature optimization
- excessive infrastructure
- novelty for its own sake


# Hackathon Objective

The final system must clearly demonstrate:

IDENTIFY
- broad emerging GenAI payment-fraud landscape

GENERATE
- realistic attack generation

DEFEND
- measurable fraud detection and mitigation

CLOSED LOOP
- attacks expose weaknesses
- weaknesses produce new attacks
- attacks become training/stress-test data
- defense improves

The system should be demonstrable through a working web interface
and reproducible from the repository.