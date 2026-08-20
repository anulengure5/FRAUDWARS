# FRAUDWAR Generative Engine

## Purpose

Define the Generative Engine, the component that bridges Attack Genomes and Simulation. The Generative Engine transforms attack strategy parameters (from Attack Genomes) into statistically realistic transaction instances that respect both the attack objectives and the behavioral patterns of customers and networks. Generative Engine ensures that generated fraud appears realistic while conforming to genome-specified constraints.

## Scope

This document defines:
- Generative Engine architecture (CTGAN component + constraint layer)
- Transaction generation pipeline
- Statistical realism constraints
- Behavioral constraint application
- Reproducibility and determinism
- Integration with Red Team and Simulation Engine
- Composability (different generators can be substituted)

Out of scope:
- Attack strategy design (see attack-genome.md)
- Red Team orchestration (see red-team.md)
- Realistic customer baseline transactions (see evaluation.md for baseline generation)
- Fraud detection (see blue-team.md)
- Statistical training of CTGAN (implementation detail)
- LLM integration (see evolution.md)

---

## Responsibilities

The Generative Engine has three core responsibilities:

### 1. Load Pre-Trained Generative Models

**Input:** Pre-trained model files from offline training pipeline

**Process:**
- Load pre-trained CTGAN model from disk (version-controlled)
- Load behavioral profile generator (generated during baseline setup)
- Validate model metadata (training date, data version)
- Initialize seeded RNG for reproducible generation

**Output:** Model objects ready for transaction generation

**Important:** CTGAN training is performed by a separate offline pipeline component (see "Offline Training Pipeline" section below). The Generative Engine is responsible ONLY for inference (loading and using models), not for training them.

### 2. Generate Transaction Instances

**Input:** 
- Attack Genome parameters (behavior, network, transaction sections)
- Attack phase (STAGING/EXECUTION/CASHOUT/EVASION)
- Target account context (behavioral profile, existing devices/IPs)
- Count and time window (how many transactions, when)

**Process:**
```
For each requested transaction:
  1. Sample from CTGAN to get realistic attribute vector
  2. Apply genome behavioral constraints:
     - Amount bounds (from amount_profile)
     - Merchant category distribution (from merchant_entropy)
     - Velocity limits (from velocity parameter)
     - Channel mix (from transaction.channel_mix)
  3. Apply target account context:
     - Device reuse probability (from genome.network)
     - IP reuse probability (from genome.network)
     - Merchant preference consistency (from target profile)
     - Time-of-day preferences (from target profile)
  4. Enforce bounds and consistency checks
  5. Return transaction instance
```

**Output:** Transaction instances with realistic attributes

### 3. Maintain Reproducibility

**Input:** Seed, genome, target account, phase

**Process:**
- Derive reproducible RNG state from simulation_seed + genome_id + account_id + phase + timestamp
- Use seeded RNG for all stochastic choices
- Record seed parameters with generated transactions

**Output:** Identical transaction instances from identical inputs

---

## Inputs

### 1. Attack Genome (Constraints)

**Sections Used:**

**behavior section:**
```json
{
  "velocity": "LOW | MEDIUM | HIGH",
  "amount_profile": "FLAT | GRADUAL | BURST | RANDOMIZED",
  "merchant_entropy": 0.0-1.0,
  "timing_pattern": "UNIFORM | EARLY | LATE | REGULAR"
}
```

**Interpretation:**
- `velocity`: Controls transaction frequency
  - LOW: 1-2 transactions per day
  - MEDIUM: 3-5 transactions per day
  - HIGH: 5-10+ transactions per day
  
- `amount_profile`: Controls amount escalation strategy
  - FLAT: All transactions similar amount (e.g., $500±20%)
  - GRADUAL: Amounts increase over time (e.g., $500 → $2000 over 30 days)
  - BURST: Large amounts concentrated in short window
  - RANDOMIZED: Amounts vary randomly within range
  
- `merchant_entropy`: Merchant category diversity
  - 0.0: Always same merchant category (e.g., electronics)
  - 0.5: Moderate diversity (2-3 categories)
  - 1.0: High diversity (randomized categories)
  
- `timing_pattern`: When transactions occur within day
  - UNIFORM: Any time of day
  - EARLY: Cluster in early morning
  - LATE: Cluster in evening
  - REGULAR: Consistent time (e.g., always 2 PM)

**network section:**
```json
{
  "device_reuse_probability": 0.0-1.0,
  "ip_reuse_probability": 0.0-1.0,
  "location_pattern": "STABLE | TRANSITIONAL | RANDOM"
}
```

**Interpretation:**
- `device_reuse_probability`: What % of transactions reuse existing devices
  - 0.0: Every transaction from new device
  - 1.0: All transactions from same device
  - 0.8: 80% reuse, 20% new devices
  
- `ip_reuse_probability`: What % of transactions reuse existing IPs
  - Similar scale
  
- `location_pattern`: Geographic consistency
  - STABLE: Consistent country/region
  - TRANSITIONAL: Gradual location shifts
  - RANDOM: Random geographic locations

**transaction section:**
```json
{
  "transaction_types": ["PURCHASE", "TRANSFER", "WITHDRAWAL"],
  "channel_mix": {
    "WEB": 0.4,
    "MOBILE": 0.5,
    "API": 0.1
  },
  "merchant_matching": "STRICT | LOOSE | RANDOM",
  "amount_obfuscation": "NONE | ROUNDING | NOISE"
}
```

**Interpretation:**
- `transaction_types`: Which transaction types allowed
- `channel_mix`: Distribution across channels
- `merchant_matching`: How similar merchants should be to legitimate behavior
- `amount_obfuscation`: Whether to add noise to amounts

### 2. Target Account Context

**From Payment World:**
- Account balance, transaction history
- Existing devices on account
- Existing IPs on account
- Merchant preferences
- Time-of-day preferences
- Average transaction amount and frequency

**Derivation:** From customer behavioral profile (see evaluation.md for baseline generation)

### 3. Pre-Trained Model Files

**CTGAN Model (Pre-Trained):**
- File: `models/ctgan_v1.pkl` (or higher version)
- Training data: Bootstrap fraud dataset (~2000 examples)
- Source: Offline training pipeline
- Use: Load at Simulation startup, use for transaction generation
- Never modified during simulation

**Behavioral Profile Generator:**
- File: `models/profiles_v1.pkl`
- Training data: Baseline customer transactions (~20000)
- Source: Offline baseline generation
- Use: Load at Simulation startup for per-customer context
- Never modified during simulation

---

## Offline Training Pipeline (Separate Component)

**Important Architectural Note:** CTGAN training is performed by a separate, offline component that runs OUTSIDE simulation execution. This section clarifies responsibilities.

### Training Pipeline Responsibilities

**What it does:**
1. Collect reference fraud transactions (bootstrap dataset, ~2000 examples)
2. Extract statistical features from reference fraud
3. Train CTGAN model on these features
4. Version and persist trained model to `models/ctgan_vN.pkl`
5. Generate customer behavioral profiles from baseline transactions
6. Persist profiles to `models/profiles_vN.pkl`

**When it runs:**
- **Bootstrap Phase:** Train CTGAN v1 on bootstrap fraud data (before any simulations)
- **Between Generations:** Optionally retrain on additional data (see below)
- **Not during simulation:** Training never occurs during simulation execution

### Frozen Reference Data for Training

**Critical Decision:** The reference fraud dataset used to train CTGAN is FROZEN and does not automatically incorporate simulation-generated fraud.

**CTGAN Training Dataset (v1 and beyond):**
- **Primary source:** Bootstrap fraud dataset (fixed, ~2000 hand-curated examples)
- **Does NOT automatically include:** Simulation-generated fraud from Gen 1+
- **Versioning:** If intentionally updated with new data (e.g., after 5 simulations), must be explicitly versioned as new benchmark (e.g., `ctgan_v2.pkl`)
- **Record-keeping:** Metadata file records exact training data composition

**Why frozen?**
- Ensures fidelity assessment is objective (measures against known reference)
- Prevents training data distribution from drifting silently
- Allows comparison across generations against common benchmark
- Maintains reproducibility and auditability

### Optional Future Enhancement: Intentional Retraining

If deliberate decision to retrain on additional data:
1. Collect new training dataset (e.g., missed attacks from simulations)
2. Combine with frozen reference (or subset)
3. Explicitly version as new model (`ctgan_v2.pkl`)
4. Update model metadata with new training date, data sources
5. Document decision in project records
6. This becomes new training data for next-generation simulations

### Modular Generator Design

The Generative Engine interface is designed to allow substitution of training components:
- **Current implementation:** CTGAN model
- **Future alternatives:** SDV, other generative models
- **Training:** Pluggable offline pipeline
- **Inference:** Generative Engine (loads models and generates transactions)

This separation allows:
- Training to improve independently of simulation execution
- Generator to change without affecting Red Team or Simulation interfaces
- Data science team to experiment with training approaches

---

## Outputs

### 1. Transaction Instances

**Format:** Transaction-like objects with all attributes

**Contents:**
```python
{
  "account_id": UUID,
  "amount": float,
  "merchant_id": UUID,
  "merchant_category": str,
  "channel": "WEB | MOBILE | API",
  "device_id": UUID (new or reused),
  "ip_id": UUID (new or reused),
  "timestamp": ISO8601,
  "transaction_type": "PURCHASE | TRANSFER | WITHDRAWAL",
  "card_id": UUID (if card-based),
  "metadata": {
    "generated_by": "generative_engine",
    "phase": "STAGING | EXECUTION | CASHOUT | EVASION",
    "genome_id": UUID,
    "rng_seed": int (for reproducibility)
  }
}
```

### 2. Batch Generation Result

**When Red Team requests multiple transactions:**

```python
{
  "count": int,
  "transactions": [transaction, ...],
  "constraints_applied": {
    "velocity": velocity_value,
    "amount_profile": amount_profile_value,
    "merchant_entropy": merchant_entropy_value,
    "device_reuse": device_reuse_prob,
    "ip_reuse": ip_reuse_prob
  },
  "statistics": {
    "mean_amount": float,
    "std_amount": float,
    "merchant_entropy_actual": float,
    "device_reuse_actual": float,
    "ip_reuse_actual": float
  }
}
```

### 3. Reproducibility Metadata

**For each generated transaction batch:**
- seed_components: [simulation_seed, genome_id, account_id, phase]
- generation_timestamp
- generation_params: (all input parameters)
- rng_state: (internal state for replay)

**Use:** Audit trail and reproducibility verification

---

## Data Flow

```
Red Team: "Generate transactions for attack phase EXECUTION"
    │
    ├─ Genome: IDENTITY-SYNTHETIC-SLOW_BUILD-001
    ├─ Phase: EXECUTION
    ├─ Account: acct_12345
    ├─ Count: 5 transactions
    ├─ Time window: [day 15, day 20]
    │
    ↓
Generative Engine: Load Models
    ├─ Load CTGAN model (trained on reference fraud)
    ├─ Load target account profile
    └─ Initialize seeded RNG
    │
    ↓
Generate Transactions (Loop 5x):
    │
    ├─ Sample from CTGAN
    │  └─ Output: (amount, merchant_category, channel, time_offset, ...)
    │
    ├─ Apply Genome Constraints
    │  ├─ Amount: Adjust to amount_profile (GRADUAL) → increase over time
    │  ├─ Merchant: Ensure category matches merchant_entropy (0.5)
    │  ├─ Channel: Sample from channel_mix (WEB 40%, MOBILE 50%, API 10%)
    │  ├─ Velocity: Ensure <= EXECUTION velocity (HIGH = 5-10 per day)
    │  └─ Timing: Sample time from timing_pattern (UNIFORM)
    │
    ├─ Apply Account Context Constraints
    │  ├─ Device: 80% reuse existing, 20% create new
    │  ├─ IP: 90% reuse existing, 10% create new
    │  ├─ Merchant: Prefer categories from account history (consistency)
    │  └─ Time-of-day: Bias toward account's typical transaction times
    │
    ├─ Enforce Bounds
    │  ├─ Amount: [min, max] from genome + account history
    │  ├─ Merchant: Verified in Payment World
    │  ├─ Device/IP: Valid existing or create new
    │  └─ Timestamp: Within attack phase + time window
    │
    └─ Return Transaction Instance
    │
    ↓
Batch Aggregation
    ├─ Collect all 5 transactions
    ├─ Compute actual statistics (to verify constraints applied)
    └─ Return batch to Red Team
    │
    ↓
Red Team: Queue Transactions
    └─ Submit to Simulation Engine as TRANSACTION events
```

---

## Internal Components

### 1. CTGAN Model Wrapper

**Responsibility:** Interface to trained CTGAN

**Interface:**
```python
class CTGANGenerator:
  def sample(self, n_samples: int, seed: int) -> np.ndarray:
    """
    Sample n_samples from trained CTGAN.
    Returns shape (n_samples, n_features).
    Features: [amount, merchant_category, channel, time_offset, card_type, ...]
    """
  
  def load_model(self, model_path: str):
    """Load pre-trained CTGAN from disk."""
  
  def get_feature_names(self) -> List[str]:
    """Return ordered list of feature names."""
```

**Important:** CTGAN is a pre-trained component. This design does NOT specify CTGAN training; that is an offline data science task.

### 2. Behavioral Constraint Layer

**Responsibility:** Apply genome-specified behavior constraints to CTGAN samples

**Components:**

#### 2.1 Velocity Controller
```python
class VelocityController:
  def enforce_velocity(
    self,
    transactions: List[Transaction],
    velocity: str,  # LOW/MEDIUM/HIGH
    start_time: datetime,
    end_time: datetime
  ) -> List[Transaction]:
    """
    Resample transaction times to respect velocity.
    Returns adjusted transactions with times constrained by velocity.
    """
```

#### 2.2 Amount Profile Controller
```python
class AmountProfileController:
  def enforce_amount_profile(
    self,
    transactions: List[Transaction],
    amount_profile: str,  # FLAT/GRADUAL/BURST/RANDOMIZED
    base_amount: float,
    start_time: datetime,
    end_time: datetime
  ) -> List[Transaction]:
    """
    Adjust transaction amounts based on profile.
    FLAT: all ≈ base_amount
    GRADUAL: amounts increase over time
    BURST: concentrate large amounts in time window
    RANDOMIZED: vary randomly
    """
```

#### 2.3 Merchant Entropy Controller
```python
class MerchantEntropyController:
  def enforce_merchant_entropy(
    self,
    transactions: List[Transaction],
    entropy: float,  # 0-1
    account_merchant_preferences: Dict[str, float]
  ) -> List[Transaction]:
    """
    Resample merchant categories based on entropy.
    entropy=0: always same category
    entropy=1: uniform random category
    entropy=0.5: mix of account preferences + random
    """
```

#### 2.4 Device/IP Reuse Controller
```python
class NetworkReusController:
  def enforce_network_reuse(
    self,
    transactions: List[Transaction],
    existing_devices: Set[UUID],
    existing_ips: Set[UUID],
    device_reuse_prob: float,
    ip_reuse_prob: float,
    payment_world: PaymentWorld
  ) -> List[Transaction]:
    """
    Resample device_id and ip_id based on reuse probabilities.
    Creates new entities when reuse doesn't occur.
    """
```

#### 2.5 Location Pattern Controller
```python
class LocationPatternController:
  def enforce_location_pattern(
    self,
    transactions: List[Transaction],
    location_pattern: str,  # STABLE/TRANSITIONAL/RANDOM
    start_location: str
  ) -> List[Transaction]:
    """
    Adjust IP locations based on pattern.
    STABLE: all transactions from same location
    TRANSITIONAL: gradual geographic shift
    RANDOM: random locations
    """
```

### 3. Account Context Loader

**Responsibility:** Query Payment World for account-specific context

**Functions:**
```python
def load_account_profile(account_id: UUID) -> AccountProfile:
  """
  Query Payment World for account context.
  Returns: (avg_transaction_amount, std_amount, 
            merchant_preferences, 
            time_of_day_preferences,
            existing_devices, existing_ips,
            transaction_history)
  """

def get_valid_merchants(category_filter: str = None) -> List[Merchant]:
  """Get list of merchants, optionally filtered by category."""

def get_account_balance(account_id: UUID) -> float:
  """Get current account balance for validation."""
```

### 4. Reproducibility Manager

**Responsibility:** Manage seeded RNG for reproducible generation

**Functions:**
```python
def derive_generation_seed(
  simulation_seed: int,
  genome_id: UUID,
  account_id: UUID,
  phase: str,
  batch_number: int
) -> int:
  """
  Deterministically derive RNG seed for this generation task.
  Same inputs → same seed → same output.
  """

def create_seeded_rng(seed: int) -> numpy.random.RandomState:
  """Create seeded RNG."""

def record_generation_metadata(
  batch: TransactionBatch,
  seed: int,
  params: Dict
):
  """Record metadata for audit trail."""
```

### 5. Validation Layer

**Responsibility:** Verify generated transactions are valid

**Checks:**
```python
def validate_transaction(
  tx: Transaction,
  genome: AttackGenome,
  account_context: AccountProfile,
  payment_world: PaymentWorld
) -> Tuple[bool, Optional[str]]:
  """
  Validate transaction.
  Returns: (is_valid, error_message)
  
  Checks:
  - Amount within bounds
  - Merchant exists in Payment World
  - Device exists or can be created
  - IP exists or can be created
  - Channel in allowed set
  - Timestamp within valid range
  - Account has sufficient balance
  """
```

---

## Algorithms/Models

### 1. Transaction Generation Algorithm

**Input:** Genome, account, phase, count, time window

**Process:**

```
1. Load trained CTGAN model
2. Derive reproducible seed from (sim_seed, genome_id, account_id, phase, count)
3. Create seeded RNG
4. Sample n=count feature vectors from CTGAN using seeded RNG
5. Convert CTGAN features to Transaction objects
6. For each transaction:
   a. Apply velocity constraints
   b. Apply amount profile
   c. Apply merchant entropy
   d. Apply device/IP reuse probabilities
   e. Apply location pattern
   f. Apply account context adjustments
   g. Validate transaction
   h. If invalid, sample replacement
7. Return batch of count transactions
8. Record generation metadata (seed, params, statistics)
```

**Determinism:** Seed in step 2 ensures identical samples from CTGAN

### 2. CTGAN Sampling

**Not detailed here:** CTGAN is pre-trained. Sampling is deterministic given seeded RNG.

**Assumption:** CTGAN trained on bootstrap fraud dataset represents "realistic fraud transaction attributes"

### 3. Constraint Application Precedence

**Order matters:** When applying multiple constraints, apply in this order:

1. Velocity (controls time distribution)
2. Amount Profile (controls amount progression)
3. Merchant Entropy (controls category distribution)
4. Device/IP Reuse (controls network footprint)
5. Location Pattern (controls geographic distribution)
6. Account Context (personalizes to target)

**Rationale:** Velocity first because it affects all other constraints. Amount profile affects fidelity. Merchant entropy affects detection. Network constraints affect device graph features. Location and account context are personalizations.

---

## Important Parameters

### Generation Request Parameters

| Parameter | Type | Range | Source | Meaning |
|-----------|------|-------|--------|---------|
| genome_id | UUID | - | Red Team | Which attack to generate for |
| account_id | UUID | - | Red Team | Which account to target |
| phase | str | STAGING/EXECUTION/CASHOUT/EVASION | Red Team | What phase of attack |
| count | int | 1-100 | Red Team | How many transactions |
| start_time | datetime | [sim_start, sim_end] | Red Team | When to start generating |
| end_time | datetime | [sim_start, sim_end] | Red Team | When to stop generating |

### Constraint Parameters (from Genome)

| Parameter | Type | Range | Source | Meaning |
|-----------|------|-------|--------|---------|
| velocity | enum | LOW/MEDIUM/HIGH | Genome | Transaction frequency |
| amount_profile | enum | FLAT/GRADUAL/BURST/RANDOMIZED | Genome | Amount progression |
| merchant_entropy | float | [0, 1] | Genome | Category diversity |
| device_reuse_prob | float | [0, 1] | Genome | Device reuse rate |
| ip_reuse_prob | float | [0, 1] | Genome | IP reuse rate |
| location_pattern | enum | STABLE/TRANSITIONAL/RANDOM | Genome | Geographic pattern |
| channel_mix | dict | proportions sum to 1 | Genome | Channel distribution |
| transaction_types | list | subset of valid types | Genome | Allowed transaction types |

### Model Parameters

| Parameter | Type | Value | Meaning |
|-----------|------|-------|---------|
| ctgan_model_path | str | Path to trained model | Where to load CTGAN |
| random_seed | int | simulation_seed | Reproducibility |
| validate_transactions | bool | true | Always validate output |
| fallback_strategy | str | "retry" | What to do if validation fails |

---

## Interfaces with Other Components

### 1. Red Team Interface

**Called by:** Red Team (during action execution)

**Call signature:**
```python
def generate_transactions(
  genome: AttackGenome,
  account_id: UUID,
  phase: str,
  count: int,
  start_time: datetime,
  end_time: datetime,
  existing_devices: Set[UUID],
  existing_ips: Set[UUID]
) -> TransactionBatch:
  """Generate realistic transaction instances."""
```

**Returns:** Batch of Transaction objects ready for injection into Simulation

### 2. Simulation Engine Interface

**Access:** Read-only queries to Payment World

**Queries:**
- Account(account_id) → account details
- Merchant(merchant_id) → merchant details
- Device(device_id) → device details
- IP(ip_id) → IP details

### 3. CTGAN Training Interface (Offline)

**Called by:** Data pipeline (not during simulation)

**Process:**
```
1. Collect reference fraud transactions (bootstrap phase)
2. Prepare feature vectors
3. Train CTGAN on feature vectors
4. Persist trained model to disk
5. Generative Engine loads at startup
```

**Note:** This is offline; not part of simulation execution.

### 4. Payment World (Read-Only)

**Access:** Query account profiles, existing devices/IPs, merchants, balances

---

## Persistence Requirements

### Trained Models (Required)

**CTGAN Model:**
- File: `models/ctgan_v1.pkl` (or similar)
- Updated: Between simulations (retrained on missed fraud)
- Loaded: At Simulation startup
- Access: Generative Engine only

**Model Metadata:**
- Training data version
- Training date
- Feature names
- Scaler parameters (for feature normalization)

### Generation Logs (Optional but Recommended)

**Per batch generated:**
- batch_id (UUID)
- genome_id
- account_id
- phase
- count
- seed_components
- timestamp
- statistics (mean_amount, std_amount, etc.)

**Use:** Audit trail for evaluation and debugging

### Transaction Metadata (Required)

**For each generated transaction (in TRANSACTION event):**
- generated_by: "generative_engine"
- generation_phase: STAGING/EXECUTION/CASHOUT/EVASION
- genome_id: Reference to attack genome
- rng_seed: Seed used for generation
- constraints_applied: List of constraint parameters

**Use:** Post-simulation analysis and reproducibility verification

---

## Metrics Produced

Generative Engine produces **intermediate metrics** used by Evaluation:

| Metric | Type | Computed When | Used For |
|--------|------|---------------|----------|
| mean_amount | float | After generation | Fidelity assessment |
| std_amount | float | After generation | Fidelity assessment |
| merchant_entropy_actual | float | After generation | Constraint verification |
| device_reuse_actual | float | After generation | Constraint verification |
| ip_reuse_actual | float | After generation | Constraint verification |
| velocity_actual | float | After generation | Constraint verification |

**NOT produced by Generative Engine:**
- Fitness scores (Evaluation)
- Statistical fidelity vs. reference fraud (Evaluation)
- Behavioral consistency (Evaluation)

---

## Failure/Error Cases

### 1. CTGAN Model Missing

**Condition:** Trained CTGAN model not found at startup

**Handling:**
- Log error with model path
- Fallback to deterministic generation (see below)
- Continue simulation with reduced realism
- Report to logs for human investigation

### 2. CTGAN Sampling Fails

**Condition:** CTGAN fails to sample (model corruption, OOM)

**Handling:**
- Log error
- Fall back to simple deterministic generation:
  ```
  amount = random.lognormal(mean=ln(100), sigma=0.5)
  merchant = random from account preferences
  device = random existing or new
  ```
- Continue with less realistic but valid transactions

### 3. Validation Failure

**Condition:** Generated transaction fails validation

**Handling:**
- Log validation error
- Resample transaction (up to 3 times)
- If 3 failures, use deterministic fallback
- Record as "generation_fallback" in metadata

### 4. Account Balance Insufficient

**Condition:** Generated transaction exceeds account balance

**Handling:**
- Reduce amount to 90% of balance
- Log adjustment
- Continue generation
- Mark as "amount_adjusted" in transaction metadata

### 5. Merchant Not Found

**Condition:** Merchant specified in constraint doesn't exist

**Handling:**
- Query Payment World for valid merchants in category
- Resample merchant from valid set
- Continue generation

### 6. Device/IP Creation Fails

**Condition:** Cannot create new device or IP

**Handling:**
- Log error with reason
- Attempt to reuse existing device/IP
- If no existing, fail transaction validation
- Resample

---

## Reproducibility Requirements

### Deterministic Sampling

**Requirement:** Same genome + account + phase + seed → identical transactions

**Implementation:**
- Use numpy.random.RandomState(seed) throughout
- No non-deterministic libraries
- All stochastic choices use seeded RNG
- No timestamps for randomness (use seed-derived timing)

**Verification:**
```python
batch1 = generate_transactions(
  genome, account, "EXECUTION", 10, 
  start=day_1, end=day_5, seed=12345
)
batch2 = generate_transactions(
  genome, account, "EXECUTION", 10,
  start=day_1, end=day_5, seed=12345
)
assert batch1 == batch2  # Identical transactions
```

### Seed Derivation

**Formula:**
```
generation_seed = hash(
  simulation_seed +
  hash(genome_id) +
  hash(account_id) +
  hash(phase) +
  batch_number
)
```

**Ensures:**
- Different accounts → different transactions (even same genome)
- Different phases → different transactions (same account)
- Replay with same seed → identical results

### Audit Trail

**For each generated transaction:**
- Record seed_components (simulation_seed, genome_id, account_id, phase)
- Record rng_seed (final derived seed)
- Record CTGAN model version
- Record constraint parameters applied

**Use:** Trace "why did this transaction look like this?"

---

## Out-of-Scope Functionality

❌ **Generative Engine does NOT:**

- Decide whether generated transaction is detected (Blue Team does)
- Train CTGAN (offline data science task)
- Compute fitness scores (Evaluation Engine)
- Mutate genomes (Evolution Engine)
- Make fraud detection decisions (Blue Team)
- Measure fidelity (Evaluation Engine does that)
- Track campaign success (Red Team / Evaluation)
- Implement simulation orchestration (Simulation Engine)
- Persist transactions (Simulation Engine does)
- Generate customer behavioral profiles (baseline generation in evaluation.md)
- Validate attack genome (Red Team does)

---

## Key Architectural Distinctions

### Generative Engine vs. CTGAN

- **CTGAN**: ML model that samples realistic transaction feature vectors
- **Generative Engine**: System that uses CTGAN + constraints to generate attack-specific transactions

### Generative Engine vs. Simulation

- **Generative Engine**: "What realistic transactions look like" (attributes, distributions)
- **Simulation Engine**: "What happens when transactions occur" (timing, sequencing, events)

### Generative Engine vs. Red Team

- **Red Team**: "What attack actions to take" (when, where, which targets)
- **Generative Engine**: "What realistic transactions look like" (amounts, merchants, devices)

### Constraints vs. CTGAN

- **CTGAN**: Provides statistical realism from training data
- **Constraints**: Enforce attack-specific strategy (velocity, amount profile, entropy)

**Both are needed:** CTGAN alone generates realistic attributes. Constraints alone generates valid but unrealistic behavior.

---

## Summary

The Generative Engine bridges Attack Genomes and Simulation by transforming attack strategy parameters into realistic, reproducible transaction instances. It uses CTGAN for statistical realism and adds behavioral constraints from genomes, personalizes to target accounts, and maintains full reproducibility through seeded randomness. The design allows substitution of alternative generators (SDV, other models) without changing Red Team or Simulation interfaces.
