# FRAUDWAR Simulation

## Purpose

Define the simulation lifecycle, execution model, and time management. The simulation is a discrete-event system that evolves the Payment World state over time, injects attacks, detects fraud, and measures attack success. This document defines how simulations are initialized, executed, and evaluated.

## Scope

This document defines:
- Simulation initialization and configuration
- Discrete-event execution model
- Time management and advancement
- Determinism and reproducibility
- Blue Team execution model (real-time detection)
- Blue Team learning across simulations
- Attack injection strategy
- Simulation completion and evaluation
- State persistence

Out of scope:
- Blue Team ML model implementation (blue-team.md)
- Attack genome execution logic (handled by simulation engine)
- Event model details (see event-model.md)
- Attack evolution (evolution.md in CLAUDE.md)

---

## Simulation Philosophy

**Principle 1: Discrete-Event**
Time advances from event to event, not in fixed ticks. Efficient and deterministic.

**Principle 2: Deterministic**
Given same seed, same configuration = identical results. Enables reproducible debugging and comparison.

**Principle 3: Real-Time Blue Team**
Blue Team detects transactions immediately. Matches real fraud detection behavior.

**Principle 4: Between-Simulation Learning**
Blue Team improves between simulations, not during. Enables arms race demonstration.

**Principle 5: Scheduled Attacks**
Attacks injected at planned times. Enables deterministic experiments.

---

## Simulation Configuration

A simulation is fully specified by a configuration:

```json
{
  "simulation_id": "sim-42",
  "seed": 12345,
  
  "world": {
    "customers": 1000,
    "accounts_per_customer": 1.5,
    "devices_per_customer": 0.8,
    "merchants": 200,
    "initial_balance_range": [5000, 100000]
  },
  
  "simulation": {
    "duration_days": 30,
    "start_date": "2024-01-01",
    "time_granularity": "second",
    "baseline_transaction_rate": 10000
  },
  
  "blue_team": {
    "model_version": "lightgbm_v1",
    "feature_set": ["transaction_features", "device_graph", "behavioral_history"],
    "detection_sensitivity": 0.7,
    "real_time_latency_ms": 100
  },
  
  "attacks": [
    {
      "scheduled_start_day": 10,
      "attack_genome_id": "IDENTITY-SYNTHETIC_IDENTITY-SLOW_BUILD-001",
      "num_concurrent": 1
    },
    {
      "scheduled_start_day": 20,
      "attack_genome_id": "PAYMENT-TRANSACTION_MANIPULATION-AMOUNT-001",
      "num_concurrent": 2
    }
  ]
}
```

**Semantics:**

- `seed`: Single value controls all randomness
- `world`: Entity generation parameters
- `duration_days`: How many days to simulate
- `baseline_transaction_rate`: Normal customer transaction volume
- `blue_team.model_version`: Which trained model to use
- `attacks`: Scheduled attacks with start times
- `num_concurrent`: How many instances of this attack simultaneously

---

## Simulation Initialization

### Phase 1: Entity Generation

```
1. Seed RNG with simulation_seed
2. Generate world entities:
   ├── Customers (using seed-derived pseudo-random distribution)
   ├── Accounts (with initial balances, account types)
   ├── Devices (with OS, type, location)
   ├── Merchants (with categories, risk profiles)
   ├── Cards (linked to accounts)
   └── IPs (with country, ASN type)

3. Create PostgreSQL entities (INSERT)

Result: Payment World populated with initial state
```

### Phase 2: Baseline Behavior Establishment

```
1. Generate 7 days of baseline transactions
   ├── Each customer has own seed-derived behavior
   ├── Transactions generated from distribution (velocity, amount, merchant types)
   └── Creates historical context for Blue Team

2. Persist baseline transactions to PostgreSQL

3. Persist baseline events to Event Log

Result: World has 7 days of history before simulation start
```

### Phase 3: Blue Team Initialization

```
1. Load trained model (Blue Team model_version)
2. Initialize feature generator (NetworkX, behavioral analyzer)
3. Initialize threshold detector (risk_score thresholds)
4. Create detection/mitigation event handlers

Result: Blue Team ready to process transactions
```

### Phase 4: Attack Injection Setup

```
1. Load scheduled attacks from configuration
2. Sort by scheduled_start_day
3. Schedule attack injection events

Result: Attack injection ready for simulation
```

---

## Simulation Execution Model

The simulation is a discrete-event loop:

```python
simulation_time = start_date
sequence_number = 1

while simulation_time < end_date:
    # Find next event
    next_event = priority_queue.pop()  # earliest event
    simulation_time = next_event.timestamp
    
    # Process event
    execute_event(next_event, world_state)
    
    # Event may generate new events (transaction → detection → mitigation)
    new_events = process_event_consequences(next_event)
    priority_queue.push(new_events)
    
    # Persist event
    persist_event(next_event, sequence_number)
    sequence_number += 1
    
    # Persist world state updates
    commit_state_changes()

return simulation_results
```

**Key Points:**

1. **No fixed time ticks** - Jump from event to event
2. **Priority queue** - Ensures chronological order
3. **sequence_number** - Guarantees deterministic replay
4. **Event consequences** - One event can cascade to multiple events

---

## Discrete-Event Examples

### Example 1: Transaction Processing

```
Event: TRANSACTION initiated at Day 5 14:23:45

1. TRANSACTION event created (sequence_number: 1000)
   ├── Persisted to event log
   └── Persisted to transactions table

2. Simulation engine executes transaction
   ├── Validate account has funds
   ├── Update account balance
   ├── Create Payment World Transaction entity

3. Transaction ready for Blue Team

4. Blue Team processes immediately
   ├── Extract features
   ├── Run risk model
   ├── Generate risk_score
   ├── Decide: ALLOW / REVIEW / BLOCK

5a. If ALLOW:
   └── Create MITIGATION event (pass)
       └── Transaction status = AUTHORIZED

5b. If REVIEW:
   └── Create DETECTION event
       └── Flag for analysis

5c. If BLOCK:
   └── Create MITIGATION event (decline)
       └── Transaction status = DECLINED

Next event processed
```

### Example 2: Attack Injection

```
Scheduled attack starts at Day 10 09:00:00

1. ATTACK_STARTED event created (sequence_number: 5000)
   ├── Links to attack_genome_id
   └── Sets attack phase = SETUP

2. Simulation engine loads genome

3. Attack SETUP phase executed
   ├── Create fake customer entity
   ├── Create fake account entity
   └── Fund account with seed amount

4. Each entity creation produces ENTITY_CREATED event

5. SETUP phase completes, transition to STAGING

6. Simulation schedules next attack action:
   └── Timestamp = Day 10 + 30 days (STAGING duration)

Next event processed
```

---

## Time Management

### Time Representation

**Simulation Time:** Not wall-clock time, but simulation event time.

```
Simulation start: 2024-01-01 00:00:00
Event 1: 2024-01-01 09:15:32 (timestamp from RNG-derived customer behavior)
Event 2: 2024-01-01 09:31:47
Event 3: 2024-01-02 14:23:10 (next day)
...
Simulation end: 2024-01-31 23:59:59
```

### Time Granularity

Minimum time unit: **1 second**

(Milliseconds unnecessary, would increase event count without benefit)

### Determinism

Same seed + same configuration = identical timestamps.

```
Simulation #42 (seed=12345) 
  └─→ Event 1 at 2024-01-01 09:15:32
  └─→ Event 2 at 2024-01-01 09:31:47
  
Simulation #99 (seed=12345)
  └─→ Event 1 at 2024-01-01 09:15:32 (identical)
  └─→ Event 2 at 2024-01-01 09:31:47 (identical)
```

---

## Attack Injection Strategy

Attacks are **scheduled at specific simulation times**:

```json
{
  "attacks": [
    {
      "scheduled_start_day": 10,
      "attack_genome_id": "IDENTITY-SYNTHETIC_IDENTITY-SLOW_BUILD-001",
      "num_concurrent": 1,
      "duration_days": null
    },
    {
      "scheduled_start_day": 20,
      "attack_genome_id": "PAYMENT-TRANSACTION_MANIPULATION-AMOUNT-001",
      "num_concurrent": 2,
      "duration_days": 5
    }
  ]
}
```

**Semantics:**

- `scheduled_start_day`: Which day of simulation to start
- `attack_genome_id`: Which genome to execute
- `num_concurrent`: How many parallel instances
- `duration_days`: Optional explicit end time (else genome determines)

**Execution:**

1. Simulation reaches Day 10
2. ATTACK_STARTED event generated
3. Simulation engine interprets genome
4. Attack actions executed according to genome phases
5. Transactions generated with attack_id
6. Ground truth labeled as FRAUD

**Why Scheduled?**

- Deterministic (reproducible)
- Enables comparison (Genome A vs B against same world)
- Simple to understand and debug
- Later evolution can generate attacks between simulations

---

## Blue Team Execution Model

### Real-Time Detection

**Every transaction is scored immediately:**

```
TRANSACTION event
    │
    ├─→ Feature extraction
    │   ├── Transaction features (amount, merchant, channel)
    │   ├── Device features (history, fingerprint)
    │   ├── IP features (geolocation, ASN)
    │   ├── Behavioral features (account history, velocity)
    │   └── Graph features (device/IP connections, anomalies)
    │
    ├─→ Model scoring (LightGBM v1)
    │   └── risk_score = model.predict([features])
    │
    ├─→ Threshold decision
    │   ├── risk_score > 0.8 → BLOCK
    │   ├── risk_score 0.6-0.8 → REVIEW
    │   └── risk_score < 0.6 → ALLOW
    │
    ├─→ Action taken
    │   └── Create MITIGATION event
    │       └── Update transaction status
    │
    └─→ Latency ~100ms (simulation-time, not wall-clock)
```

### Processing Latency

Simulated latency: **100ms simulation time**

(In wall-clock terms: instant, but event timestamp reflects latency)

```
Transaction timestamp: 2024-01-15 10:00:00.000
Detection latency: +100ms
Detection timestamp: 2024-01-15 10:00:00.100
```

### Detection Output

Detection event:

```json
{
  "event_type": "DETECTION",
  "transaction_id": "...",
  "confidence_score": 0.87,
  "detection_type": "RULE_MATCH | RISK_SCORE_THRESHOLD | GRAPH_ANOMALY",
  "action": "ALLOW | REVIEW | BLOCK"
}
```

### No Batch Processing

Blue Team does **not** batch detect.

Each transaction is scored independently and immediately.

This ensures:
- Realistic detection behavior
- Clear cause-effect chain (transaction → detection → action)
- Convincing demo (customers see real-time decisions)

---

## Blue Team Learning Between Simulations

Blue Team does **not** retrain during simulation.

Blue Team **does** retrain between simulations.

```
Simulation 1 (Blue Model v1)
    │
    ├─→ Transactions processed
    ├─→ Some attacks undetected (missed)
    ├─→ Event log + ground truth → training dataset
    │
    └─→ Post-simulation analysis
        ├── Identify undetected fraud
        ├── Add to training set
        └── Retrain Blue Model
        
Simulation 2 (Blue Model v2)
    │
    ├─→ Better detection (learned from v1 misses)
    ├─→ New undetected attacks emerge
    │
    └─→ Retrain again
    
Simulation 3 (Blue Model v3)
    │
    ├─→ Even better
    ├─→ Arms race continues
```

### Why Between-Simulation Learning?

1. **Clarity** - Clear cause-effect (attacks expose → defense improves)
2. **Reproducibility** - Simulation 1 always identical (model v1)
3. **Demonstration** - Shows arms race visually across simulations
4. **Training data** - Ground truth labels available post-simulation

### Learning Pipeline

```
Simulation results
    │
    ├─→ Extract transactions (ground_truth labels available)
    ├─→ Filter: ground_truth = FRAUD AND detection = FALSE
    ├─→ Create training dataset
    │
    ├─→ Combine with historical training data
    │
    ├─→ Retrain Blue Model
    │   ├── LightGBM hyperparameters
    │   └── Threshold optimization
    │
    ├─→ Evaluate on holdout test set
    │
    ├─→ Promote to new model version (v2, v3, etc.)
    │
    └─→ Next simulation uses new model
```

---

## Simulation Completion and Evaluation

### Completion Conditions

Simulation ends when:
1. Simulation time reaches `end_date`, OR
2. Operator explicitly stops simulation, OR
3. Fatal error occurs

### Evaluation Phase

Post-simulation, compute metrics:

```
Transactions
    │
    ├─→ Per Attack:
    │   ├── Attack success (objective achieved)
    │   ├── Detection rate (% detected)
    │   ├── Mitigation rate (% blocked/reversed)
    │   ├── Economic impact ($)
    │   ├── Fidelity score (0-1)
    │   └── Novelty score (0-1)
    │
    ├─→ System-Wide:
    │   ├── Total fraud attempts
    │   ├── Total fraud successful
    │   ├── Detection accuracy (precision, recall)
    │   ├── False positive rate
    │   └── Model performance curves
    │
    └─→ Comparison:
        └── vs previous simulation
            ├── Detection improvement
            ├── Attack evolution
            └── Arms race measurement
```

### Evaluation Output

```json
{
  "simulation_id": "sim-42",
  "config": {...},
  "results": {
    "total_transactions": 500000,
    "baseline_transactions": 475000,
    "attack_transactions": 25000,
    "attacks": [
      {
        "attack_id": "atk-001",
        "genome_id": "IDENTITY-SYNTHETIC_IDENTITY-SLOW_BUILD-001",
        "instances": 1,
        "success_rate": 0.80,
        "detection_rate": 0.20,
        "mitigation_rate": 0.15,
        "economic_impact": 50000,
        "fidelity_score": 0.94,
        "novelty_score": 0.81
      },
      {
        "attack_id": "atk-002",
        "genome_id": "PAYMENT-TRANSACTION_MANIPULATION-AMOUNT-001",
        "instances": 2,
        "success_rate": 0.45,
        "detection_rate": 0.55,
        "mitigation_rate": 0.50,
        "economic_impact": 15000,
        "fidelity_score": 0.88,
        "novelty_score": 0.72
      }
    ],
    "blue_team_metrics": {
      "model_version": "lightgbm_v1",
      "detection_accuracy": 0.78,
      "precision": 0.82,
      "recall": 0.75,
      "false_positive_rate": 0.03
    }
  }
}
```

---

## State Persistence

### Persistence Strategy

```
During simulation:
    │
    ├─→ Entity changes → Update PostgreSQL
    │
    ├─→ Events created → Write to event log
    │
    └─→ Periodic commits (per transaction or batch)
    
End of simulation:
    │
    ├─→ Final state commit
    │
    ├─→ Event log complete
    │
    └─→ Results computed from event log
```

### Commit Granularity

Options:
- **Per-event** (safest, slowest) → Every state change committed immediately
- **Per-batch** (balanced) → Commit every N transactions (e.g., 100)
- **End-of-simulation** (fastest, risky) → Commit once at end

**Recommendation for MVP:** Per-batch (100 transactions per commit)

---

## Reproducibility and Debugging

### Complete Reproducibility

Given:
1. Configuration (seed, world parameters, attacks)
2. Blue Team model version

Guarantee:
1. Identical world initialization
2. Identical transactions and events
3. Identical detections
4. Identical results

### Debug Replay

From event log:

```
Failed simulation: sim-42
Event log: sim-42.events.json

Replay:
    ├─→ Load configuration
    ├─→ Load event log
    ├─→ Recreate entities from ENTITY_CREATED events
    ├─→ Replay transactions in sequence_number order
    └─→ Verify identical results
```

### Differential Testing

Compare two simulations:

```
Simulation A: Genome 1 (SLOW_BUILD)
Simulation B: Genome 2 (SLOW_BUILD_MUTATED)

Same world (same seed, same initialization)
Different attacks

Compare:
    ├─→ Detection rates (better defense?)
    ├─→ Attack success (attack improvement?)
    ├─→ Evasion patterns (different strategy?)
    └─→ Understand impact of mutation
```

---

## Interfaces with Other Components

### Interface with Payment World (02-payment-world.md)
- Simulation engine creates/updates Payment World entities
- Queries Payment World state for feature generation
- Persists state changes to PostgreSQL

### Interface with Event Model (03-event-model.md)
- Every state change produces event
- Events persisted in deterministic order (sequence_number)
- Events used for reproducibility and debugging

### Interface with Attack Genome (04-attack-genome.md)
- Simulation loads genome on ATTACK_STARTED
- Interprets genome parameters to generate attack actions
- Tracks attack execution through events

### Interface with Blue Team Detection
- Blue Team receives TRANSACTION events
- Computes features from Payment World state
- Generates DETECTION events
- Triggers MITIGATION events
- Does not see ground_truth or attack_id until post-simulation

### Interface with Evaluation
- Results computed from event log
- Ground truth (attack_id) revealed post-simulation
- Metrics computed (accuracy, success rates, etc.)
- Used for evolution fitness scoring

---

## Decisions and Rationale

**Decision: Discrete-event simulation, not tick-based**
- Rationale: Efficient (jump event to event), deterministic (no floating point time issues), natural (events are atomic).

**Decision: One seed controls all randomness**
- Rationale: Simplicity. Enables reproducible simulations. Subsystem-specific seeds not needed for MVP.

**Decision: Real-time Blue Team detection (not batched)**
- Rationale: Matches real fraud detection. Clear causality. Convincing demo.

**Decision: Blue Team learning between simulations, not during**
- Rationale: Clarity (arms race is visible). Reproducibility (simulation 1 always identical). Training data available post-simulation.

**Decision: Scheduled attacks (not dynamically generated during simulation)**
- Rationale: Determinism (reproducible experiments). Simplicity. Later evolution can generate between simulations.

**Decision: sequence_number for deterministic ordering**
- Rationale: Timestamps can have ties. Monotonic counter guarantees order. Enables reproducible replay.

**Decision: Baseline transactions before simulation starts**
- Rationale: Gives Blue Team historical context. Enables behavioral analysis. Realistic fraud detection scenario.

---

## Out of Scope

- Parallel simulation (single-threaded for MVP)
- Continuous attack generation during simulation
- Multi-agent customer behavior (behavior fixed at generation time)
- Real-time UI updates (events batch-exported post-simulation)
- Simulation pause/resume (future enhancement)
- Simulation cloning/branching (future enhancement)
- Advanced performance optimization (adequate for 1000 customers, 30 days)

---

## Configuration Examples

### Demo World (Fast Iteration)

```json
{
  "world": {
    "customers": 100,
    "merchants": 50
  },
  "simulation": {
    "duration_days": 7,
    "baseline_transaction_rate": 1000
  },
  "attacks": [
    {
      "scheduled_start_day": 3,
      "attack_genome_id": "IDENTITY-SYNTHETIC_IDENTITY-SLOW_BUILD-001",
      "num_concurrent": 1
    }
  ]
}
```

### Stress World (Large Scale)

```json
{
  "world": {
    "customers": 10000,
    "merchants": 500
  },
  "simulation": {
    "duration_days": 30,
    "baseline_transaction_rate": 100000
  },
  "attacks": [
    {
      "scheduled_start_day": 10,
      "attack_genome_id": "IDENTITY-SYNTHETIC_IDENTITY-SLOW_BUILD-001",
      "num_concurrent": 5
    },
    {
      "scheduled_start_day": 20,
      "attack_genome_id": "PAYMENT-TRANSACTION_MANIPULATION-AMOUNT-001",
      "num_concurrent": 10
    }
  ]
}
```

---

## Next Steps for Implementation

Upon approval:
1. Create PostgreSQL schema (entities, events, transactions)
2. Implement simulation configuration parser
3. Implement entity generation (seeded randomness)
4. Implement discrete-event engine
5. Implement attack genome interpreter
6. Implement Blue Team integration (scoring, decision, detection)
7. Implement event generation and persistence
8. Implement post-simulation evaluation
9. Implement replay/debugging from event log
10. Performance testing and optimization
