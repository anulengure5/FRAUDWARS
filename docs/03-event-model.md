# FRAUDWAR Event Model

## Purpose

Define the event model that captures all state changes and actions within the simulation. Events are the immutable record of what happened, enabling reproducibility, debugging, causality tracking, and post-simulation analysis. Every change to Payment World state produces an event.

## Scope

This document defines:
- Event types and semantics
- Event structure and schema
- Event ordering and causality
- Event visibility (what Blue Team sees)
- Event persistence
- Event lifecycle

Out of scope:
- Event processing logic (simulation engine)
- Event reaction/handling (see simulation.md)
- Observation latency (see simulation.md)
- Event-driven architecture patterns

---

## Event Model Philosophy

**Principle 1: Immutability**
Events, once created, are immutable. They represent facts.

**Principle 2: Causality**
Events form causal chains through parent-child relationships. Understanding why something happened requires tracing parents.

**Principle 3: Completeness**
Every change to Payment World state produces at least one event.

**Principle 4: Observability**
Events enable debugging by providing complete audit trail of simulation.

**Principle 5: Deterministic Ordering**
`sequence_number` guarantees that replaying events in order produces identical results.

---

## Event Structure

Every event has this minimal schema:

```json
{
  "event_id": "UUID",
  "simulation_id": "UUID",
  "timestamp": "ISO8601",
  "sequence_number": 12345,
  "event_type": "ENTITY_CREATED | STATE_CHANGED | TRANSACTION | 
                 ATTACK_STARTED | ATTACK_ACTION | DETECTION | MITIGATION",
  "actor_id": "UUID (who caused this)",
  "entity_id": "UUID (what this is about)",
  "payload": {},
  "parent_event_id": "UUID or NULL"
}
```

**Field Semantics:**

- `event_id`: Unique identifier for this event
- `simulation_id`: Which simulation produced this event
- `timestamp`: When the event occurred (simulation time, not wall clock)
- `sequence_number`: Deterministic ordering key (starts at 1, monotonically increasing)
- `event_type`: Category of event
- `actor_id`: Entity that caused this (could be Customer, Agent, Blue Team, Red Team)
- `entity_id`: Primary entity being affected
- `payload`: Type-specific event data (structured by event_type)
- `parent_event_id`: Which event triggered this (for causality)

---

## Event Types

### 1. ENTITY_CREATED

**Trigger:** An entity is instantiated in the Payment World.

**Semantics:** New entity exists and is ready for interaction.

**Examples:**
- Customer created during simulation initialization
- Account opened by customer
- Device registered on first use
- Agent authorized by customer

**Payload:**
```json
{
  "entity_type": "CUSTOMER | ACCOUNT | DEVICE | IP | MERCHANT | AGENT | INTENT | CARD",
  "entity_data": {
    // Entity-specific fields
    // Example for ACCOUNT:
    "account_id": "UUID",
    "customer_id": "UUID",
    "account_type": "CHECKING",
    "balance": 10000,
    "currency": "USD",
    "status": "ACTIVE"
  }
}
```

**Parent:** Usually none (entity creation is typically initial event)

---

### 2. STATE_CHANGED

**Trigger:** An entity's state or attributes change (but it's not a transaction).

**Semantics:** Entity properties modified.

**Examples:**
- Account suspended due to fraud alert
- Customer status changed from NEW to VERIFIED
- Device trust_score updated
- Merchant marked HIGH risk
- Account balance updated (non-transaction)
- Agent revoked by customer

**Payload:**
```json
{
  "entity_type": "CUSTOMER | ACCOUNT | DEVICE | IP | MERCHANT | AGENT | INTENT | CARD",
  "entity_id": "UUID",
  "field_name": "status | risk_score | balance | trust_score",
  "old_value": "ACTIVE",
  "new_value": "SUSPENDED",
  "reason": "fraud_alert | customer_request | velocity_exceeded | manual_override"
}
```

**Parent:** Often DETECTION → MITIGATION chain
- DETECTION event triggers STATE_CHANGED
- STATE_CHANGED (to SUSPENDED) triggers MITIGATION action

---

### 3. TRANSACTION

**Trigger:** A transaction is initiated and processed.

**Semantics:** Movement of funds with full context.

**Examples:**
- Customer initiates card transaction
- Agent executes authorized payment
- Fraudster executes unauthorized transfer

**Payload:**
```json
{
  "transaction_id": "UUID",
  "account_id": "UUID",
  "merchant_id": "UUID",
  "device_id": "UUID",
  "ip_id": "UUID",
  "card_id": "UUID",
  "agent_id": "UUID or NULL",
  "intent_id": "UUID or NULL",
  "amount": 1500.00,
  "currency": "USD",
  "category": "RETAIL",
  "channel": "MOBILE_APP",
  "status": "INITIATED | AUTHORIZED | SETTLED | DECLINED | REVERSED | FAILED",
  "ground_truth": "LEGITIMATE | FRAUD | TESTING",
  "attack_id": "UUID or NULL"
}
```

**Critical: Observation vs Truth**
```
Blue Team sees:
  - transaction_id, timestamp, account_id, merchant_id, device_id, ip_id, 
  - amount, currency, category, channel, status

Blue Team does NOT see:
  - ground_truth (FRAUD or LEGITIMATE)
  - attack_id
```

This ensures genuine adversarial evaluation.

**Parent:** Depends on transaction origin
- Normal: parent = previous customer behavior event or ENTITY_CREATED (account opened)
- Attack: parent = ATTACK_ACTION that triggered it
- Detection: parent = preceding TRANSACTION events

---

### 4. ATTACK_STARTED

**Trigger:** Red Team injects a scheduled attack into simulation.

**Semantics:** Attack execution begins.

**Examples:**
- Synthetic identity attack starts account maturation phase
- Account takeover begins reconnaissance
- Device-based fraud initiates

**Payload:**
```json
{
  "attack_id": "UUID",
  "attack_genome_id": "UUID",
  "attack_type": "SYNTHETIC_IDENTITY | ACCOUNT_TAKEOVER | TRANSACTION_MANIPULATION | ...",
  "domain": "IDENTITY | PAYMENT | AGENTIC",
  "target_account_id": "UUID or NULL",
  "target_customer_id": "UUID or NULL",
  "target_merchant_id": "UUID or NULL",
  "phase": "RECON | SETUP | STAGING | EXECUTION | CASHOUT | EVASION",
  "scheduled_start": "timestamp",
  "scheduled_end": "timestamp or NULL"
}
```

**Parent:** Usually none (scheduled by simulation)

**Cascade:** ATTACK_STARTED may trigger one or more ATTACK_ACTION events

---

### 5. ATTACK_ACTION

**Trigger:** Attack executes a specific action (not full transaction).

**Semantics:** Attack performing component behavior (setup account, register device, create intent).

**Examples:**
- Synthetic identity creates fake customer profile (entity creation)
- Account takeover registers new device on account
- Fraud mosaic initiates intent authorization
- Intent drift agent receives prompt injection

**Payload:**
```json
{
  "attack_id": "UUID",
  "action_type": "CREATE_ENTITY | REGISTER_DEVICE | CREATE_INTENT | INJECT_PROMPT | 
                  SEND_TRANSACTION | REGISTER_MERCHANT",
  "action_detail": {
    // Action-specific
    // Example CREATE_ENTITY:
    "entity_type": "DEVICE | INTENT | CARD",
    "entity_data": {}
  },
  "target_entity_id": "UUID",
  "expected_outcome": "string (what attack expects will happen)"
}
```

**Parent:** ATTACK_STARTED or preceding ATTACK_ACTION

**Cascade:** ATTACK_ACTION often triggers TRANSACTION event (send_transaction)

---

### 6. DETECTION

**Trigger:** Blue Team detection system fires on transaction or pattern.

**Semantics:** Anomaly detected, transaction flagged for review.

**Examples:**
- Transaction matches fraud rule
- Risk score threshold exceeded
- Graph anomaly detected
- Velocity limit exceeded
- Device fingerprint inconsistency
- Intent violation detected

**Payload:**
```json
{
  "detection_type": "RULE_MATCH | RISK_SCORE_THRESHOLD | GRAPH_ANOMALY | 
                     VELOCITY_VIOLATION | DEVICE_ANOMALY | INTENT_VIOLATION",
  "transaction_id": "UUID or NULL",
  "account_id": "UUID",
  "confidence_score": 0.87,
  "rule_id_or_model_version": "string",
  "reasoning": {
    "signal_1": "device_count_for_account = 7",
    "signal_2": "new_device_for_account = true",
    "signal_3": "high_amount_transaction = true"
  }
}
```

**Parent:** TRANSACTION event (for transaction-based detection)

**Cascade:** Triggers either:
- MITIGATION event (immediate action), or
- Manual review (no automatic action)

---

### 7. MITIGATION

**Trigger:** Blue Team takes action in response to detection.

**Semantics:** Defensive action executed (block, reverse, investigate).

**Examples:**
- Transaction DECLINED
- Account moved to REVIEW status
- Account moved to SUSPENDED status
- Transaction REVERSED (refunded)
- Card marked INACTIVE
- Agent status changed to SUSPENDED

**Payload:**
```json
{
  "mitigation_type": "DECLINE_TRANSACTION | SUSPEND_ACCOUNT | REVIEW_ACCOUNT | 
                      REVERSE_TRANSACTION | DEACTIVATE_CARD | DISABLE_AGENT",
  "triggered_by_detection_id": "UUID",
  "target_entity_id": "UUID",
  "action_details": {
    // Type-specific
    // Example SUSPEND_ACCOUNT:
    "account_id": "UUID",
    "reason": "fraud_alert",
    "duration_hours": 24
  },
  "expected_impact": "string"
}
```

**Parent:** DETECTION event

**Cascade:** Triggers STATE_CHANGED event (account status update)

---

## Event Causality Chain Examples

### Example 1: Normal Transaction Path

```
ENTITY_CREATED (Customer)
  │
  └─→ ENTITY_CREATED (Account, parent = Customer)
      │
      └─→ ENTITY_CREATED (Device, parent = Account)
          │
          └─→ ENTITY_CREATED (Card, parent = Account)
              │
              └─→ TRANSACTION (parent = Card creation)
                  │
                  ├─→ DETECTION (parent = TRANSACTION, low risk)
                  │
                  └─→ MITIGATION (allow/pass)
```

### Example 2: Fraud Detection Path

```
ATTACK_STARTED (Synthetic Identity)
  │
  └─→ ATTACK_ACTION (Create fake customer)
      │
      └─→ ENTITY_CREATED (Fake Customer)
          │
          └─→ ATTACK_ACTION (Open account)
              │
              └─→ ENTITY_CREATED (Account)
                  │
                  └─→ ATTACK_ACTION (Fund account from stolen source)
                      │
                      └─→ TRANSACTION (deposit, attack_id = SYN-ID-001)
                          │
                          ├─→ DETECTION (Velocity anomaly)
                          │   │
                          │   └─→ MITIGATION (Suspend account)
                          │       │
                          │       └─→ STATE_CHANGED (Account → SUSPENDED)
```

### Example 3: Agentic Fraud Path

```
ENTITY_CREATED (Customer)
  │
  └─→ ENTITY_CREATED (Agent, parent = Customer authorizes)
      │
      └─→ ENTITY_CREATED (Intent, max_amount: 500, categories: [UTILITIES])
          │
          └─→ ATTACK_STARTED (Intent Drift)
              │
              └─→ ATTACK_ACTION (Prompt injection on agent)
                  │
                  └─→ TRANSACTION (amount: 800, category: CRYPTOCURRENCY, agent_id = Agent)
                      │
                      ├─→ DETECTION (Intent violation)
                      │   │
                      │   └─→ MITIGATION (Decline transaction + suspend agent)
```

---

## Event Visibility: What Blue Team Sees

### Blue Team CAN See

In TRANSACTION events:
- `transaction_id`, `timestamp`, `sequence_number`
- `account_id`, `merchant_id`, `device_id`, `ip_id`, `card_id`
- `agent_id`, `intent_id` (for authorized transactions)
- `amount`, `currency`, `category`, `channel`
- `status` (after Blue Team processing)

In STATE_CHANGED events:
- State changes to Account, Device, IP, Merchant (status, risk_score updates)
- Not internal simulation state

In DETECTION events:
- Own detections generated by Blue Team

### Blue Team CANNOT See

- `ground_truth` field in TRANSACTION
- `attack_id` field in TRANSACTION
- ATTACK_STARTED events
- ATTACK_ACTION events
- Red Team strategy or genome details
- Future events
- Attacker identity or intent

This asymmetry ensures genuine adversarial evaluation.

---

## Event Ordering & Determinism

### Timestamp vs Sequence Number

**Timestamp:** Simulation time (event time)
- Multiple events can have same timestamp (concurrent within simulation time step)
- Not sufficient for deterministic ordering

**Sequence Number:** Deterministic order
- Starts at 1, monotonically increasing
- Unique per simulation
- Determines processing order during replay

### Guarantee

```
Replaying events in sequence_number order:
  Event 1 (sequence_number=1)
  Event 2 (sequence_number=2)
  ...
  Event N (sequence_number=N)

will produce identical world state at each point.
```

This is critical for:
- Reproducible debugging
- Attack variant comparison
- Blue Team improvement measurement

---

## Event Persistence

### Storage

All events persisted to PostgreSQL in `events` table:

```
events table
├── event_id (PK)
├── simulation_id (FK)
├── timestamp
├── sequence_number
├── event_type
├── actor_id
├── entity_id
├── payload (JSON)
├── parent_event_id (FK)
└── created_at
```

### Retention

Events retained for entire simulation lifespan.

### Querying

Events enable:
- Complete audit trail
- Causality analysis (follow parent chain)
- Attack lifecycle tracking (filter by attack_id)
- Pattern analysis (query by event_type, timestamp range)
- Debugging (reproduce from sequence_number)

---

## Event Lifecycle

### Creation

Event created when triggering condition occurs (transaction, state change, attack action).

### Enrichment

Event enriched with:
- `event_id` (generated)
- `timestamp` (from simulation clock)
- `sequence_number` (incremented counter)
- `simulation_id` (context)

### Persistence

Event written to PostgreSQL.

### Processing

Event processed by:
- Simulation Engine (state updates)
- Detection Engine (Blue Team observation)
- Analysis layer (post-simulation metrics)

### Visibility

Event visible to:
- Simulation Engine (all events)
- Blue Team (only observable events)
- Analysis/Evaluation (all events, for ground truth comparison)

---

## Interfaces with Other Components

### Interface with Simulation Engine (05-simulation.md)

Simulation Engine:
- Receives state change requests
- Generates events for each state change
- Persists events to database
- Uses sequence_number for deterministic ordering
- Uses parent_event_id for causality tracking

### Interface with Payment World (02-payment-world.md)

Payment World entities:
- Entity creation produces ENTITY_CREATED event
- Entity attribute changes produce STATE_CHANGED events
- Transactions produce TRANSACTION events

### Interface with Attack Genome (04-attack-genome.md)

Attack genomes:
- ATTACK_STARTED event links to attack_genome_id
- ATTACK_ACTION events carry genome-specified actions
- TRANSACTION events carry attack_id for evaluation

### Interface with Blue Team Detection

Blue Team:
- Observes TRANSACTION events (without ground_truth/attack_id)
- Reads STATE_CHANGED events for account/device/IP history
- Generates DETECTION events
- Triggers MITIGATION events

### Interface with Evaluation

Evaluation:
- Compares attack_id (ground truth) with detection events (Blue Team accuracy)
- Tracks attack lifecycle through event chain
- Computes attack success metrics

---

## Decisions and Rationale

**Decision: Seven event types only**
- Rationale: Covers all necessary transitions (creation, state change, transaction, attack start, attack action, detection, mitigation). Additional specificity handled in payload.

**Decision: parent_event_id for causality**
- Rationale: Enables causal chain analysis. Simple pointer instead of complex dependency graph. Debugging and understanding requires knowing what triggered this.

**Decision: sequence_number for deterministic ordering**
- Rationale: Timestamps alone insufficient (ties possible). Monotonic counter guarantees ordering. Enables reproducible replay.

**Decision: ground_truth and attack_id are simulation labels, not observable**
- Rationale: Blue Team must not see these in real-time. Ensures genuine adversarial evaluation. Available post-simulation for accuracy analysis.

**Decision: Event immutability**
- Rationale: Events are facts. Immutability enables safe analysis, debugging, causality tracking. No corrections after creation.

**Decision: Payload is type-specific JSON**
- Rationale: Flexibility for different event types without schema explosion. Structured but extensible.

**Decision: No event expiration**
- Rationale: Small simulation scale (1000 customers, 30 days). Retention cost acceptable. Events needed for post-simulation analysis.

---

## Out of Scope

- Real-time event streaming to frontend (events are batch-exported for visualization)
- Event-driven architecture (reactive processing)
- Complex event processing / correlation rules (analysis layer)
- Event compression / archival
- Event encryption (secrets kept out anyway)
- Multi-simulation event correlation

---

## Example Event Log

```json
{
  "simulation_id": "sim-42",
  "events": [
    {
      "event_id": "evt-001",
      "sequence_number": 1,
      "timestamp": "2024-01-01T09:00:00Z",
      "event_type": "ENTITY_CREATED",
      "actor_id": "system",
      "entity_id": "cust-1001",
      "payload": {
        "entity_type": "CUSTOMER",
        "entity_data": {
          "customer_id": "cust-1001",
          "age_band": "25-35",
          "location": "US",
          "status": "NEW"
        }
      },
      "parent_event_id": null
    },
    {
      "event_id": "evt-002",
      "sequence_number": 2,
      "timestamp": "2024-01-01T09:00:00Z",
      "event_type": "ENTITY_CREATED",
      "actor_id": "cust-1001",
      "entity_id": "acct-2001",
      "payload": {
        "entity_type": "ACCOUNT",
        "entity_data": {
          "account_id": "acct-2001",
          "customer_id": "cust-1001",
          "account_type": "CHECKING",
          "balance": 5000,
          "status": "ACTIVE"
        }
      },
      "parent_event_id": "evt-001"
    },
    {
      "event_id": "evt-100",
      "sequence_number": 100,
      "timestamp": "2024-01-10T14:23:45Z",
      "event_type": "ATTACK_STARTED",
      "actor_id": "red-team",
      "entity_id": "atk-501",
      "payload": {
        "attack_id": "atk-501",
        "attack_genome_id": "genome-SYN-ID-001",
        "attack_type": "SYNTHETIC_IDENTITY",
        "domain": "IDENTITY",
        "phase": "SETUP",
        "scheduled_start": "2024-01-10T14:23:45Z"
      },
      "parent_event_id": null
    },
    {
      "event_id": "evt-200",
      "sequence_number": 200,
      "timestamp": "2024-01-15T10:15:30Z",
      "event_type": "TRANSACTION",
      "actor_id": "cust-1001",
      "entity_id": "txn-3001",
      "payload": {
        "transaction_id": "txn-3001",
        "account_id": "acct-2001",
        "merchant_id": "merch-401",
        "device_id": "dev-5001",
        "ip_id": "ip-6001",
        "amount": 1500.00,
        "currency": "USD",
        "category": "RETAIL",
        "channel": "MOBILE_APP",
        "status": "AUTHORIZED",
        "ground_truth": "LEGITIMATE",
        "attack_id": null
      },
      "parent_event_id": "evt-050"
    }
  ]
}
```

---

## Next Steps for Implementation

Upon approval:
1. Create PostgreSQL `events` table schema
2. Implement event creation functions
3. Implement parent event linking
4. Implement sequence_number generation
5. Implement event persistence
6. Implement event querying (by type, time, causality)
7. Implement Blue Team observation filtering (hide ground_truth/attack_id)
8. Implement event replay for debugging
