# FRAUDWAR Red Team

## Purpose

Define the Red Team system that operationalizes Attack Genomes into executable attack campaigns within the simulation. The Red Team interprets attack strategy parameters and coordinates attack execution, ensuring realistic fraud behavior while remaining under direct Simulation Engine control.

## Scope

This document defines:
- Red Team responsibilities and boundaries
- Attack genome interpretation and scheduling
- Attack campaign execution model
- Attack agent lifecycle management
- Behavioral coordination mechanisms
- Integration with Simulation Engine events
- Campaign success tracking (as input to Evaluation)

Out of scope:
- Attack genome design (see attack-genome.md)
- Genome evolution/mutation (see evolution.md)
- Realistic transaction generation (see generation.md)
- Fraud detection (blue-team.md)
- Success metrics computation (see evaluation.md)
- LLM integration for mutation suggestions (see evolution.md)

---

## Responsibilities

The Red Team has four core responsibilities:

### 1. Attack Campaign Initialization

**Input:** Attack Genome + scheduled start time from Simulation configuration

**Process:**
- Parse genome parameters
- Validate genome consistency (bounds, phase ordering)
- Create campaign instance data structures
- Schedule initial attack actions
- Initialize campaign state tracking

**Output:** Initialized campaign ready for execution

### 2. Attack Action Scheduling

**Input:** Campaign lifecycle phases + duration parameters from genome

**Process:**
- For each enabled lifecycle phase in genome:
  - Compute phase_start = campaign_start + phase.start_day
  - Compute phase_end = phase_start + phase.duration_days
  - Schedule ATTACK_ACTION events for each action in phase
  - Actions scheduled deterministically based on genome timing_pattern
  
**Output:** Sequence of scheduled ATTACK_ACTION events

**Determinism:** Same genome + same simulation_seed = identical schedule every time

### 3. Behavioral Execution

**Input:** Scheduled ATTACK_ACTION event + current Payment World state

**Process:**
- Determine action type (based on lifecycle phase):
  - RECON: query target accounts, gather behavioral baseline
  - SETUP: register devices, create intents, establish networks
  - STAGING: low-volume legitimate transactions, build trust signals
  - EXECUTION: high-volume or high-value fraudulent transactions
  - CASHOUT: final fund extraction
  - EVASION: clean up traces, disable devices, sever links
  
- Execute action:
  - Recon: query Payment World for targets matching genome.target criteria
  - Setup: create Device/IP/Agent/Intent entities per genome network parameters
  - Staging: call Generative Engine for realistic baseline transactions
  - Execution: call Generative Engine for fraudulent transactions per genome strategy
  - Cashout: call Generative Engine for final extraction transactions
  - Evasion: mark devices as untrustworthy, delete intent authorizations
  
- Persist action results as ATTACK_ACTION events

### 4. Campaign State Tracking

**Input:** All ATTACK_ACTION events during campaign lifetime

**Process:**
- Maintain campaign state:
  - current_phase (RECON/SETUP/STAGING/EXECUTION/CASHOUT/EVASION)
  - active_agents (devices, IPs, accounts used in campaign)
  - target_accounts (accounts being attacked)
  - funds_accumulated (sum of successful transactions)
  - detection_status (UNDETECTED/REVIEWED/BLOCKED/MITIGATED)
  
- Track for each target account:
  - target_account_id
  - target_status (active, suspended, blocked)
  - transactions_count
  - funds_moved
  - detections_count
  - mitigations_count

**Output:** Campaign state available for Evaluation Engine

---

## Inputs

### 1. Attack Genome

**Format:** JSON structure (see attack-genome.md)

**Contents Used by Red Team:**
- metadata.attack_id, domain, family, variant
- objective.objective_type, success_criteria
- target.target_type, target_criteria, targeting_strategy
- lifecycle.phases[] with phase.duration_days, phase.actions[]
- behavior.velocity, amount_profile, merchant_entropy, timing_pattern
- network.device_reuse_probability, ip_reuse_probability, location_pattern
- transaction.transaction_types, channel_mix, merchant_matching
- agentic.* (if applicable)

**Validation:** Red Team validates:
- All required fields present
- Numeric parameters within bounds
- Phases ordered correctly
- Duration parameters positive
- Probabilities in [0, 1]

### 2. Simulation Configuration

**From simulation.md:**
- simulation_id
- seed (used for deterministic campaign scheduling)
- attack scheduling: scheduled_start_day, num_concurrent
- world state: customers, accounts, merchants (for targeting)

### 3. Payment World State

**Access:** Read-only queries to PostgreSQL

**Types of queries:**
- Target identification (customer status, account balance, age)
- Network reconnaissance (existing devices, IPs for target account)
- Behavioral baseline (transaction history for target)
- Merchant matching (find merchants matching genome criteria)

---

## Outputs

### 1. Attack Events

**Type:** ATTACK_STARTED events

**Payload:**
```json
{
  "attack_id": "campaign instance id",
  "genome_id": "reference to attack genome",
  "domain": "IDENTITY | PAYMENT | AGENTIC",
  "family": "attack family",
  "variant": "attack variant",
  "target_type": "target type from genome",
  "target_account_ids": ["account1", "account2"],
  "num_target_accounts": 5,
  "scheduled_duration_days": 30,
  "scheduled_start_day": 10
}
```

**Semantics:** Campaign initialized and ready to execute.

### 2. Attack Action Events

**Type:** ATTACK_ACTION events

**Payload (generic):**
```json
{
  "attack_id": "campaign instance id",
  "phase": "RECON | SETUP | STAGING | EXECUTION | CASHOUT | EVASION",
  "action_type": "register_device | create_intent | place_transaction | ...",
  "actor_type": "attacker_agent | synthetic_customer | ...",
  "timestamp": "simulation time",
  "details": {}
}
```

**Payload (SETUP phase example):**
```json
{
  "action_type": "register_device",
  "device_id": "new device created",
  "account_id": "target account",
  "device_type": "mobile | desktop | api",
  "os": "iOS | Android | Linux",
  "location": "country/region",
  "initial_trust_score": 0.2
}
```

**Payload (EXECUTION phase example):**
```json
{
  "action_type": "place_transaction",
  "account_id": "target account",
  "amount": 1500.00,
  "merchant_id": "merchant",
  "channel": "web | mobile | api",
  "device_id": "device used",
  "ip_id": "ip used",
  "transaction_category": "purchase | transfer | ...",
  "attack_id": "campaign instance id (for ground truth labeling)"
}
```

### 3. Campaign State (For Evaluation)

**Interface:** Query-able state tracked during campaign

**Available queries:**
- Campaign status (active, completed, suspended)
- Funds moved (per target account, total)
- Detection timeline (when and how detected)
- Evasion tactics employed (device rotation, merchant diversity)
- Network footprint (devices, IPs, account combinations)

---

## Data Flow

```
Attack Genome (from config)
    ↓
Red Team: Initialize Campaign
    ├─ Validate genome
    ├─ Create campaign instance
    └─ Schedule ATTACK_STARTED event

Event Queue advances to ATTACK_STARTED
    ↓
Red Team: Process ATTACK_STARTED
    ├─ Query Payment World for targets
    ├─ Schedule phase 1 actions
    └─ Create ATTACK_ACTION events

Event Queue advances to first ATTACK_ACTION (RECON phase)
    ↓
Red Team: Execute RECON action
    ├─ Query target account history
    ├─ Identify behavioral patterns
    ├─ Schedule next phase
    └─ Create ATTACK_ACTION event

Event Queue advances to SETUP phase ATTACK_ACTION
    ↓
Red Team: Execute SETUP action
    ├─ Create Device entity
    ├─ Create Intent entity (if agentic)
    ├─ Initialize network parameters
    ├─ Call Generative Engine (for baseline transactions)
    └─ Queue TRANSACTION events to Simulation

Event Queue processes TRANSACTION events
    ↓
Simulation Engine:
    ├─ Execute transaction
    ├─ Blue Team detects or allows
    ├─ Update Payment World state
    └─ Record DETECTION/MITIGATION events

Event Queue continues...
    ↓
Red Team: Periodic Campaign State Update
    ├─ Accumulate funds moved
    ├─ Track detection/mitigation events
    ├─ Adjust next phase if needed
    └─ Update campaign state for Evaluation

Simulation completes
    ↓
Campaign state persisted, available for Evaluation Engine
```

---

## Internal Components

### 1. Campaign Manager

**Responsibility:** Track active campaigns

**State:**
```python
campaigns = {
  campaign_id: {
    "genome_id": id,
    "status": "ACTIVE | COMPLETED | SUSPENDED",
    "start_time": timestamp,
    "current_phase": phase_enum,
    "target_accounts": set of account_ids,
    "active_agents": {device, IP, agent entities in use},
    "funds_moved": float,
    "detection_events": list of DETECTION events referencing this campaign,
    "phase_schedule": { phase_name: (start_time, end_time) }
  }
}
```

### 2. Genome Interpreter

**Responsibility:** Parse and validate genome, compute action schedules

**Functions:**
- `validate_genome(genome)` → errors or OK
- `compute_phase_schedule(genome, campaign_start_time)` → phase schedule
- `get_target_query(genome.target)` → database query for targets
- `get_behavior_params(genome.behavior)` → parsed parameters

### 3. Action Executor

**Responsibility:** Execute individual ATTACK_ACTION events

**Functions:**
- `execute_recon_action(campaign, action_params)` → queries + ATTACK_ACTION event
- `execute_setup_action(campaign, action_params)` → creates entities + ATTACK_ACTION event
- `execute_staging_action(campaign, action_params)` → calls Generative Engine + TRANSACTION events
- `execute_execution_action(campaign, action_params)` → calls Generative Engine + TRANSACTION events
- `execute_cashout_action(campaign, action_params)` → calls Generative Engine + TRANSACTION events
- `execute_evasion_action(campaign, action_params)` → marks entities suspicious + ATTACK_ACTION event

### 4. Campaign Evaluator

**Responsibility:** Track campaign metrics for Evaluation phase (NOT computing final metrics)

**Tracks (during simulation):**
- funds_attempted vs funds_moved
- transactions_blocked vs transactions_allowed
- detection_latency (when first detection occurred)
- detection_accuracy (did Blue Team detect attack?)
- evasion_success (did attack evade for duration?)

**Does NOT compute:**
- Fitness scores (that's Evaluation Engine)
- Statistical fidelity (that's Generative Engine + Evaluation Engine)
- Novelty (that's Evaluation Engine)

---

## Algorithms/Models

### 1. Target Selection Algorithm

**Input:** genome.target (target_type, target_criteria, targeting_strategy)

**Process:**
```
case targeting_strategy of:
  "random":
    SELECT random account FROM accounts
    WHERE account matches target_criteria
    LIMIT num_targets
    
  "highest_value":
    SELECT account FROM accounts
    WHERE account matches target_criteria
    ORDER BY balance DESC
    LIMIT num_targets
    
  "new_accounts":
    SELECT account FROM accounts
    WHERE account matches target_criteria
    AND account_age < target_criteria.max_age_days
    LIMIT num_targets
    
  "high_trust":
    SELECT account FROM accounts
    WHERE account matches target_criteria
    AND account_risk_score < target_criteria.max_risk
    ORDER BY account_age DESC
    LIMIT num_targets
```

**Determinism:** Tied to campaign_id + simulation_seed for reproducibility

### 2. Action Scheduling Algorithm

**Input:** genome.lifecycle.phases[], genome.timing_pattern

**Process:**
```
For each phase in phases:
  if phase.enabled:
    phase_start = campaign_start_day + phase.start_offset_days
    phase_end = phase_start + phase.duration_days
    
    For each action in phase.actions:
      case timing_pattern of:
        "uniform":
          action_time = random uniform in [phase_start, phase_end]
        "early":
          action_time = random normal, mean at phase_start
        "late":
          action_time = random normal, mean at phase_end
        "regular":
          action_times = evenly spaced throughout phase
    
    Schedule ATTACK_ACTION event at action_time
```

**Determinism:** Seed-controlled RNG ensures same campaign = same schedule

### 3. Device/IP Reuse Algorithm

**Input:** genome.network.device_reuse_probability, ip_reuse_probability

**Process:**
```
For each transaction in campaign:
  if random() < device_reuse_probability:
    reuse_device = select existing device from campaign
  else:
    create_new_device()
    
  if random() < ip_reuse_probability:
    reuse_ip = select existing IP from campaign
  else:
    create_new_ip()
```

**Interpretation:** Controls network behavior diversity (higher reuse = less diverse, more detectable)

---

## Important Parameters

### Campaign-Level Parameters

| Parameter | Source | Type | Range | Meaning |
|-----------|--------|------|-------|---------|
| campaign_id | Generated | UUID | - | Unique campaign identifier |
| genome_id | Config | UUID | - | Reference to attack genome |
| scheduled_start_day | Config | int | [0, 30] | Simulation day attack begins |
| num_concurrent | Config | int | [1, 10] | Number of parallel attack instances |
| target_count | Genome | int | [1, 100] | How many accounts to target |

### Behavioral Parameters (from genome)

| Parameter | Source | Type | Range | Meaning |
|-----------|--------|------|-------|---------|
| velocity | genome.behavior | enum | LOW/MEDIUM/HIGH | Transaction frequency |
| amount_profile | genome.behavior | enum | FLAT/GRADUAL/BURST/RANDOM | Transaction size pattern |
| merchant_entropy | genome.behavior | float | [0, 1] | Merchant category diversity (0=same, 1=random) |
| device_reuse_prob | genome.network | float | [0, 1] | Probability of reusing device |
| ip_reuse_prob | genome.network | float | [0, 1] | Probability of reusing IP |

---

## Interfaces with Other Components

### 1. Simulation Engine

**Interaction:** Event-driven, scheduled by Simulation Engine

- Red Team receives: ATTACK_STARTED event from queue
- Red Team publishes: ATTACK_ACTION events (queued for later)
- Red Team queries: Payment World via Simulation Engine's data access layer

### 2. Generative Engine

**Interaction:** Called to generate realistic transaction instances

```
Red Team calls:
  Generative Engine.generate_transactions(
    genome=attack_genome,
    account_id=target_account,
    phase=current_phase,
    start_time=phase_start,
    end_time=phase_end
  )

Generative Engine returns:
  [Transaction(amount, merchant, channel, device, ip, time, ...), ...]
```

### 3. Payment World

**Interaction:** Query-only access to entity state

```
Red Team queries:
  - Account(account_id) → account object
  - Customer(customer_id) → customer object
  - Device.filter(account_id=X) → devices on account
  - IP.filter(account_id=X) → IPs on account
  - Transaction.filter(account_id=X) → transaction history
```

### 4. Event Model

**Interaction:** Creates events

- ATTACK_STARTED (campaign initialization)
- ATTACK_ACTION (phase/action execution)
- These events are persisted by Simulation Engine
- Ground_truth field: must be set to "FRAUD" for all attack-generated transactions

### 5. Evaluation Engine

**Interaction:** Provides campaign state for metric computation

```
Evaluation Engine queries:
  - Campaign state (target_accounts, funds_moved, detection_timeline)
  - Attack events (ATTACK_STARTED, ATTACK_ACTION)
  - Transaction events with attack_id labels
```

---

## Persistence Requirements

### Campaign State (Required)

Must persist between event processing:
- Current campaign status (active/completed/suspended)
- Target accounts under attack
- Devices and IPs registered by campaign
- Funds moved (per target, total)
- Phase schedule (what's next)

**Storage:** In-memory during simulation (Campaign Manager state)
**Durability:** Event log captures all campaign actions via ATTACK_ACTION events

### Event Log (Required)

All ATTACK_ACTION events must be persisted:
- event_id, simulation_id, timestamp, sequence_number (see event-model.md)
- event_type = ATTACK_ACTION
- payload contains action details

**Storage:** PostgreSQL events table (by Simulation Engine)

### Campaign Metadata (Required for Evaluation)

At simulation completion:
- campaign_id → genome_id mapping
- campaign_id → target_accounts mapping
- campaign_id → funds_moved
- campaign_id → detection_timeline

**Storage:** Available via event log + query

---

## Metrics Produced

Red Team produces **tracking data** for Evaluation Engine (NOT final metrics):

| Data | Type | Used For |
|------|------|----------|
| funds_moved | float | attack_success_rate |
| transactions_attempted | int | detection_rate |
| transactions_blocked | int | evasion_rate |
| phase_completion | bool[] | lifecycle_fidelity |
| detection_latency | timestamp | evasion_duration |
| active_agents | set | network_footprint |

**NOT produced by Red Team:**
- Fitness scores (Evaluation)
- Fidelity assessment (Evaluation)
- Detection accuracy (Evaluation)
- Any empirical probability values

---

## Failure/Error Cases

### 1. Genome Validation Failure

**Condition:** Genome has invalid parameters

**Handling:**
- Log validation errors
- Mark campaign as FAILED in event log
- Continue simulation with other campaigns
- Report error to Evaluation Engine for review

**Red Team does NOT:**
- Abort entire simulation
- Silently ignore invalid parameters
- Attempt to "fix" genome

### 2. Target Account Not Found

**Condition:** No account matches genome.target criteria

**Handling:**
- Log warning: "No targets found for genome X"
- Create campaign with zero target accounts
- Mark campaign as COMPLETED but with zero funds_moved
- Continue simulation

### 3. Generative Engine Failure

**Condition:** Generative Engine cannot generate transactions

**Handling:**
- Log error with campaign/phase info
- Fall back to deterministic baseline transactions
- Continue campaign execution
- Mark transaction as "generation_failed" in event log

### 4. Payment World State Inconsistency

**Condition:** Query returns unexpected state (account deleted, etc.)

**Handling:**
- Log error with query parameters
- Skip that action
- Continue with next scheduled action
- Do NOT crash campaign

### 5. Detection Event Cascade

**Condition:** Blue Team detects campaign early, blocks accounts

**Handling:**
- Red Team observes MITIGATION events in event queue
- Campaign continues executing scheduled actions
- Red Team tracks detection timeline (for Evaluation)
- Genome's evasion phase may activate
- Campaign completes as scheduled (does not terminate)

---

## Reproducibility Requirements

### Deterministic Scheduling

**Requirement:** Same genome + same seed = identical action schedule

**Implementation:**
- Use seeded RNG (numpy RandomState with simulation_seed)
- Campaign ID derived deterministically from (genome_id, start_day, seed)
- Action scheduling uses seeded RNG for timing
- Target selection uses seeded RNG

**Verification:** Replay same simulation → identical campaign events in identical order

### Deterministic Campaign Behavior

**Requirement:** Same genome + same seed + same Payment World state = identical campaign execution

**Implementation:**
- All stochastic behavior tied to seeded RNG
- No time-dependent randomness (use seed, not wall-clock time)
- No external service calls (LLM, external data)
- All decisions traceable to genome + seed + state

**Verification:** Replay simulation → identical campaign results

### Traceable Audit Trail

**Requirement:** Full campaign execution history recoverable from events

**Implementation:**
- Every campaign action creates ATTACK_ACTION event
- Every transaction labeled with attack_id + genome_id
- Campaign state changes tracked via events
- Parent-child event links show causality

**Verification:** Reconstruct campaign timeline from event log

---

## Out-of-Scope Functionality

❌ **Red Team does NOT:**

- Decide whether attack succeeded (that's Evaluation Engine)
- Compute fitness scores (that's Evaluation Engine)
- Make Blue Team decisions (that's Blue Team)
- Mutate genomes (that's Evolution Engine)
- Generate LLM suggestions (that's LLM + Evolution Engine)
- Analyze attack fidelity (that's Evaluation + Generative Engine)
- Predict detection probability (simulation determines this)
- Optimize strategy based on Blue Team response (genomes are static per simulation)
- Adapt attack in real-time based on detection (attacks follow genome schedule)
- Implement defense mechanisms (that's Blue Team)
- Persist attack memories for next generation (that's Evolution Engine)
- Train ML models (that's Blue Team)
- Manage simulation orchestration (that's Simulation Engine)

---

## Key Architectural Distinctions

### Red Team vs. IDENTIFY Phase

- **IDENTIFY** (research phase): Taxonomy creation, attack conceptualization, threat modeling
- **Red Team** (operational phase): Operationalization of genomes within simulation, campaign execution

### Red Team vs. Simulation Engine

- **Red Team**: Interprets attack strategy, schedules actions, tracks campaign state
- **Simulation Engine**: Executes events, manages time, persists state, coordinates components

### Red Team vs. Generative Engine

- **Red Team**: "What attack actions to take" (when, where, targets)
- **Generative Engine**: "What realistic transactions look like" (how much, what channel, etc.)

### Campaign vs. Attack Instance

- **Campaign**: Entire attack lifecycle for one or more target accounts (e.g., 30-day synthetic identity attack)
- **Attack Instance**: Individual transaction or action within campaign (e.g., "place $500 transfer on 2024-01-15")

---

## Summary

The Red Team transforms Attack Genomes into executable, scheduled, trackable campaigns that execute within the Simulation Engine's event loop. It interprets strategy, selects targets, schedules actions, coordinates realistic transaction generation, and maintains campaign state. Red Team success is measured objectively by the Evaluation Engine post-simulation, not by Red Team self-reporting.
