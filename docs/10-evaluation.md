# FRAUDWAR Evaluation Engine

## Purpose

Define the Evaluation Engine that measures attack success, Blue Team accuracy, and attack-generation fidelity. The Evaluation Engine transforms raw simulation results into metrics that inform the closed-loop: fitness scores guide evolution, accuracy metrics demonstrate improvement, and fidelity assessment validates realism. Evaluation is post-simulation (never during), ensuring objective measurement based on ground_truth labels.

## Scope

This document defines:
- Metric definitions and computation
- Fitness scoring for evolution
- Detection accuracy metrics
- Attack success metrics
- Fidelity and behavioral consistency assessment
- Novelty scoring
- Held-out evaluation strategy
- Baseline generation and reproducibility
- Separate metrics for independent analysis

Out of scope:
- Real-time detection (see blue-team.md)
- Attack orchestration (see red-team.md)
- Genome design (see attack-genome.md)
- Evolution algorithm (see evolution.md)
- Simulation execution (see simulation.md)
- Report visualization (frontend responsibility)

---

## Responsibilities

The Evaluation Engine has five core responsibilities:

### 1. Attack Success Measurement

**Input:** Event log with TRANSACTION events (all labeled with ground_truth and attack_id)

**Process:**
```
For each attack (identified by attack_id):
  1. Query event log for all TRANSACTION events with this attack_id
  2. Identify target accounts (from ATTACK_STARTED event)
  3. Compute:
     - funds_target = total amount in attack transactions
     - funds_moved = amount of transactions not BLOCKED/REVERSED
     - funds_retrieved = amount successfully received by attacker
     - attack_success_rate = funds_moved / funds_target
     - economic_impact = funds_moved - reversals
  4. Compare to genome.objective.success_criteria
  5. Assign attack_success score ∈ [0, 1]
```

**Output:** Per-attack success metric

### 2. Detection Accuracy Measurement

**Input:** Event log with TRANSACTION + DETECTION + MITIGATION events + ground_truth labels

**Process:**
```
Build confusion matrix:
  TP = count(ground_truth=FRAUD AND detection=TRUE)
  FP = count(ground_truth=LEGITIMATE AND detection=TRUE)
  TN = count(ground_truth=LEGITIMATE AND detection=FALSE)
  FN = count(ground_truth=FRAUD AND detection=FALSE)

Compute metrics:
  precision = TP / (TP + FP) if (TP + FP) > 0 else 0
  recall = TP / (TP + FN) if (TP + FN) > 0 else 0
  f1 = 2 × (precision × recall) / (precision + recall)
  roc_auc = probability model ranks fraud higher than legitimate
  false_positive_rate = FP / (FP + TN)
```

**Output:** System-level detection metrics

### 3. Evasion Rate Computation

**Input:** Per-attack ground_truth fraud detection

**Process:**
```
For each attack (identified by attack_id):
  fraud_transactions = count(ground_truth=FRAUD for this attack)
  detected_transactions = count(detection=TRUE for this attack)
  evasion_rate = 1 - (detected_transactions / fraud_transactions)
  
  OR equivalently:
  evasion_rate = count(ground_truth=FRAUD AND detection=FALSE) / fraud_transactions
```

**Interpretation:**
- evasion_rate = 0.0: Attack completely detected
- evasion_rate = 0.5: 50% of attack evaded detection
- evasion_rate = 1.0: Attack completely evaded

**Output:** Per-attack evasion metric

### 4. Fidelity Assessment

**Input:** Generated transaction attributes (amounts, merchants, channels, times)

**Process:**

#### 4.1 Reference Fraud Similarity (Primary)
```
1. Collect FROZEN reference fraud dataset:
   - Use ONLY bootstrap fraud (2000 examples, frozen)
   - Do NOT automatically include simulation-generated fraud
   - If intentionally updated to new benchmark, must be explicitly versioned

2. For each dimension:
   a. Amount distribution:
      - Compute Wasserstein distance between:
        * Attack transaction amounts
        * Reference fraud amounts
      - Lower distance = more similar (better fidelity)
      
   b. Merchant category distribution:
      - Compute χ² (chi-squared) test between:
        * Attack category frequency
        * Reference category frequency
      - Lower χ² = more similar
      
   c. Time-of-day distribution:
      - Compute KS (Kolmogorov-Smirnov) test between:
        * Attack transaction times (binned by hour)
        * Reference fraud times
      - Lower KS = more similar
      
   d. Device reuse patterns:
      - Compute proportion of reused devices:
        * Attack: count unique devices / count transactions
        * Reference: compute same
      - Closer proportions = more similar
      
   e. IP reuse patterns:
      - Similar to device reuse

3. Aggregate dimensions:
   reference_fraud_similarity = mean(similarities across dimensions)
   reference_fraud_similarity ∈ [0, 1] (normalized via 1 - distance/max_distance)
```

#### 4.2 Behavioral/Temporal Consistency (Secondary)
```
1. For each target account:
   a. Load customer profile (from baseline generation)
   b. Compare attack to profile:
      - Amount: is attack amount within historical range?
      - Merchant: does attack prefer target's usual categories?
      - Time-of-day: does attack respect target's typical transaction times?
      - Device/IP: does attack respect target's device/IP reuse patterns?
   
   c. Consistency score for each dimension ∈ [0, 1]
      - 1.0 = perfectly consistent with profile
      - 0.5 = somewhat consistent
      - 0.0 = completely inconsistent
      
   d. Aggregate: behavioral_consistency = mean across dimensions

2. Temporal consistency:
   a. Transaction velocity:
      - Is attack velocity consistent with target profile?
      - Variance in inter-transaction times reasonable?
   
   b. Progression:
      - If amount_profile=GRADUAL, do amounts actually increase?
      - If amount_profile=BURST, is concentration visible?
      - Temporal coherence score ∈ [0, 1]

3. Combine:
   temporal_consistency = mean(velocity_consistency, progression_consistency)
```

#### 4.3 Final Fidelity Score
```
fidelity_score = 0.60 × reference_fraud_similarity + 0.40 × behavioral_consistency

fidelity_score ∈ [0, 1]
- High fidelity (0.75+): Realistic fraud
- Moderate fidelity (0.50-0.74): Reasonable but identifiable
- Low fidelity (<0.50): Unrealistic, obviously fraudulent
```

**Important:** Fidelity does NOT compare to legitimate transactions. Only reference fraud.

**Output:** Per-attack fidelity metric

### 5. Fitness Scoring (For Evolution)

**Input:** attack_success, evasion_rate, fidelity, novelty metrics

**Process:**
```
fitness_score = 0.40 × attack_success
              + 0.30 × evasion_rate
              + 0.20 × fidelity_score
              + 0.10 × novelty_score

All components ∈ [0, 1]
fitness_score ∈ [0, 1]

Rationale:
  0.40 × attack_success:    Primary objective (fund extraction)
  0.30 × evasion_rate:      Critical defensive concern
  0.20 × fidelity_score:    Realism (ensure realistic for stress-testing)
  0.10 × novelty_score:     Exploration (avoid converging to same attack)
```

**Output:** Single fitness score used by Evolution Engine

---

## Inputs

### 1. Event Log (Complete)

**Source:** Simulation Engine

**Contents:**
```json
{
  "events": [
    {
      "event_type": "ENTITY_CREATED",
      "entity_id": "acct_123",
      "timestamp": "2024-01-01T10:00:00Z"
    },
    {
      "event_type": "TRANSACTION",
      "transaction_id": "tx_001",
      "account_id": "acct_123",
      "amount": 1500.00,
      "timestamp": "2024-01-05T14:30:00Z",
      "ground_truth": "FRAUD",
      "attack_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-001"
    },
    {
      "event_type": "DETECTION",
      "transaction_id": "tx_001",
      "risk_score": 0.82,
      "timestamp": "2024-01-05T14:30:01Z"
    },
    {
      "event_type": "MITIGATION",
      "detection_id": "det_001",
      "action": "BLOCK",
      "timestamp": "2024-01-05T14:30:02Z"
    },
    ...
  ]
}
```

**Critical Fields:**
- ground_truth: FRAUD or LEGITIMATE (Blue Team never sees this during simulation)
- attack_id: Reference to attack campaign (Blue Team never sees this)
- detection: Boolean (True/False)
- mitigation action: BLOCK/REVIEW/ALLOW

### 2. Attack Metadata

**From ATTACK_STARTED events:**
```json
{
  "attack_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-001",
  "genome_id": "...",
  "target_accounts": ["acct_123", "acct_456"],
  "scheduled_duration_days": 30,
  "scheduled_start_day": 10
}
```

### 3. FROZEN Reference Fraud Dataset

**Source:** Bootstrap training data (frozen, never auto-updated)

**Definition:**
- ~2000 hand-curated fraud examples from initial training dataset
- Fixed snapshot used for fidelity comparison across all generations
- Does NOT automatically incorporate simulation-generated fraud

**Used for:** Fidelity assessment (primary benchmark)

**Important:** This dataset is FROZEN. If simulation-generated fraud is intentionally added to create a new reference, it must be:
1. Explicitly decided and versioned as new benchmark
2. Documented with training date and data composition
3. Not silently incorporated

### 4. Customer Behavioral Profiles

**Source:** Baseline generation (customer-specific preferences)

**Used for:** Behavioral consistency assessment

### 5. Novelty Baseline

**Source:** Parent genome (or seed genomes for Gen 0)

**Used for:** Novelty scoring

---

## Frozen Reference Fraud vs. Simulation-Generated Fraud

**Critical Architectural Decision:** The primary fidelity benchmark remains frozen and does NOT automatically incorporate simulation-generated fraud.

### FROZEN REFERENCE DATA (Primary Benchmark)

**Definition:**
- Bootstrap fraud dataset: ~2000 hand-curated fraud examples
- Locked at start of project
- Used to evaluate ALL generations (0, 1, 2, 3, ...)

**Uses:**
- Fidelity assessment (primary benchmark for all attacks)
- CTGAN training data (initial model)

**Does NOT change:**
- Generations do NOT silently update the reference
- Evaluation ENGINE compares all attacks to same frozen reference

### SIMULATION-GENERATED FRAUD (Secondary Data)

**Definition:**
- Fraud transactions from previous simulations
- Attacks that evaded Blue Team detection (ground_truth=FRAUD but detection=FALSE)
- Created during simulation execution

**Uses:**
- Blue Team retraining (data source for new model versions)
- Optional generative model retraining (explicit decision required)
- Exploratory analysis and diagnosis
- Understanding what evaded detection

**Does NOT become:**
- Automatic update to fidelity benchmark
- Part of reference fraud unless explicitly decided and versioned

### Intentional Benchmark Updates (Optional)

If project decides to create new reference benchmark (e.g., after 5 simulations):
1. Explicitly select and curate new reference dataset
2. Version as new benchmark (e.g., "reference_v2")
3. Document composition and rationale
4. Declare in project records
5. Use new benchmark for subsequent generations

This maintains auditability and prevents silent drift.

---

## Outputs

### 1. Attack-Level Metrics

**Computed per attack (per genome):**

```json
{
  "attack_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-001",
  "genome_id": "...",
  "simulation_id": "sim_gen1_001",
  
  "success_metrics": {
    "target_accounts": 5,
    "transactions_attempted": 245,
    "transactions_blocked": 37,
    "transactions_detected": 45,
    "transactions_allowed": 200,
    "funds_target": 150000.00,
    "funds_moved": 120000.00,
    "funds_reversed": 8000.00,
    "attack_success": 0.80,
    "economic_impact": 112000.00
  },
  
  "detection_metrics": {
    "detection_rate": 0.18,
    "evasion_rate": 0.82,
    "detection_latency_hours": 120
  },
  
  "fidelity_metrics": {
    "reference_fraud_similarity": 0.78,
    "behavioral_consistency": 0.72,
    "fidelity_score": 0.75
  },
  
  "novelty_metrics": {
    "parent_genome_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-000",
    "generation": 1,
    "hamming_distance": 3,
    "novelty_score": 0.65
  },
  
  "fitness": {
    "fitness_score": 0.72,
    "component_breakdown": {
      "attack_success_contribution": 0.32,
      "evasion_contribution": 0.25,
      "fidelity_contribution": 0.15,
      "novelty_contribution": 0.06
    }
  }
}
```

### 2. System-Level Metrics (Blue Team Accuracy)

**Computed across all transactions:**

```json
{
  "simulation_id": "sim_gen1_001",
  "blue_team_version": "lightgbm_v2",
  
  "detection_performance": {
    "precision": 0.87,
    "recall": 0.82,
    "f1": 0.84,
    "roc_auc": 0.91,
    "false_positive_rate": 0.08,
    "true_positive_rate": 0.82,
    "true_negative_rate": 0.92
  },
  
  "classification_summary": {
    "total_transactions": 17543,
    "legitimate_transactions": 17298,
    "fraud_transactions": 245,
    "true_positives": 200,
    "false_positives": 30,
    "true_negatives": 17268,
    "false_negatives": 45
  },
  
  "mitigation_performance": {
    "detected_fraud": 200,
    "blocked": 180,
    "reviewed": 15,
    "allowed_despite_detection": 5,
    "block_rate": 0.90,
    "mitigation_effectiveness": 0.90
  }
}
```

### 3. Generalization Testing Results

**Comparison: training set vs. held-out test set**

```json
{
  "simulation_id": "sim_gen1_001",
  "blue_team_version": "lightgbm_v2",
  
  "training_performance": {
    "precision": 0.87,
    "recall": 0.82,
    "f1": 0.84,
    "data_split": "Used for training (never held-out)"
  },
  
  "generalization_performance": {
    "precision_on_held_out": 0.84,
    "recall_on_held_out": 0.79,
    "f1_on_held_out": 0.81,
    "data_split": "Never used for training, from bootstrap + sim reserves",
    "degradation": {
      "precision_loss": 0.03,
      "recall_loss": 0.03,
      "f1_loss": 0.03
    }
  },
  
  "analysis": {
    "overfitting_detected": false,
    "generalization_quality": "GOOD",
    "notes": "Model performs consistently on unseen attacks"
  }
}
```

### 4. Population Fitness Report (For Evolution)

**Ranked population for next generation:**

```json
{
  "generation": 1,
  "simulation_completed": "2024-01-30T18:00:00Z",
  "population_fitness": [
    {
      "rank": 1,
      "genome_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-001",
      "attack_id": "...",
      "fitness_score": 0.75,
      "attack_success": 0.80,
      "evasion_rate": 0.82,
      "fidelity_score": 0.75,
      "novelty_score": 0.65
    },
    {
      "rank": 2,
      "genome_id": "PAYMENT-TRANSACTION-VELOCITY-001",
      "fitness_score": 0.72,
      ...
    },
    ...
  ],
  "best_genome": "IDENTITY-SYNTHETIC-SLOW_BUILD-001",
  "best_fitness": 0.75
}
```

---

## Data Flow

```
Simulation Completes
    │
    ├─ Event log with all transactions
    ├─ ground_truth labels (revealed post-sim)
    ├─ attack_id labels (revealed post-sim)
    └─ Blue Team decisions (detection, mitigation)
    │
    ↓
Evaluation Engine: Load Data
    ├─ Load event log from database
    ├─ Load reference fraud dataset
    ├─ Load customer profiles
    ├─ Load genomes with metadata
    └─ Load Blue Team model
    │
    ↓
Compute Attack Success Metrics
    │
    For each attack_id:
    ├─ Query transactions with this attack_id
    ├─ Compute funds_moved, attack_success
    ├─ Compare to objective
    └─ Store in results
    │
    ↓
Compute Detection Accuracy Metrics
    │
    ├─ Build confusion matrix (TP, FP, TN, FN)
    ├─ Compute precision, recall, F1, AUC
    ├─ Compute false positive rate
    └─ Store system-level results
    │
    ↓
Compute Evasion Rates
    │
    For each attack_id:
    ├─ Count fraud transactions detected
    ├─ Compute evasion_rate = 1 - detection_rate
    └─ Store per-attack results
    │
    ↓
Assess Fidelity
    │
    For each attack_id:
    │
    ├─ Dimension 1: Reference Fraud Similarity
    │  ├─ Extract amounts, merchants, channels, times, devices, IPs
    │  ├─ Compare to reference fraud distributions
    │  ├─ Compute Wasserstein / χ² / KS distances
    │  └─ Aggregate to similarity score
    │
    ├─ Dimension 2: Behavioral Consistency
    │  ├─ Load target account profiles
    │  ├─ Compare attack to profile (amount, merchant, time, device, ip)
    │  ├─ Compute consistency scores per dimension
    │  └─ Aggregate to behavioral score
    │
    ├─ Combine:
    │  fidelity = 0.6 × reference_fraud_similarity + 0.4 × behavioral_consistency
    │
    └─ Store per-attack results
    │
    ↓
Compute Novelty
    │
    For each attack_id:
    ├─ Load parent genome
    ├─ Compute hamming_distance (parameters changed)
    ├─ novelty_score = 0.50 + 0.45 × (hamming_distance / max_distance)
    ├─ Cap at 0.95
    └─ Store per-attack results
    │
    ↓
Compute Fitness Scores
    │
    For each attack_id:
    ├─ fitness_score = 0.40 × attack_success
    │                + 0.30 × evasion_rate
    │                + 0.20 × fidelity_score
    │                + 0.10 × novelty_score
    │
    └─ Store per-attack results
    │
    ↓
Assess Generalization
    │
    ├─ Evaluate on held-out test set (never trained)
    ├─ Compare metrics: training vs. generalization
    ├─ Compute degradation
    ├─ Detect overfitting
    └─ Report generalization quality
    │
    ↓
Generate Reports
    │
    ├─ Population fitness ranking (for Evolution)
    ├─ Attack-level metrics (per genome)
    ├─ System-level metrics (Blue Team accuracy)
    ├─ Generalization testing results
    └─ Lineage genealogy (for visualization)
    │
    ↓
Provide to Evolution Engine
    └─ Ranked genomes with fitness scores for next generation
```

---

## Internal Components

### 1. Metric Computer

**Responsibility:** Compute individual metrics

**Interface:**
```python
class MetricComputer:
  def compute_attack_success(self, attack_events) -> float:
    """Compute attack_success ∈ [0, 1]."""
  
  def compute_evasion_rate(self, attack_events) -> float:
    """Compute evasion_rate ∈ [0, 1]."""
  
  def compute_detection_accuracy(self, all_events) -> Dict:
    """Compute precision, recall, F1, AUC."""
  
  def compute_fidelity(self, attack_transactions, reference_fraud) -> float:
    """Compute fidelity_score ∈ [0, 1]."""
  
  def compute_novelty(self, genome, parent_genome) -> float:
    """Compute novelty_score ∈ [0, 1]."""
```

### 2. Confusion Matrix Builder

**Responsibility:** Construct TP/FP/TN/FN from event log

**Interface:**
```python
class ConfusionMatrixBuilder:
  def build_matrix(self, events) -> Dict:
    """
    Returns: {
      "TP": int,
      "FP": int,
      "TN": int,
      "FN": int
    }
    """
  
  def compute_metrics(self, matrix) -> Dict:
    """Compute precision, recall, F1, AUC from matrix."""
```

### 3. Fidelity Analyzer

**Responsibility:** Assess statistical realism

**Interface:**
```python
class FidelityAnalyzer:
  def compute_reference_fraud_similarity(
    self,
    attack_transactions,
    reference_transactions
  ) -> float:
    """Compare distributions via Wasserstein/χ²/KS."""
  
  def compute_behavioral_consistency(
    self,
    attack_transactions,
    customer_profile
  ) -> float:
    """Compare to customer's historical behavior."""
```

### 4. Novelty Scorer

**Responsibility:** Measure genome variation

**Interface:**
```python
class NoveltyScorer:
  def compute_hamming_distance(self, genome_a, genome_b) -> int:
    """Count parameters that differ."""
  
  def score_novelty(self, hamming_distance, max_distance=20) -> float:
    """novelty = 0.50 + 0.45 × (distance / max_distance)."""
```

### 5. Fitness Aggregator

**Responsibility:** Combine metrics into fitness score

**Interface:**
```python
class FitnessAggregator:
  def compute_fitness(
    self,
    attack_success: float,
    evasion_rate: float,
    fidelity_score: float,
    novelty_score: float
  ) -> Dict:
    """
    Returns: {
      "fitness_score": float,
      "component_breakdown": {
        "attack_success_contribution": float,
        ...
      }
    }
    """
```

### 6. Generalization Tester

**Responsibility:** Evaluate on held-out data

**Interface:**
```python
class GeneralizationTester:
  def evaluate_on_held_out(self, blue_team_model, held_out_events) -> Dict:
    """Compute metrics on held-out set (never trained)."""
  
  def compare_train_test(self, train_metrics, test_metrics) -> Dict:
    """Compare: degradation, overfitting detection."""
```

### 7. Report Generator

**Responsibility:** Format results for consumption

**Interface:**
```python
class ReportGenerator:
  def generate_attack_report(self, attack_id) -> Dict:
    """Per-attack metrics."""
  
  def generate_system_report(self) -> Dict:
    """System-level Blue Team accuracy."""
  
  def generate_population_fitness(self, all_attacks) -> List[Dict]:
    """Ranked population for Evolution."""
```

---

## Algorithms/Models

### 1. Attack Success Computation

**Input:** TRANSACTION events for attack_id + MITIGATION events

**Algorithm:**
```
funds_target = 0
funds_moved = 0
funds_reversed = 0

For each TRANSACTION event with this attack_id and ground_truth=FRAUD:
  funds_target += transaction.amount
  
  if MITIGATION.action == BLOCK:
    # Transaction denied, no funds move
    funds_moved += 0
  elif MITIGATION.action == REVIEW:
    # Held for manual review, assume eventually caught
    funds_moved += 0
  elif MITIGATION.action == ALLOW:
    # Transaction proceeded
    funds_moved += transaction.amount

For each MITIGATION event that REVERSE:
  funds_reversed += transaction.amount

attack_success = funds_moved / funds_target if funds_target > 0 else 0
economic_impact = funds_moved - funds_reversed
```

### 2. Fidelity: Reference Fraud Similarity

**Algorithm (Wasserstein for amounts):**
```
attack_amounts = [tx.amount for tx in attack_transactions]
reference_amounts = [tx.amount for tx in reference_fraud_transactions]

# Compute empirical CDFs
cdf_attack = empirical_cdf(attack_amounts)
cdf_reference = empirical_cdf(reference_amounts)

# Wasserstein distance (area between CDFs)
wasserstein_distance = integral(|cdf_attack - cdf_reference|)

# Normalize: convert distance to similarity [0, 1]
max_distance = max(reference_amounts) - min(reference_amounts)
amount_similarity = 1 - min(wasserstein_distance / max_distance, 1.0)
```

**Algorithm (χ² for merchant categories):**
```
attack_category_freq = frequency(attack_transactions.merchant_category)
reference_category_freq = frequency(reference_fraud.merchant_category)

# Chi-squared test statistic
chi2 = sum((observed - expected)^2 / expected)

# Convert to similarity
category_similarity = 1 - min(chi2 / max_chi2, 1.0)
```

**Aggregation:**
```
dimensions = [
  amount_similarity,
  merchant_similarity,
  channel_similarity,
  time_similarity,
  device_reuse_similarity,
  ip_reuse_similarity
]

reference_fraud_similarity = mean(dimensions)
```

### 3. Fidelity: Behavioral Consistency

**Algorithm:**
```
For each target_account in attack:
  profile = load_customer_profile(target_account)
  
  consistency_scores = []
  
  # Dimension 1: Amount
  if profile.amount_range.min <= attack.mean_amount <= profile.amount_range.max:
    amount_consistency = 1.0
  elif profile.amount_range.min <= attack.mean_amount <= profile.amount_range.max * 1.5:
    amount_consistency = 0.7  # Slightly high
  else:
    amount_consistency = 0.3  # Very different
  consistency_scores.append(amount_consistency)
  
  # Dimension 2: Merchant categories
  attack_category_set = set(attack.merchant_categories)
  profile_category_set = set(profile.usual_categories)
  overlap = len(attack_category_set & profile_category_set) / len(attack_category_set)
  consistency_scores.append(overlap)
  
  # Dimension 3: Time-of-day
  attack_times = [tx.time_of_day for tx in attack_transactions]
  profile_times = profile.usual_times_of_day  # e.g., [9am, 2pm, 7pm]
  time_consistency = proportion_of_attacks_near_profile_times
  consistency_scores.append(time_consistency)
  
  # Dimension 4: Device/IP reuse
  device_consistency = 1.0 if attack.device_reuse_prob == profile.device_reuse_prob else 0.5
  consistency_scores.append(device_consistency)
  
  behavioral_consistency = mean(consistency_scores)

return behavioral_consistency
```

### 4. Novelty Scoring

**Algorithm:**
```
Gen 0 (seed genomes):
  novelty_score = 0.50  # Baseline

Gen 1+ (evolved genomes):
  parent_genome = load_parent(genome)
  
  # Count parameter differences (hamming distance)
  differences = 0
  for parameter in genome_parameters:
    if genome[parameter] != parent_genome[parameter]:
      differences += 1
  
  hamming_distance = differences
  max_possible_distance = len(genome_parameters)  # ~20 for genomes
  
  # Score: increase from 0.50 based on distance
  novelty_score = 0.50 + 0.45 * (hamming_distance / max_possible_distance)
  novelty_score = min(novelty_score, 0.95)  # Cap at 0.95
```

**Interpretation:**
- No changes: novelty = 0.50
- 10 parameters changed: novelty = 0.50 + 0.45×(10/20) ≈ 0.72
- All 20 changed: novelty = 0.50 + 0.45×(20/20) = 0.95

### 5. Fitness Aggregation

**Algorithm:**
```
fitness_score = 0.40 × attack_success
              + 0.30 × evasion_rate
              + 0.20 × fidelity_score
              + 0.10 × novelty_score

component_breakdown = {
  "attack_success_contribution": 0.40 × attack_success,
  "evasion_contribution": 0.30 × evasion_rate,
  "fidelity_contribution": 0.20 × fidelity_score,
  "novelty_contribution": 0.10 × novelty_score
}
```

---

## Important Parameters

### Metric Parameters

| Parameter | Type | Value | Meaning |
|-----------|------|-------|---------|
| detection_threshold | float | 0.60 | Risk score ≥ this = detected |
| block_threshold | float | 0.80 | Risk score ≥ this = blocked |
| fidelity_weight_reference | float | 0.60 | Reference fraud similarity weight |
| fidelity_weight_behavioral | float | 0.40 | Behavioral consistency weight |
| novelty_baseline | float | 0.50 | Gen 0 novelty score |
| novelty_weight | float | 0.45 | Novelty scaling factor |
| novelty_max | float | 0.95 | Maximum novelty score |

### Fitness Weights

| Component | Weight | Rationale |
|-----------|--------|-----------|
| attack_success | 0.40 | Primary objective |
| evasion_rate | 0.30 | Defensive concern |
| fidelity_score | 0.20 | Realism/stress-testing |
| novelty_score | 0.10 | Exploration/diversity |

### Generalization Testing Parameters

| Parameter | Type | Value | Meaning |
|-----------|------|-------|---------|
| held_out_fraction_bootstrap | float | 0.10 | Reserve 10% of bootstrap fraud |
| held_out_fraction_simulations | float | 0.20 | Reserve 20% of sim attacks per sim |
| acceptable_degradation | float | 0.05 | <5% accuracy drop is acceptable |
| overfitting_threshold | float | 0.10 | >10% drop signals overfitting |

---

## Generalization Testing Strategy: Clarifying Levels of Evaluation

**Important Terminology:** Held-out evaluation has multiple levels with different guarantees:

### A. HELD-OUT INSTANCES (Current MVP Implementation)

**Definition:**
- Specific transaction instances NEVER used to train Blue Team model
- Reserved from bootstrap fraud (10%) + simulations (20%)
- These instances come from attack types/genomes that WERE used for training

**What it measures:**
- Blue Team robustness to new transaction patterns
- Generalization within known attack types
- Model doesn't memorize specific transaction examples

**What it does NOT measure:**
- Generalization to completely new attack types
- Unseen attack families or genomes
- True cross-type generalization

**Result:** Valid generalization measure, but terminology should be precise: "generalization to held-out instances" not "generalization to unseen attacks"

### B. HELD-OUT GENOMES/VARIANTS (Optional Future Enhancement)

**Definition:**
- Specific attack genomes/variants NEVER used for training ANY models
- Requires explicit reservation before training begins
- Example: Train on genome variants 1-3, test on variant 4

**What it measures:**
- Generalization to genome-level variations
- Whether Blue Team learns attack-type-specific patterns or general fraud signals

**Implementation requirements:**
- Reserve genomes before training (not post-hoc)
- Requires planning in attack-genome.md
- Not part of MVP

### C. HELD-OUT ATTACK FAMILIES (Optional Future Enhancement)

**Definition:**
- Entire attack family/domain withheld from training
- Example: Train on IDENTITY fraud only, test on PAYMENT fraud
- Requires sufficient diversity in attack-taxonomy.md

**What it measures:**
- Cross-family generalization
- Whether Blue Team learns domain-general fraud signals

**Implementation requirements:**
- Requires multiple distinct attack families
- Must be planned in initial taxonomy
- Not part of MVP

---

## Interfaces with Other Components

### 1. Simulation Engine Interface

**Receives:** Event log after simulation

```python
def receive_event_log(simulation_id, events, ground_truth_labels):
  """
  Called by Simulation Engine after completion.
  events: immutable event log
  ground_truth_labels: dict of {transaction_id: FRAUD|LEGITIMATE}
  """
```

### 2. Evolution Engine Interface

**Provides:** Ranked genomes with fitness scores

```python
def get_population_fitness() -> List[Tuple[Genome, float]]:
  """
  Returns: [(genome_1, fitness_1), (genome_2, fitness_2), ...]
  Ranked by fitness (descending).
  """
```

### 3. Blue Team Interface

**Receives:** Blue Team performance metrics

```python
def get_blue_team_metrics() -> Dict:
  """
  Blue Team provides:
  - precision, recall, F1, AUC
  - confusion matrix
  - per-transaction detections
  """
```

### 4. Payment World Interface

**Query:** Customer profiles and behavioral data

```python
def get_customer_profile(customer_id) -> Dict:
  """Return behavioral profile for consistency assessment."""
```

---

## Persistence Requirements

### Evaluation Results (Required)

**Structure:**
```
evaluation/
├── sim_gen1_001/
│   ├── population_fitness.json        # Ranked genomes + fitness
│   ├── attack_metrics/
│   │   ├── IDENTITY-SYNTHETIC-001.json
│   │   ├── IDENTITY-SYNTHETIC-002.json
│   │   └── ...
│   ├── system_metrics.json            # Blue Team accuracy
│   ├── generalization_results.json    # Held-out testing
│   └── evaluation_metadata.json
└── ...
```

**Contents (example attack_metrics):**
```json
{
  "attack_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-001",
  "simulation_id": "sim_gen1_001",
  "timestamp": "2024-01-30T18:00:00Z",
  
  "success": {
    "attack_success": 0.80,
    "funds_target": 150000,
    "funds_moved": 120000,
    "economic_impact": 112000
  },
  "detection": {
    "detection_rate": 0.18,
    "evasion_rate": 0.82
  },
  "fidelity": {
    "reference_fraud_similarity": 0.78,
    "behavioral_consistency": 0.72,
    "fidelity_score": 0.75
  },
  "novelty": {
    "novelty_score": 0.65
  },
  "fitness": {
    "fitness_score": 0.72
  }
}
```

### Blue Team Training Data (Required)

**Persisted between simulations:**
```
training_data/
├── bootstrap_fraud_all.csv       # All 2000
├── bootstrap_fraud_held_out.csv  # 10% reserved
├── bootstrap_fraud_train.csv     # 90% for training
├── baseline_legitimate.csv       # All 20000
├── sim1_missed_fraud.csv         # From Sim 1
├── sim2_missed_fraud.csv         # From Sim 2
└── ...
```

### Lineage and Genealogy (Optional)

**For visualization:**
```json
{
  "IDENTITY-SYNTHETIC-SLOW_BUILD-001": {
    "generation": 0,
    "parent": null,
    "fitness": 0.72,
    "attack_success": 0.80,
    "evasion_rate": 0.82,
    "fidelity": 0.75,
    "novelty": 0.50
  },
  "IDENTITY-SYNTHETIC-SLOW_BUILD-GEN1-001": {
    "generation": 1,
    "parent": "IDENTITY-SYNTHETIC-SLOW_BUILD-001",
    "fitness": 0.75,
    "mutation": "CONTINUOUS: velocity LOW→MEDIUM"
  }
}
```

---

## Metrics Produced

Evaluation Engine produces **final metrics** used by all downstream consumers:

| Metric | Type | Consumer | Purpose |
|--------|------|----------|---------|
| fitness_score | float | Evolution Engine | Rank genomes for next gen |
| attack_success | float | Reporting | Demonstrate arms race |
| evasion_rate | float | Reporting | Demonstrate attack sophistication |
| detection_rate | float | Reporting | Demonstrate Blue Team improvement |
| fidelity_score | float | Reporting | Demonstrate realism |
| precision, recall, F1 | float | Reporting | Demonstrate detection quality |
| generalization_accuracy | float | Reporting | Demonstrate robustness |

---

## Failure/Error Cases

### 1. Missing Ground Truth Labels

**Condition:** Event log incomplete, ground_truth missing for some transactions

**Handling:**
- Log error: "Ground truth missing for N transactions"
- Exclude affected transactions from metrics
- Report that evaluation is partial
- Continue with available data
- Investigate data pipeline

### 2. Insufficient Attack Sample

**Condition:** Attack has <10 transactions (too small for reliable metrics)

**Handling:**
- Log warning: "Attack X has only Y transactions"
- Compute metrics but flag as "unreliable_sample_size"
- Don't use for fitness scoring if sample too small
- Note in report

### 3. Reference Fraud Dataset Missing

**Condition:** Bootstrap fraud data unavailable

**Handling:**
- Log error
- Fall back to comparison with baseline legitimate transactions (note: less rigorous)
- Mark fidelity as "baseline_comparison" not "reference_comparison"
- Continue evaluation

### 4. Customer Profile Missing

**Condition:** Behavioral profile not found for target account

**Handling:**
- Log warning
- Use population averages as proxy
- Mark consistency as "population_based" not "account_specific"
- Continue evaluation

### 5. Metric Computation Error

**Condition:** Statistical test fails (NaN, infinite, etc.)

**Handling:**
- Log error with computation details
- Substitute conservative value (0.0 for similarity, 0.5 for novelty)
- Mark metric as "fallback_value"
- Log for investigation

---

## Reproducibility Requirements

### Deterministic Computation

**Requirement:** Same event log → identical metrics

**Implementation:**
- No randomness in metric computation
- All aggregations deterministic
- All distributions determined by data
- No sampling (analyze all data)

**Verification:**
```python
metrics_1 = evaluate(event_log)
metrics_2 = evaluate(event_log)
assert metrics_1 == metrics_2  # Must be identical
```

### Audit Trail

**For each metric:**
- Record calculation timestamp
- Record input data version
- Record computation method
- Record all intermediate values
- Enable full traceback

---

## Out-of-Scope Functionality

❌ **Evaluation Engine does NOT:**

- Execute simulations (Simulation Engine)
- Train Blue Team (Blue Team)
- Score transactions (Blue Team)
- Mutate genomes (Evolution Engine)
- Execute attacks (Red Team)
- Orchestrate simulations
- Generate transactions (Generative Engine)
- Recommend next actions (all decisions user/Evolution's)
- Report to users (frontend/UI responsibility)
- Visualize results (frontend responsibility)

---

## Key Architectural Distinctions

### Fitness vs. Accuracy

- **Fitness:** Multi-dimensional score for evolution (includes novelty, fidelity, evasion)
- **Accuracy:** Blue Team performance (precision, recall, F1)

### Reference Fraud vs. Legitimate Baseline

- **Reference Fraud:** Used for fidelity (what real fraud looks like)
- **Legitimate Baseline:** Used for Blue Team training (what normal looks like)

### Training vs. Generalization

- **Training Data:** Used to fit Blue Team model
- **Held-Out Test Set:** Never trained, used only for final evaluation

### Attack-Level vs. System-Level

- **Attack-Level:** Per-genome metrics (success, evasion, fidelity, novelty, fitness)
- **System-Level:** Blue Team performance across all attacks (precision, recall, AUC)

---

## Baseline Generation

### Purpose

Generate reproducible customer behavioral profiles and baseline transaction history that:
1. Serve as behavioral context for feature extraction (Blue Team)
2. Provide baseline for detecting anomalies
3. Enable personalized fidelity assessment
4. Support reproducible simulations

### Algorithm (Not detailed here, but key concepts)

```
For each customer in simulation:
  1. Derive customer_seed = hash(customer_id + simulation_seed)
  2. Create seeded RNG from customer_seed
  3. Sample profile parameters:
     - avg_txn_rate: Poisson parameter (e.g., 3 txns/day)
     - amount_range: Lognormal distribution (e.g., $100-$5000)
     - merchant_preferences: Dirichlet distribution (category probabilities)
     - time_of_day: Normal distribution (preferred transaction times)
     - device_loyalty: Beta(8,2) ≈ 0.8 device reuse
     - ip_loyalty: Beta(9,1) ≈ 0.9 IP reuse
  4. For each day (7 days baseline):
     - Sample # transactions from Poisson(avg_txn_rate)
     - For each transaction:
       - Amount: from Lognormal, constrained by account balance
       - Merchant: from categorical preferences
       - Device: reuse with device_loyalty probability
       - IP: reuse with ip_loyalty probability
       - Time: from normal distribution
       - Category: from merchant category preferences
     - Execute transaction in simulation
     - Label as ground_truth=LEGITIMATE, attack_id=NULL
  5. Store customer profile for later use (behavioral consistency)

Result:
  - ~17,500 baseline transactions across 1000 customers
  - Fully reproducible (same seed = identical profile)
  - Personalized (each customer has unique profile)
  - Correlated (transactions follow profile, not independent)
```

---

## Summary

The Evaluation Engine computes all metrics post-simulation: attack success (funds moved), detection accuracy (Blue Team precision/recall), evasion rates, fidelity assessment (reference fraud similarity + behavioral consistency), novelty scoring, and aggregated fitness scores for evolution. It enforces held-out evaluation data to measure true generalization, provides audit trails for all computations, and produces ranked populations for the next evolution generation. Design principles: deterministic computation, no expected values (only empirical results), reference-fraud fidelity (not legitimate-similarity), and complete transparency in metric derivation.
