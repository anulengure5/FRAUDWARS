# FRAUDWAR Evolution Engine

## Purpose

Define the Evolution Engine that improves Attack Genomes across generations through selection and mutation. The Evolution Engine operationalizes the arms race between Red Team and Blue Team: as Blue Team defenses improve, Red Team attacks must adapt. Evolution uses fitness scores from attack evaluation to guide selection, mutation operators to generate variation, and optional LLM suggestions to introduce semantic novelty. The system is deterministic and guarantees convergence through deterministic mutation baseline.

## Scope

This document defines:
- Population management strategy
- Selection algorithm
- Deterministic mutation operators (guaranteed baseline)
- Optional LLM mutation proposals (enhancement layer)
- Fitness-based ranking
- Lineage tracking
- Generation lifecycle
- Reproducibility and convergence

Out of scope:
- Fitness computation (see evaluation.md)
- Attack simulation (see simulation.md)
- Genome design (see attack-genome.md)
- LLM fine-tuning or prompt engineering (external service)
- Detailed LLM API integration
- Metrics reporting (that's evaluation.md)

---

## Responsibilities

The Evolution Engine has four core responsibilities:

### 1. Population Management

**Input:** Previous generation fitness scores

**Process:**
```
1. Receive evaluated genomes (all with fitness scores)
2. Rank genomes by fitness_score (descending)
3. Identify elite (top 3):
   - Preserved unchanged to next generation
   - Ensures best strategy doesn't degrade
4. Identify breeding pool (top 5):
   - Parents for mutation
   - Candidates for LLM enhancement
5. Prepare next generation slots:
   - Keep elite 3
   - Create offspring from breeding pool (deterministic)
   - Optionally create LLM-enhanced offspring
   - Fill population to size 5-7
```

**Output:** New population of genomes for next simulation

### 2. Selection Algorithm

**Input:** Fitness scores from all genomes

**Process:**

```
Fitness-based ranking:
  Sort genomes by fitness_score (descending)
  
  Generation N population: [G1, G2, G3, G4, G5, G6, G7]
  Fitness scores:         [0.72, 0.68, 0.65, 0.61, 0.58, 0.55, 0.51]
  
  Elite (preserved):      [G1, G2, G3]  (top 3)
  Breeding pool:          [G1, G2, G3, G4, G5]  (top 5, includes elite)
  
  For next generation:
    - Mutate G1 → G1' (deterministic)
    - Mutate G2 → G2' (deterministic)
    - Mutate G3 → G3' (deterministic)
    - Mutate G4 → G4' (deterministic)
    - Mutate G5 → G5' (deterministic)
    
    - (Optional) LLM suggestions for G1', G2' (validated)
    
    - Evaluate all offspring
    - Select best 2-3 offspring to combine with elite
    - Population Gen N+1: [G1, G2, G3] + best 2-3 offspring
```

**Elite Preservation:** Ensures fitness never decreases across generations

**Offspring Quality:** Deterministic mutations guaranteed to produce valid genomes

### 3. Deterministic Mutation (Baseline - ALWAYS)

**Input:** Parent genome, mutation parameters

**Process:**

Every offspring receives exactly ONE deterministic mutation. Mutation type chosen based on genome section:

#### Continuous Parameter Mutation
**Example:** velocity_threshold, probability values

**Algorithm:**
```
1. Select random numeric parameter from genome
2. Perturbation: new_value = old_value × (1 + Gaussian(0, 0.15))
3. Enforce bounds: clamp to [parameter_min, parameter_max]
4. Return mutated genome
```

**Interpretation:** ±15% Gaussian perturbation is moderate, explores neighborhood without radical change

#### Categorical Parameter Mutation
**Example:** velocity (LOW/MEDIUM/HIGH), amount_profile (FLAT/GRADUAL/BURST/RANDOM)

**Algorithm:**
```
1. Select random categorical parameter
2. Sample new value uniformly from allowed values (excluding current)
3. Return mutated genome
```

**Interpretation:** Random swap to different category, ensures diversity

#### Structural Phase Mutation
**Example:** Enable/disable lifecycle phases, adjust phase durations

**Algorithm:**
```
1. Select random phase from lifecycle
2. If currently enabled:
   - 50% probability: disable
   - 50% probability: keep enabled
3. If currently disabled:
   - 20% probability: enable
   - 80% probability: keep disabled
4. If adjusting duration:
   - new_duration = old_duration × (1 + Gaussian(0, 0.1))
   - Clamp to [min_duration, max_duration]
5. Return mutated genome
```

**Interpretation:** Adjusts lifecycle phases (RECON, STAGING, etc.). Less drastic than param mutation.

#### Range Shift Mutation
**Example:** amount_range, time_window constraints

**Algorithm:**
```
1. Select random range parameter [min, max]
2. Shift center: center = (min + max) / 2
3. new_center = center × (1 + Gaussian(0, 0.2))
4. width = max - min
5. new_min = new_center - width/2
6. new_max = new_center + width/2
7. Enforce global bounds
8. Return mutated genome
```

**Interpretation:** Shifts target range up or down, changes amount strategy

#### Mutation Selection
**Process:**
```
mutation_type = random choice from:
  - CONTINUOUS (40% probability)
  - CATEGORICAL (30% probability)
  - STRUCTURAL (20% probability)
  - RANGE_SHIFT (10% probability)

Apply mutation_type
```

### 4. Optional LLM Enhancement (Fallback Model)

**Input:** Parent genome, fitness scores, Blue Team detection context

**Conditions:** LLM enhancement only if:
- LLM is configured (not None)
- Generation < 3 (only first few generations)
- Fitness > threshold (0.55, reasonable baseline)

**Process:**

```
1. Prepare prompt for LLM:
   - Current genome (as JSON)
   - Current fitness: {attack_success: X, evasion_rate: Y, fidelity: Z}
   - Blue Team detection context:
     - Which features drove detections?
     - What detection rate achieved?
   - Request: "Suggest mutations to improve evasion/success"

2. Call external LLM API:
   - Specify model (e.g., GPT-4)
   - Send prompt + genome + context
   - Receive: suggested parameter changes

3. Validate suggestions:
   - Each parameter in valid range?
   - Each mutation makes semantic sense?
   - No contradictory changes?
   - If invalid → discard (use only deterministic)
   - If valid → continue

4. Apply suggestions to genome:
   - Create offspring from LLM suggestions
   - Output: LLM-enhanced offspring (if valid)

5. Evaluation:
   - If LLM offspring created → evaluate in simulation
   - If invalid → skip, use deterministic only
   - Never block evolution on LLM failure
```

**Guarantees:**
- Deterministic offspring always generated (LLM failure tolerant)
- LLM is ONLY an enhancement layer
- LLM unavailability doesn't break evolution
- No AI escaping (LLM cannot create new genome structure)

### 5. Lineage Tracking

**Input:** Parent genome + mutation details

**Output:** Updated genome with lineage metadata

**Process:**
```
offspring_genome = deepcopy(parent_genome)

# Update metadata
offspring_genome.metadata = {
  "attack_id": NEW_ID,  # New unique ID
  "parent_genome_id": parent_genome.attack_id,
  "generation": parent_generation + 1,
  "created_by": "deterministic_mutation | llm_mutation",
  "mutation_details": {
    "mutation_type": "CONTINUOUS | CATEGORICAL | STRUCTURAL | RANGE_SHIFT",
    "parameter_mutated": "velocity",
    "old_value": "LOW",
    "new_value": "MEDIUM",
    "llm_suggested": False
  }
}

return offspring_genome
```

**Use:** Lineage enables visualization of attack evolution, debugging, genealogy analysis

---

## Inputs

### 1. Current Generation Genomes

**Format:** List of evaluated attack genomes

**Contents:**
```python
[
  {
    "genome": {attack_genome_structure},
    "fitness_score": 0.72,
    "metrics": {
      "attack_success": 0.65,
      "evasion_rate": 0.80,
      "fidelity": 0.75,
      "novelty": 0.65
    },
    "evaluation_context": {
      "blue_team_version": "lightgbm_v2",
      "detection_rate": 0.15,
      "detected_features": ["velocity_spike", "device_change"],
      "misdetection_reason": "low velocity evaded detection"
    }
  },
  ...
]
```

### 2. Fitness Scores (Per Genome)

**Computed by:** Evaluation Engine (see evaluation.md)

**Formula:**
```
fitness_score = 0.40 × attack_success
              + 0.30 × evasion_rate
              + 0.20 × fidelity_score
              + 0.10 × novelty_score

All components ∈ [0, 1]
fitness_score ∈ [0, 1]
```

### 3. Evolution Configuration

**From config file or user input:**
```json
{
  "population_size": 7,
  "elite_size": 3,
  "breeding_pool_size": 5,
  "max_generations": 5,
  "convergence_threshold": 0.02,
  "convergence_window": 3,
  "llm_enabled": true,
  "llm_model": "gpt-4",
  "llm_generations_limit": 3,
  "llm_fitness_threshold": 0.55
}
```

**Parameters:**
- population_size: Total genomes per generation
- elite_size: Number preserved unchanged
- breeding_pool_size: Number of parents
- max_generations: Maximum evolution generations (5 for MVP)
- convergence_threshold: Fitness improvement below this = plateau
- llm_enabled: Whether to use LLM for suggestions
- llm_generations_limit: Only use LLM up to this generation

### 4. Blue Team Detection Context (Optional)

**From Evaluation Engine:**
```json
{
  "blue_team_version": "lightgbm_v2",
  "top_detection_features": [
    "velocity_24h (importance: 0.18)",
    "amount_vs_history (importance: 0.16)",
    "device_account_count (importance: 0.14)"
  ],
  "detection_patterns": [
    "High velocity detected early",
    "Unusual device/IP combinations caught",
    "Low-amount evasion strategy worked"
  ],
  "misdetected_attacks": [
    "genome_A evaded 95% of time",
    "genome_B succeeded with gradual amounts",
    "genome_C used heavy device reuse"
  ]
}
```

**Use:** Provides context for LLM mutation suggestions (e.g., "What strategy could evade velocity detection?")

---

## Outputs

### 1. New Generation Population

**Format:** List of evolved genomes

**Contents:**
```python
[
  {
    "genome": {evolved_genome_1},
    "generation": 1,
    "parent_id": "genome_from_gen_0",
    "mutation_type": "CONTINUOUS",
    "ready_for_simulation": True
  },
  {
    "genome": {evolved_genome_2},
    "generation": 1,
    "parent_id": "genome_from_gen_0",
    "mutation_type": "CATEGORICAL",
    "ready_for_simulation": True
  },
  ...
  {
    "genome": {elite_1_unchanged},
    "generation": 1,
    "parent_id": None,
    "mutation_type": "ELITE_PRESERVED",
    "ready_for_simulation": True
  }
]
```

### 2. Evolution Report

**Summary of generation:**

```json
{
  "generation": 1,
  "timestamp": "ISO8601",
  "previous_best_fitness": 0.72,
  "current_best_fitness": 0.75,
  "fitness_improvement": 0.03,
  "population_size": 7,
  "elite_preserved": 3,
  "deterministic_offspring": 5,
  "llm_suggested_offspring": 1,
  "llm_suggestions_valid": 1,
  "llm_suggestions_rejected": 0,
  "population_fitness_distribution": {
    "mean": 0.67,
    "std": 0.08,
    "min": 0.51,
    "max": 0.75
  },
  "mutation_types_used": [
    "CONTINUOUS: 2",
    "CATEGORICAL: 2",
    "STRUCTURAL: 1"
  ],
  "convergence_status": "IMPROVING",
  "convergence_window_improvements": [0.02, 0.03, 0.01]
}
```

### 3. Lineage Data

**For genealogy visualization:**

```json
{
  "generation": 1,
  "genomes": [
    {
      "attack_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-GEN1-001",
      "parent_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-GEN0-001",
      "generation": 1,
      "fitness": 0.75,
      "mutation": {
        "type": "CONTINUOUS",
        "parameter": "velocity_threshold",
        "change": "0.5 → 0.6"
      }
    },
    ...
  ]
}
```

---

## Data Flow

```
Generation N Complete (simulations done, fitness computed)
    │
    ├─ Fitness scores available for all genomes
    └─ Evaluation context available (Blue Team performance)
    │
    ↓
Evolution Engine: Load Population
    ├─ Load all N genomes + fitness scores
    ├─ Rank by fitness (descending)
    └─ Identify elite (top 3) + breeding pool (top 5)
    │
    ↓
Selection Phase
    ├─ Elite (top 3) → preserved to Gen N+1
    ├─ Breeding pool (top 5) → mutated
    └─ Population Gen N+1: 3 elite + 2-3 best offspring
    │
    ↓
Mutation Phase (Deterministic - GUARANTEED)
    │
    For each parent in breeding_pool (5 parents):
    │
    ├─ Create offspring via deterministic mutation:
    │  ├─ Choose mutation type (CONTINUOUS/CATEGORICAL/STRUCTURAL/RANGE)
    │  ├─ Select random parameter
    │  ├─ Apply mutation algorithm
    │  ├─ Validate bounds
    │  └─ Output: valid offspring genome
    │
    └─ (Optional Enhancement Layer - LLM)
       If LLM_enabled AND generation < 3 AND fitness > 0.55:
         ├─ Prepare LLM prompt with genome + fitness + context
         ├─ Call LLM API: "Suggest mutations to improve evasion"
         ├─ Validate suggestions (bounds, consistency)
         ├─ If valid: apply to create LLM offspring
         ├─ If invalid: discard, use deterministic only
         └─ Log LLM result
    │
    ↓
Evaluation Phase (Offline)
    ├─ Simulate all offspring in new simulation run
    ├─ Blue Team may have retrained (new version)
    ├─ Compute fitness for each offspring
    └─ Compare fitness improvement
    │
    ↓
Selection of Next Gen (Keep best)
    ├─ Rank all candidates (elite + offspring)
    ├─ Select top 5-7 by fitness
    └─ These become Generation N+1 population
    │
    ↓
Convergence Check
    ├─ If fitness improves: continue
    ├─ If fitness plateaus (3 gens, <2% improvement): stop
    ├─ If generation ≥ max_generations: stop
    └─ Else: return to Generation N+1 population
    │
    ↓
Generation N+1 Ready
    └─ Provide to user / archive results
```

---

## Internal Components

### 1. Population Manager

**Responsibility:** Track population state across generations

**State:**
```python
class PopulationManager:
  def __init__(self, population_size=7, elite_size=3):
    self.population = []  # List of (genome, fitness) tuples
    self.generation = 0
    self.history = []  # All previous generations
  
  def add_generation(self, genomes_with_fitness):
    """Add evaluated generation to history."""
  
  def get_elite(self, top_n=3):
    """Return top N genomes by fitness."""
  
  def get_breeding_pool(self, top_n=5):
    """Return top N genomes for mutation."""
```

### 2. Selection Algorithm

**Responsibility:** Rank and select genomes

**Interface:**
```python
class SelectionAlgorithm:
  def rank_by_fitness(self, genomes):
    """Sort genomes by fitness_score (descending)."""
  
  def select_elite(self, ranked_genomes, elite_size=3):
    """Return top elite_size genomes."""
  
  def select_breeding_pool(self, ranked_genomes, pool_size=5):
    """Return top pool_size genomes for mutation."""
```

### 3. Mutation Engine

**Responsibility:** Apply mutation operators

**Interface:**
```python
class MutationEngine:
  def mutate_continuous(self, genome, param_name, perturbation_std=0.15):
    """Gaussian perturbation on numeric parameter."""
  
  def mutate_categorical(self, genome, param_name):
    """Random swap to different category value."""
  
  def mutate_structural(self, genome, phase_name):
    """Enable/disable or adjust lifecycle phase."""
  
  def mutate_range(self, genome, range_name, shift_std=0.2):
    """Shift [min, max] range up or down."""
  
  def mutate(self, genome, seeded_rng):
    """Apply ONE random mutation to genome (deterministic)."""
```

**Critical:** `mutate()` always returns valid genome; no fallback needed.

### 4. LLM Interface (Optional)

**Responsibility:** Call external LLM for mutation suggestions

**Interface:**
```python
class LLMInterface:
  def __init__(self, api_key, model="gpt-4"):
    """Initialize LLM client."""
  
  def suggest_mutations(
    self,
    genome,
    fitness_score,
    blue_team_context,
    generation
  ) -> Optional[List[Tuple[str, Any]]]:
    """
    Ask LLM: "How can we improve this attack?"
    Returns: list of (parameter, new_value) suggestions, or None if error.
    
    Example return:
      [("velocity", "MEDIUM"), ("amount_profile", "GRADUAL")]
    """
  
  def validate_suggestions(self, genome, suggestions) -> bool:
    """Check if suggestions are valid."""
```

**Error Handling:** Always graceful; LLM unavailability is acceptable.

### 5. Lineage Tracker

**Responsibility:** Maintain genome family tree

**Interface:**
```python
class LineageTracker:
  def record_mutation(
    self,
    offspring_genome,
    parent_id,
    mutation_type,
    mutation_details
  ):
    """Record genealogy metadata."""
  
  def get_family_tree(self, genome_id):
    """Return all ancestors of a genome."""
  
  def export_genealogy(self):
    """Export family tree for visualization."""
```

### 6. Convergence Detector

**Responsibility:** Monitor fitness plateau and determine stopping

**Interface:**
```python
class ConvergenceDetector:
  def __init__(self, threshold=0.02, window=3):
    """
    threshold: improvement < 2% considered plateau
    window: look at last 3 generations
    """
  
  def check_convergence(
    self,
    fitness_history: List[float],
    generation: int,
    max_generations: int
  ) -> Tuple[bool, str]:
    """
    Returns: (has_converged, reason)
    Reasons: "IMPROVEMENT", "PLATEAU", "MAX_GENERATIONS", "USER_STOP"
    """
```

---

## Algorithms/Models

### 1. Fitness-Ranked Selection

**Input:** Genomes with fitness scores

**Output:** Elite + breeding pool

**Algorithm:**
```
sorted_genomes = sort(genomes, key=fitness_score, reverse=True)

elite = sorted_genomes[0:elite_size]  # Keep top 3
breeding_pool = sorted_genomes[0:breeding_pool_size]  # Use top 5

# All elite are in breeding_pool (elite is subset of pool)
```

**Example:**
```
Genomes with fitness:
  G1: 0.72
  G2: 0.68
  G3: 0.65
  G4: 0.61
  G5: 0.58
  G6: 0.55
  G7: 0.51

Elite (top 3): [G1, G2, G3]
Breeding pool (top 5): [G1, G2, G3, G4, G5]

Offspring will come from: mutate(G1), mutate(G2), mutate(G3), mutate(G4), mutate(G5)
```

### 2. Deterministic Mutation (Complete Specification)

**For each parent in breeding_pool:**

```
1. Clone parent genome
2. Choose mutation_type with probabilities:
   - CONTINUOUS: 40%
   - CATEGORICAL: 30%
   - STRUCTURAL: 20%
   - RANGE_SHIFT: 10%

3. If CONTINUOUS:
   a. Randomly select numeric parameter from genome
   b. Sample perturbation: δ ~ N(0, 0.15)
   c. new_value = old_value * (1 + δ)
   d. Clamp to [parameter_min, parameter_max]
   e. Update genome parameter

4. If CATEGORICAL:
   a. Randomly select categorical parameter
   b. Sample new_value uniformly from allowed values
   c. Ensure new_value ≠ old_value
   d. Update genome parameter

5. If STRUCTURAL:
   a. Randomly select phase from lifecycle
   b. If phase.enabled:
      - p_disable = 0.50
      - new_enabled = random() > p_disable
   c. If not phase.enabled:
      - p_enable = 0.20
      - new_enabled = random() < p_enable
   d. If adjusting duration:
      - δ ~ N(0, 0.10)
      - new_duration = old_duration * (1 + δ)
      - Clamp to [min_duration, max_duration]

6. If RANGE_SHIFT:
   a. Randomly select range parameter [min, max]
   b. Compute center = (min + max) / 2
   c. Sample shift: Δ ~ N(0, 0.2)
   d. new_center = center * (1 + Δ)
   e. width = max - min
   f. new_min = new_center - width/2
   g. new_max = new_center + width/2
   h. Clamp to global bounds

4. Validate offspring (ensure still valid)
5. Update metadata: parent_id, generation, mutation_type
6. Return offspring genome
```

**Guarantee:** Always returns valid, in-bounds genome.

### 3. Convergence Detection

**Input:** Fitness history of last 3 generations

**Algorithm:**
```
Let fitness_history = [f_1, f_2, f_3]

Compute improvements:
  imp_1 = (f_2 - f_1) / f_1  # Improvement from gen 1 to 2
  imp_2 = (f_3 - f_2) / f_2  # Improvement from gen 2 to 3

Mean improvement:
  avg_improvement = (imp_1 + imp_2) / 2

Convergence decision:
  if avg_improvement < threshold (0.02):
    → Converged (plateau detected)
  else:
    → Not converged (continue)
```

**Example:**
```
Gen 0: fitness = 0.72
Gen 1: fitness = 0.73 (improvement: 1.4%)
Gen 2: fitness = 0.73 (improvement: 0.0%)

Converged? avg_improvement = 0.7% < 2% → YES, converged
```

---

## Important Parameters

### Population Parameters

| Parameter | Type | Value | Meaning |
|-----------|------|-------|---------|
| population_size | int | 7 | Total genomes per generation |
| elite_size | int | 3 | Genomes preserved unchanged |
| breeding_pool_size | int | 5 | Parents for mutation |
| max_generations | int | 5 | Max evolution iterations (MVP) |

### Convergence Parameters

| Parameter | Type | Value | Meaning |
|-----------|------|-------|---------|
| convergence_threshold | float | 0.02 | Plateau if <2% improvement |
| convergence_window | int | 3 | Generations to look back |
| max_no_improvement_gens | int | 3 | Stop after 3 gens w/o improvement |

### Mutation Parameters

| Parameter | Type | Value | Meaning |
|-----------|------|-------|---------|
| continuous_perturbation_std | float | 0.15 | ±15% for numeric mutations |
| categorical_random | bool | True | Random swap for categorical |
| structural_disable_prob | float | 0.50 | 50% disable if enabled |
| structural_enable_prob | float | 0.20 | 20% enable if disabled |
| range_shift_std | float | 0.20 | ±20% for range shifts |

### LLM Parameters

| Parameter | Type | Value | Meaning |
|-----------|------|-------|---------|
| llm_enabled | bool | true/false | Use LLM for suggestions? |
| llm_model | str | "gpt-4" | Which model to use |
| llm_generations_limit | int | 3 | Only use LLM up to gen 3 |
| llm_fitness_threshold | float | 0.55 | Only if fitness > this |
| llm_timeout_seconds | int | 30 | Max wait for LLM response |

---

## Interfaces with Other Components

### 1. Evaluation Engine Interface

**Called after simulation:**
```python
def get_generation_fitness_scores() -> List[Tuple[Genome, float]]:
  """
  Returns: [(genome_1, fitness_1), (genome_2, fitness_2), ...]
  Called by Evolution to rank and select.
  """
```

### 2. Simulation Engine Interface

**Provides genomes for simulation:**
```python
def get_next_generation_attacks() -> List[Genome]:
  """
  Returns: Attack genomes ready for simulation.
  Evolution creates these, Simulation executes them.
  """
```

### 3. LLM Service Interface (Optional)

**External API call:**
```python
def call_llm(
  genome: Dict,
  fitness: float,
  blue_team_context: Dict,
  prompt_template: str
) -> Optional[List[Tuple[str, Any]]]:
  """
  Call external LLM service.
  Returns: suggestions or None (if error).
  """
```

### 4. Persistence Interface (Storage)

**Save and load evolution state:**
```python
def save_generation(generation_num, genomes, fitness_scores):
  """Archive generation for analysis."""

def load_generation(generation_num) -> List[Tuple[Genome, float]]:
  """Load previous generation (for resume)."""
```

---

## Persistence Requirements

### Generation Archives (Required)

**Structure:**
```
evolution/
├── gen_0/
│   ├── population.json       # 7 genomes
│   ├── fitness_scores.json   # 7 fitness values
│   └── metadata.json         # Generation stats
├── gen_1/
│   ├── population.json
│   ├── fitness_scores.json
│   └── metadata.json
└── ...
```

**Contents (gen_0/population.json):**
```json
[
  {
    "genome": {attack_genome_structure},
    "attack_id": "IDENTITY-SYNTHETIC-SLOW_BUILD-001",
    "fitness": 0.72,
    "parent_id": null,
    "mutation_type": "SEED"
  },
  ...
]
```

### Lineage Metadata (Required for Genealogy)

**File: evolution/lineage.json**
```json
{
  "IDENTITY-SYNTHETIC-SLOW_BUILD-001": {
    "generation": 0,
    "parent": null,
    "children": ["IDENTITY-SYNTHETIC-SLOW_BUILD-GEN1-001", ...],
    "fitness": 0.72,
    "mutation_type": "SEED"
  },
  "IDENTITY-SYNTHETIC-SLOW_BUILD-GEN1-001": {
    "generation": 1,
    "parent": "IDENTITY-SYNTHETIC-SLOW_BUILD-001",
    "children": [...],
    "fitness": 0.75,
    "mutation_type": "CONTINUOUS",
    "mutation_details": {
      "parameter": "velocity_threshold",
      "old_value": 0.5,
      "new_value": 0.6
    }
  }
}
```

### Evolution Report (Recommended)

**File: evolution/report.json**
```json
{
  "total_generations": 5,
  "initial_best_fitness": 0.72,
  "final_best_fitness": 0.78,
  "fitness_improvement": 0.06,
  "convergence_generation": 4,
  "convergence_reason": "PLATEAU",
  "total_offspring_created": 15,
  "deterministic_successful": 15,
  "llm_suggested": 2,
  "llm_valid": 2,
  "llm_invalid": 0,
  "mutation_type_distribution": {
    "CONTINUOUS": 6,
    "CATEGORICAL": 5,
    "STRUCTURAL": 3,
    "RANGE_SHIFT": 1
  }
}
```

---

## Metrics Produced

Evolution Engine produces **process metrics** (not final evaluation metrics):

| Metric | Type | When | Used For |
|--------|------|------|----------|
| fitness_improvement_per_gen | float | Each generation | Convergence detection |
| population_diversity | float | Each generation | Evolution health |
| offspring_validity_rate | float | Each generation | Mutation reliability |
| llm_suggestion_validity | float | Per LLM call | LLM quality assessment |
| mutation_type_frequency | dict | Each generation | Mutation balance |
| elite_fitness_stability | float | Each generation | Elite preservation |

**NOT produced by Evolution:**
- Final attack success rates (Evaluation Engine)
- Blue Team accuracy (Blue Team + Evaluation)
- Attack fidelity scores (Evaluation Engine)

---

## Failure/Error Cases

### 1. Fitness Score Unavailable

**Condition:** Evaluation Engine doesn't return fitness scores

**Handling:**
- Log error: "Fitness scores missing for generation N"
- Use previous generation fitness if available
- Rank by proxy metric (e.g., detection_rate)
- Mark generation as "degraded_ranking"
- Continue evolution

### 2. LLM API Fails

**Condition:** LLM service timeout or error

**Handling:**
- Log LLM error (e.g., "Timeout after 30s")
- Skip LLM enhancement for this parent
- Use deterministic mutation only
- Mark genome as "llm_skipped"
- Continue evolution

### 3. LLM Returns Invalid Suggestions

**Condition:** LLM suggestions outside parameter bounds

**Handling:**
- Log invalid suggestions with values
- Discard LLM offspring
- Use deterministic mutation only
- Mark as "llm_invalid"
- No fallback to LLM again for this parent

### 4. Mutation Produces Invalid Genome

**Condition:** Mutation violates bounds (should not happen)

**Handling:**
- Log critical error (should not occur)
- Retry mutation with stricter bounds
- If still fails, use original parent unchanged
- Mark as "mutation_failed"
- Investigate mutation implementation

### 5. Genome Validation Fails

**Condition:** Offspring doesn't pass consistency checks

**Handling:**
- Log validation error with details
- Attempt repair (clamp values, fix relationships)
- If repair fails, use parent unchanged
- Mark as "validation_failed"

### 6. Population Becomes Homogeneous

**Condition:** All genomes nearly identical (low diversity)

**Handling:**
- Compute population diversity metric
- If diversity < threshold:
  - Increase mutation perturbation (ε→1.5ε)
  - Increase LLM calls
  - Log diversity warning
- Continue evolution

---

## Reproducibility Requirements

### Deterministic Mutation

**Requirement:** Same parent + same seed → identical offspring

**Implementation:**
- Use seeded RNG for all stochastic choices
- No randomness outside seeded RNG
- Gaussian samples deterministic with seed
- Probability thresholds deterministic with seed

**Verification:**
```python
offspring1 = mutate(parent, seed=42)
offspring2 = mutate(parent, seed=42)
assert offspring1 == offspring2  # Must be identical
```

### Reproducible Lineage

**Requirement:** Replay evolution → identical family tree

**Implementation:**
- Record seed for each mutation
- Record all LLM decisions
- Track parent_id in genome metadata
- Deterministic population ranking (no ties)

**Verification:**
```python
gen1_replay = evolve(gen0, num_generations=5, seed=42)
gen1_archive = load_archived_gen1()
assert gen1_replay == gen1_archive  # Identical result
```

### Audit Trail

**For each generation:**
- Record seed used
- Record all mutations applied
- Record LLM calls + responses
- Record fitness improvements
- Record convergence decision

**Use:** Trace evolution decisions, debug, reproduce

---

## Out-of-Scope Functionality

❌ **Evolution Engine does NOT:**

- Simulate attacks (Simulation Engine)
- Score fitness (Evaluation Engine)
- Train Blue Team (Blue Team)
- Execute attacks (Red Team)
- Compute metrics (Evaluation Engine)
- Persist Payment World state (Simulation Engine)
- Generate transactions (Generative Engine)
- Fine-tune LLM (external responsibility)
- Create new genome structure (only mutate parameters)
- Make strategic decisions beyond fitness optimization
- Predict future Blue Team strength

---

## Key Architectural Distinctions

### Deterministic vs. LLM Mutations

- **Deterministic:** Guaranteed, always produces valid offspring, reproducible
- **LLM:** Enhancement layer, fallback to deterministic if unavailable

### Selection vs. Mutation

- **Selection:** Rank and choose parents (fitness-based)
- **Mutation:** Vary genomes (introduce diversity)

### Convergence vs. Stagnation

- **Convergence:** Fitness plateau detected, stop evolution
- **Stagnation:** No improvement several gens, manually investigated

### Fitness Improvement vs. Novelty

- **Fitness Improvement:** Attack more successful against current Blue Team
- **Novelty:** Genome different from parent (measured by mutation distance)

---

## Summary

The Evolution Engine improves Attack Genomes through fitness-based selection and deterministic mutation, with optional LLM enhancement. It guarantees convergence via deterministic mutations (LLM failure-tolerant), tracks lineage for genealogy analysis, and supports reproducible replay. The design prioritizes simplicity and reliability: deterministic mutations always work, elite preservation ensures monotonic fitness improvement, convergence detection stops evolution at plateau, and LLM suggestions are optional enhancements that never block evolution.
