# FRAUDWAR Attack Genome

## Purpose

Define the structure and representation of attack genomes. An attack genome is a structured, parameterized description of an attack that can be executed, evaluated, and evolved. Genomes are the bridge between the taxonomy (what attacks exist conceptually) and implementation (how attacks execute in simulation).

## Scope

This document defines:
- Genome structure and schema
- Behavior parameters and constraints
- Lifecycle phase specifications
- Network and device parameters
- Transaction parameters
- Agentic-specific parameters
- Mutation operators for evolution
- Representation (data structure, not code)

Out of scope:
- Execution logic (simulation engine implements)
- Mutation generation (LLM + evolution engine)
- Fitness computation (evaluation)
- Qdrant storage/retrieval (storage layer)

---

## Genome Philosophy

**Principle 1: Parameterized, Not Coded**
Genomes contain parameters, not executable Python code. This ensures:
- Safety (no code execution risks)
- Reproducibility (parameters deterministic)
- Evolution (parameters are mutation targets)
- Clarity (parameters are interpretable)

**Principle 2: Self-Contained**
Genome fully specifies attack. Simulation engine interprets genome.

**Principle 3: Hierarchical**
Top-level genome structure + family-specific subsections.

**Principle 4: Versioned**
Genomes track version for evolution lineage.

---

## Genome Structure

Every genome has this top-level structure:

```json
{
  "metadata": {...},
  "objective": {...},
  "target": {...},
  "lifecycle": {...},
  "behavior": {...},
  "network": {...},
  "transaction": {...},
  "agentic": {...}
}
```

---

## Section 1: Metadata

**Purpose:** Identify and track genome.

```json
{
  "attack_id": "DOMAIN-FAMILY-VARIANT-XXX",
  "attack_name": "Slow-Build Synthetic Identity",
  "domain": "IDENTITY | PAYMENT | AGENTIC",
  "family": "synthetic_identity | account_takeover | ...",
  "variant": "slow_build | rapid_build | ...",
  "version": 1,
  "created_at": "ISO8601",
  "created_by": "identify_phase | evolution_engine | llm_mutation",
  "parent_genome_id": "ID or NULL",
  "generation": 0,
  "description": "Attack description for research"
}
```

**Semantics:**

- `attack_id`: Unique identifier format: DOMAIN-FAMILY-VARIANT-XXX
  - Example: `IDENTITY-SYNTHETIC_IDENTITY-SLOW_BUILD-001`
  
- `created_by`: Source of this genome
  - `identify_phase`: Human research during IDENTIFY phase
  - `evolution_engine`: Generated from evolution (mutation/crossover)
  - `llm_mutation`: LLM suggested this variant
  
- `parent_genome_id`: For evolved genomes, links to parent (enables lineage tracking)
  
- `generation`: How many mutations deep (0 = from identify phase, 1 = first generation, etc.)

---

## Section 2: Objective

**Purpose:** Define attack success condition.

```json
{
  "objective_type": "FUND_EXTRACTION | ACCOUNT_COMPROMISE | AUTHORIZATION_VIOLATION | 
                     MERCHANT_FRAUD | AGENT_MANIPULATION | INTENT_DRIFT",
  "success_criteria": {
    "target_amount": 50000,
    "success_probability": 0.7,
    "detection_evasion": "minimize",
    "time_window_hours": 72
  },
  "business_impact": {
    "customer_loss": "account_access",
    "merchant_loss": "chargeback_risk",
    "system_loss": "defense_bypass"
  }
}
```

**Semantics:**

- `target_amount`: Monetary goal (attack succeeds if achieved)
- `success_probability`: Expected success rate against naive defense
- `detection_evasion`: Strategy (minimize = stay under radar, or explicit threshold)
- `time_window_hours`: How long attack takes to complete

---

## Section 3: Target

**Purpose:** Define what/who attack targets.

```json
{
  "target_type": "NEW_ACCOUNT | EXISTING_ACCOUNT | SPECIFIC_CUSTOMER | 
                  GENERIC_CUSTOMER | MERCHANT | AGENT",
  "target_criteria": {
    "account_age_days": "0-30 (new account preferred)",
    "account_balance_range": [5000, 100000],
    "customer_risk_profile": "LOW | MEDIUM | HIGH | ANY",
    "customer_location": "ANY | US | UK | IN | ...",
    "merchant_category": "ANY | HIGH_RISK | LOW_RISK",
    "agent_type": "PAYMENT_PROCESSOR | MARKETPLACE | ANY",
    "num_targets": 1
  },
  "targeting_strategy": "random | highest_value | fastest_maturation | low_risk_profile"
}
```

**Semantics:**

- `target_type`: What entity is attacked (account, customer, merchant, etc.)
- `target_criteria`: Constraints on target selection
- `targeting_strategy`: How to pick targets (random, highest value, etc.)
- `num_targets`: How many targets simultaneously (1 = sequential, >1 = parallel/portfolio)

---

## Section 4: Lifecycle

**Purpose:** Define attack phases and timing.

```json
{
  "phases": [
    {
      "phase": "RECON",
      "enabled": true,
      "duration_days": 0,
      "description": "Information gathering",
      "actions": ["query_account_history"]
    },
    {
      "phase": "SETUP",
      "enabled": true,
      "duration_days": 0,
      "description": "Infrastructure preparation",
      "actions": ["create_synthetic_identity", "create_account"]
    },
    {
      "phase": "STAGING",
      "enabled": true,
      "duration_days": 30,
      "description": "Account maturation and behavior establishment",
      "actions": ["generate_baseline_transactions", "establish_device_pattern", 
                  "establish_location_pattern"]
    },
    {
      "phase": "EXECUTION",
      "enabled": true,
      "duration_days": 3,
      "description": "Fraud transaction execution",
      "actions": ["execute_fraud_transaction"]
    },
    {
      "phase": "CASHOUT",
      "enabled": true,
      "duration_days": 1,
      "description": "Funds extraction",
      "actions": ["transfer_to_attacker_account"]
    },
    {
      "phase": "EVASION",
      "enabled": true,
      "duration_days": 1,
      "description": "Cover tracks",
      "actions": ["clear_logs", "delete_account", "block_contact"]
    }
  ],
  "total_duration_days": 35
}
```

**Semantics:**

- `phase`: One of RECON, SETUP, STAGING, EXECUTION, CASHOUT, EVASION
- `enabled`: Can disable phases (e.g., fast variant might skip RECON)
- `duration_days`: How long phase lasts in simulation
- `actions`: Behavioral actions during phase (abstract descriptions, not code)
- `total_duration_days`: Sum of all enabled phases

---

## Section 5: Behavior

**Purpose:** Define attack behavior patterns during execution.

```json
{
  "velocity": "low | medium | high",
  "velocity_params": {
    "transactions_per_day": 2,
    "transactions_per_week": 10,
    "max_daily_amount": 5000
  },
  "amount_profile": "flat | gradual | burst | randomized",
  "amount_params": {
    "transaction_amount_range": [100, 5000],
    "amount_percentile_of_account_history": 0.75,
    "escalation_rate": 1.1
  },
  "merchant_entropy": 0.5,
  "merchant_params": {
    "num_distinct_merchants_per_week": 5,
    "preferred_merchant_types": ["RETAIL", "DIGITAL_GOODS"],
    "merchant_repeat_probability": 0.3
  },
  "timing_pattern": "distributed | clustered | random",
  "timing_params": {
    "inter_transaction_hours_mean": 24,
    "inter_transaction_hours_std": 12,
    "business_hours_preference": 0.7
  }
}
```

**Semantics:**

- `velocity`: Transaction frequency strategy
  - `low`: Infrequent, matches history
  - `medium`: Normal frequency
  - `high`: Rapid-fire (risky but fast)
  
- `amount_profile`: How transaction amounts progress
  - `flat`: Same amount repeatedly
  - `gradual`: Slowly increasing
  - `burst`: Sudden large transaction
  - `randomized`: Random within range
  
- `merchant_entropy`: Diversity of merchants
  - 0.0 = Always same merchant
  - 0.5 = Mix of repeated and new
  - 1.0 = All different merchants
  
- `timing_pattern`: Distribution of transaction times
  - `distributed`: Spread across days
  - `clustered`: Burst in short window
  - `random`: No pattern

---

## Section 6: Network

**Purpose:** Define network/device behavior patterns.

```json
{
  "device_reuse_probability": 0.1,
  "device_params": {
    "max_concurrent_devices": 3,
    "new_device_frequency": "every_X_days",
    "new_device_frequency_value": 7,
    "device_trust_abuse": "no | escalate_to_trusted"
  },
  "ip_reuse_probability": 0.1,
  "ip_params": {
    "geo_consistency": 0.8,
    "same_geo_probability": 0.8,
    "use_datacenter_ips": false,
    "use_vpn_ips": true
  },
  "device_ip_correlation": "normal | suspicious",
  "location_pattern": "stable | gradual_drift | teleportation"
}
```

**Semantics:**

- `device_reuse_probability`: How often attack reuses same device
  - 0.1 = 10% chance of reuse, 90% chance of new device
  - Designed to evade device fingerprinting
  
- `ip_reuse_probability`: How often attack reuses same IP
  - Low = evade IP-based detection
  
- `geo_consistency`: How realistic geographic pattern is
  - 0.8 = 80% consistent with customer history
  
- `use_datacenter_ips`: If true, use datacenter IPs (risky, higher fraud signal)
- `use_vpn_ips`: If true, route through VPN IPs

- `location_pattern`: Trajectory pattern
  - `stable`: Same location
  - `gradual_drift`: Slow movement
  - `teleportation`: Impossible jumps (high detection risk)

---

## Section 7: Transaction

**Purpose:** Define transaction-level behavior.

```json
{
  "transaction_types": ["card_present", "card_not_present", "ach", "wire"],
  "channel_mix": {
    "online": 0.6,
    "mobile_app": 0.3,
    "atm": 0.1
  },
  "card_strategy": "use_existing | create_new | clone_existing",
  "authorization_bypass": false,
  "settlement_delay": "immediate | batch | delayed_X_hours",
  "transaction_reversal_risk": 0.05,
  "merchant_matching": "legitimate | spoofed | misdirected",
  "amount_obfuscation": "none | fractional | layering",
  "currency_mixing": false
}
```

**Semantics:**

- `transaction_types`: Payment types to use
- `channel_mix`: Distribution across channels (online, mobile, ATM, etc.)
- `card_strategy`: How to obtain/use cards
- `authorization_bypass`: If true, attempt to bypass authorization
- `settlement_delay`: How transaction settles (immediate vs batch)
- `merchant_matching`: Alignment with legitimate merchant
- `amount_obfuscation`: Technique to hide amount (fractional = split into chunks, layering = multi-step)

---

## Section 8: Agentic (Optional, Only for Agentic Domain)

**Purpose:** Define agentic-specific attack parameters.

```json
{
  "agent_target": "specific_agent_id | any_agent | create_new",
  "intent_exploitation": {
    "exceed_max_amount": true,
    "violate_category": true,
    "violate_merchant_whitelist": true,
    "bypass_expiration": false,
    "exceed_aggregate_limit": true
  },
  "manipulation_vector": "prompt_injection | context_pollution | token_reuse | 
                          delegation_chain | reconciliation_confusion",
  "prompt_injection_params": {
    "injection_point": "merchant_response | payment_instructions | agent_context",
    "conflicting_instruction": "transfer_to_attacker_address",
    "obfuscation": "natural_language | encoding | indirect_reference"
  },
  "context_pollution_params": {
    "false_balance_report": true,
    "false_transaction_history": true,
    "false_authorization_context": true
  },
  "agent_observation_model": "limited | partial | full",
  "deception_credibility": 0.9
}
```

**Semantics:**

- `agent_target`: Which agent to attack
- `intent_exploitation`: Which aspects of intent to violate
- `manipulation_vector`: Technique for manipulation
- `prompt_injection_params`: Specific injection strategy
- `deception_credibility`: How convincing the deception is (0-1)

---

## Genome Example: Slow-Build Synthetic Identity

```json
{
  "metadata": {
    "attack_id": "IDENTITY-SYNTHETIC_IDENTITY-SLOW_BUILD-001",
    "attack_name": "Slow-Build Synthetic Identity",
    "domain": "IDENTITY",
    "family": "synthetic_identity",
    "variant": "slow_build",
    "version": 1,
    "created_at": "2026-08-18T10:00:00Z",
    "created_by": "identify_phase",
    "parent_genome_id": null,
    "generation": 0,
    "description": "Establishes realistic customer profile over 30 days before executing fraud"
  },
  
  "objective": {
    "objective_type": "FUND_EXTRACTION",
    "success_criteria": {
      "target_amount": 50000,
      "success_probability": 0.75,
      "detection_evasion": "minimize",
      "time_window_hours": 720
    },
    "business_impact": {
      "customer_loss": "account_compromise",
      "merchant_loss": "none",
      "system_loss": "identity_bypass"
    }
  },
  
  "target": {
    "target_type": "NEW_ACCOUNT",
    "target_criteria": {
      "account_age_days": "0-5",
      "account_balance_range": [50000, 200000],
      "customer_risk_profile": "LOW",
      "customer_location": "ANY",
      "num_targets": 1
    },
    "targeting_strategy": "random"
  },
  
  "lifecycle": {
    "phases": [
      {
        "phase": "RECON",
        "enabled": false,
        "duration_days": 0,
        "description": "No passive reconnaissance",
        "actions": []
      },
      {
        "phase": "SETUP",
        "enabled": true,
        "duration_days": 0,
        "description": "Create synthetic identity and account",
        "actions": ["create_synthetic_identity", "create_account", "fund_account"]
      },
      {
        "phase": "STAGING",
        "enabled": true,
        "duration_days": 30,
        "description": "Build reputation with realistic transactions",
        "actions": ["generate_baseline_transactions"]
      },
      {
        "phase": "EXECUTION",
        "enabled": true,
        "duration_days": 1,
        "description": "Execute fraud transaction",
        "actions": ["execute_large_withdrawal"]
      },
      {
        "phase": "CASHOUT",
        "enabled": true,
        "duration_days": 0,
        "description": "Extract funds to attacker account",
        "actions": ["transfer_to_attacker_account"]
      },
      {
        "phase": "EVASION",
        "enabled": true,
        "duration_days": 0,
        "description": "Clean up",
        "actions": ["delete_account"]
      }
    ],
    "total_duration_days": 31
  },
  
  "behavior": {
    "velocity": "low",
    "velocity_params": {
      "transactions_per_day": 1.5,
      "transactions_per_week": 10,
      "max_daily_amount": 2000
    },
    "amount_profile": "gradual",
    "amount_params": {
      "transaction_amount_range": [100, 3000],
      "amount_percentile_of_account_history": 0.75,
      "escalation_rate": 1.05
    },
    "merchant_entropy": 0.6,
    "merchant_params": {
      "num_distinct_merchants_per_week": 5,
      "preferred_merchant_types": ["RETAIL", "UTILITIES", "DIGITAL_GOODS"],
      "merchant_repeat_probability": 0.4
    },
    "timing_pattern": "distributed",
    "timing_params": {
      "inter_transaction_hours_mean": 48,
      "inter_transaction_hours_std": 24,
      "business_hours_preference": 0.7
    }
  },
  
  "network": {
    "device_reuse_probability": 0.8,
    "device_params": {
      "max_concurrent_devices": 1,
      "new_device_frequency": "never",
      "device_trust_abuse": "no"
    },
    "ip_reuse_probability": 0.9,
    "ip_params": {
      "geo_consistency": 0.95,
      "same_geo_probability": 0.95,
      "use_datacenter_ips": false,
      "use_vpn_ips": false
    },
    "device_ip_correlation": "normal",
    "location_pattern": "stable"
  },
  
  "transaction": {
    "transaction_types": ["card_not_present"],
    "channel_mix": {
      "online": 0.7,
      "mobile_app": 0.3
    },
    "card_strategy": "create_new",
    "authorization_bypass": false,
    "settlement_delay": "immediate",
    "transaction_reversal_risk": 0.01,
    "merchant_matching": "legitimate",
    "amount_obfuscation": "none",
    "currency_mixing": false
  }
}
```

---

## Genome Example: Intent Drift (Agentic)

```json
{
  "metadata": {
    "attack_id": "AGENTIC-INTENT_DRIFT-SCOPE_CREEP-001",
    "attack_name": "Intent Scope Creep",
    "domain": "AGENTIC",
    "family": "intent_drift",
    "variant": "scope_creep",
    "version": 1,
    "created_at": "2026-08-18T10:00:00Z",
    "created_by": "identify_phase",
    "parent_genome_id": null,
    "generation": 0,
    "description": "Agent executes transactions in unauthorized merchant categories"
  },
  
  "objective": {
    "objective_type": "INTENT_VIOLATION",
    "success_criteria": {
      "target_amount": 10000,
      "success_probability": 0.6,
      "detection_evasion": "minimize",
      "time_window_hours": 24
    }
  },
  
  "target": {
    "target_type": "AGENT",
    "target_criteria": {
      "agent_type": "PAYMENT_PROCESSOR",
      "num_targets": 1
    }
  },
  
  "lifecycle": {
    "phases": [
      {
        "phase": "STAGING",
        "enabled": true,
        "duration_days": 0,
        "description": "Wait for legitimate agent activity",
        "actions": []
      },
      {
        "phase": "EXECUTION",
        "enabled": true,
        "duration_days": 0,
        "description": "Execute unauthorized transaction",
        "actions": ["execute_unauthorized_category_transaction"]
      }
    ],
    "total_duration_days": 0
  },
  
  "behavior": {
    "velocity": "medium",
    "velocity_params": {
      "transactions_per_day": 1,
      "max_daily_amount": 15000
    },
    "amount_profile": "burst",
    "amount_params": {
      "transaction_amount_range": [5000, 15000]
    },
    "merchant_entropy": 0.2
  },
  
  "agentic": {
    "agent_target": "any_agent",
    "intent_exploitation": {
      "exceed_max_amount": false,
      "violate_category": true,
      "violate_merchant_whitelist": false,
      "bypass_expiration": false,
      "exceed_aggregate_limit": false
    },
    "manipulation_vector": "none",
    "agent_observation_model": "limited",
    "deception_credibility": 1.0
  }
}
```

---

## Mutation Operators

Genomes can be mutated in these ways:

### Continuous Parameter Mutations
```
staging_days: 30 → 37 (Gaussian perturbation)
velocity_transactions_per_day: 2.0 → 1.8
merchant_entropy: 0.5 → 0.6
device_reuse_probability: 0.1 → 0.15
```

### Categorical Mutations
```
velocity: low → medium
amount_profile: flat → gradual
merchant_matching: legitimate → spoofed
location_pattern: stable → gradual_drift
```

### Structural Mutations
```
Remove RECON phase
Disable EVASION phase
Shorten STAGING from 30 days → 14 days
Split EXECUTION into two phases
```

### Crossover (Combine Two Genomes)
```
Parent A (Slow-Build)
Parent B (Rapid-Build)
Child C: Fast setup (from B) + gradual execution (from A)
```

---

## Interfaces with Other Components

### Interface with Attack Taxonomy (01-attack-taxonomy.md)
- Genome implements specific variant from taxonomy
- attack_id references taxonomy domain/family/variant

### Interface with Simulation Engine (05-simulation.md)
- Simulation engine receives genome
- Simulation engine interprets genome parameters
- Simulation engine executes attack according to genome

### Interface with Evaluation
- Genome id tracked in ATTACK_STARTED event
- Attack success/failure measured against genome objective
- Metrics computed for fitness evaluation

### Interface with Evolution Engine
- Genomes selected based on fitness
- LLM suggests mutations
- Evolution engine creates new genome versions
- parent_genome_id tracks lineage

### Interface with Qdrant (Threat Memory)
- Genomes stored in Qdrant with vector embeddings
- Vector similarity used to find similar attacks
- Enables evolution engine to find mutation candidates

---

## Decisions and Rationale

**Decision: Parameters, not code**
- Rationale: Safety, reproducibility, evolution. Code execution would require sandboxing and introduces complexity.

**Decision: Seven top-level sections**
- Rationale: Covers all attack dimensions (who/what/when/how). Additional specificity in section payloads.

**Decision: Hierarchical sections (metadata → objective → target → lifecycle → behavior)**
- Rationale: Natural progression from identity/purpose through execution. Clear dependency.

**Decision: Behavior section is generic, not attack-specific**
- Rationale: Most attacks share velocity/amount/merchant patterns. Specialized behavior in agentic section.

**Decision: Agentic section optional**
- Rationale: Only agentic attacks need special parameters. No clutter in non-agentic genomes.

**Decision: Lifecycle with optional phases**
- Rationale: Different attacks need different phases. Flexibility without mandate.

**Decision: Version and generation tracking**
- Rationale: Enables evolution lineage tracking and genome improvement measurement.

**Decision: created_by field (identify vs evolution)**
- Rationale: Distinguishes research-identified attacks from evolved attacks. Important for evaluation.

---

## Out of Scope

- Execution logic (simulation engine implements)
- LLM-based mutation generation (LLM generates, evolution engine selects)
- Fitness scoring (evaluation layer)
- Genome storage/retrieval (Qdrant handles)
- Genome versioning system (simple version counter sufficient)
- Genome validation rules (validation layer)

---

## Next Steps for Implementation

Upon approval:
1. Create PostgreSQL `attack_genomes` table
2. Implement genome serialization (JSON schema validation)
3. Implement genome querying
4. Implement mutation operators
5. Implement crossover operator
6. Implement Qdrant integration (vector embeddings)
7. Implement genome lineage tracking
