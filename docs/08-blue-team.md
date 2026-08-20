\# **FRAUDWAR Blue Team**

\## **Purpose**

Define the Blue Team: the fraud detection and learning system that observes transactions in real-time, makes allow/review/block decisions, and iteratively improves detection through between-simulation learning. The Blue Team represents the defensive side of the adversarial loop, learning from Red Team attacks to strengthen its models.

\## **Scope**

This document defines:

\- Detection model architecture (LightGBM-based)

\- Real-time scoring and decision-making

\- Feature engineering and selection

\- Between-simulation model retraining

\- Held-out evaluation data strategy

\- Model versioning

\- Learning pipeline architecture

\- Data visibility and constraints

Out of scope:

\- Attack simulation mechanics (see simulation.md)

\- Metric computation (see evaluation.md)

\- Attack orchestration (see red-team.md)

\- Genome design (see attack-genome.md)

\- Transaction generation (see generation.md)

\---

\## **Responsibilities**

The Blue Team has four core responsibilities:

\### **1. Real-Time Transaction Scoring**

**\*\*Input:\*\*** Transaction event (during simulation execution)

**\*\*Process:\*\***

\`\`\`

1\. Receive TRANSACTION event from Simulation Engine

2\. Extract features from transaction + context (see Features section)

3\. Load trained LightGBM model

4\. Score transaction: risk\_score ∈ [0, 1]

5\. Apply decision threshold:

   - risk\_score ≥ 0.80 → BLOCK (high confidence fraud)

   - 0.60 ≤ risk\_score < 0.80 → REVIEW (manual investigation flag)

   - risk\_score < 0.60 → ALLOW (approve transaction)

6\. Create DETECTION event (if flagged)

7\. Create MITIGATION event (action taken)

\`\`\`

**\*\*Output:\*\*** DETECTION and MITIGATION events, transaction status update

**\*\*Latency:\*\*** \~100ms simulated time (added to transaction timestamp)

**\*\*Data Visibility:\*\***

\- ✅ CAN see: Transaction details, account history, device/IP context, behavioral patterns

\- ❌ CANNOT see: ground\_truth, attack\_id, Red Team strategy, future events

\### **2. Between-Simulation Learning**

**Input:** Simulation results (event log with ground_truth labels)

**Process:**

```text
1. After simulation completes
2. Query event log for FRAUD transactions where detected=FALSE
   (these are missed/evaded attacks)
3. Extract features for missed fraud
4. Deterministically reserve the designated held-out portion of newly
   observed learning data BEFORE adding anything to the training corpus
5. Add ONLY training-eligible data to the cumulative training corpus
6. Retrain a candidate LightGBM using the TRAIN partition
7. Evaluate the candidate on the VALIDATION partition
8. Compare candidate with the previous model using VALIDATION metrics only
9. If selected, deploy as LightGBM v(N+1)
10. Evaluate the selected model on the frozen HELD-OUT TEST set for final reporting
11. If not selected, retain the previous deployed model
```

**Output:** New model version, validation metrics, and final held-out evaluation report

### **3. Feature Engineering**

**\*\*Input:\*\*** Transaction event + Payment World state

**\*\*Process:\*\***

\`\`\`

1\. Feature Extraction (deterministic)

   - Compute 19 handcrafted features

   - See Features section for details

2\. Feature Normalization (fitted during training)

   - Scaler: StandardScaler on numeric features

   - Encoding: One-hot encode categorical features

3\. Feature Selection (determined at model training)

   - Keep all 19 features initially

   - Optional: feature importance analysis post-training

4\. Return feature vector ready for model input

\`\`\`

**\*\*Output:\*\*** Normalized feature vector

\### **4. Model Versioning and Deployment**

**\*\*Input:\*\*** Trained LightGBM model

**\*\*Process:\*\***

\`\`\`

1\. Save trained model with metadata:

   - Model version (v1, v2, v3, ...)

   - Training data version

   - Training date and time

   - Training metrics (precision, recall, F1)

   - Feature scaler (fitted)

   - Number of training samples

2\. Version model in filesystem:

   - Path: models/lightgbm\_v{N}.pkl

   - Metadata: models/lightgbm\_v{N}\_metadata.json

3\. At simulation startup, load specified model version:

   - Load from config: blue\_team.model\_version = "lightgbm\_v2"

   - Load model + scaler from disk

   - Ready for inference

4\. Track model lineage:

   - v1: Bootstrap fraud (initial)

   - v2: v1 + Sim1 missed fraud

   - v3: v2 + Sim2 missed fraud

   - etc.

\`\`\`

**\*\*Output:\*\*** Deployed, versioned model ready for simulation

\---

\## **Inputs**

\### **1. Transaction Event (Real-Time)**

**\*\*From Simulation Engine (during simulation):\*\***

\`\`\`json

{

  "transaction\_id": "UUID",

  "account\_id": "UUID",

  "merchant\_id": "UUID",

  "amount": 1500.00,

  "channel": "WEB | MOBILE | API",

  "device\_id": "UUID",

  "ip\_id": "UUID",

  "timestamp": "ISO8601 (simulation time)",

  "transaction\_type": "PURCHASE | TRANSFER | WITHDRAWAL",

  "merchant\_category": "ELECTRONICS | GROCERY | ...",

  "card\_id": "UUID",

  "status": "PENDING"

}

\`\`\`

**\*\*NOT included (hidden from Blue Team):\*\***

\- ground\_truth: LEGITIMATE or FRAUD

\- attack\_id: Reference to attack campaign

\- Red Team strategy or genome details

\- Attack phase information

\### **2. Payment World Context (Real-Time)**

**\*\*Queried during feature extraction:\*\***

\`\`\`python

account = query\_payment\_world("Account", account\_id)

*# Returns: account\_type, balance, status, created\_at, risk\_score*

customer = query\_payment\_world("Customer", account.customer\_id)

*# Returns: age\_band, location, risk\_profile, status*

device = query\_payment\_world("Device", device\_id)

*# Returns: device\_type, os, location, first\_seen, trust\_score, account\_count*

ip = query\_payment\_world("IP", ip\_id)

*# Returns: country, asn\_type, risk\_score, account\_count*

transactions\_last\_24h = query\_payment\_world(

  "Transaction",

  account\_id=account\_id,

  timestamp\_after=(now - 24h)

)

*# Returns: list of transactions*

transactions\_last\_7d = query\_payment\_world(

  "Transaction",

  account\_id=account\_id,

  timestamp\_after=(now - 7d)

)

*# Returns: list of transactions*

\`\`\`

\### **3. Historical Transaction Data (For Training)**

**Bootstrap Fraud Dataset:**

- ~2000 total transactions labeled FRAUD
- Source: Synthetic, hand-curated examples
- Explicitly marked as bootstrap for transparency
- Never claim real-world representative
- Deterministically partitioned into TRAIN, VALIDATION, and HELD-OUT TEST before v1 training

**Baseline Transactions:**

- ~20000 total transactions labeled LEGITIMATE
- Source: Simulation-generated customer behavior
- Deterministically partitioned so the held-out legitimate portion remains untouched

**Simulation-Missed Fraud (Gen 1+):**

- Attacks evaded detection in previous simulations
- Source: Simulation ground_truth labels
- Partitioned when first admitted to the learning corpus
- Only the training-eligible portion is added to cumulative training

**Held-Out Test Set:**

- Persistent, deterministic evaluation reserve
- Contains both FRAUD and LEGITIMATE examples
- Includes reserved bootstrap examples and designated simulation reserves
- NEVER used for training, feature selection, threshold tuning, model selection, or deployment decisions
- Used only for final unbiased evaluation

---

\## **Outputs**

\### **1. DETECTION Events (Real-Time)**

**\*\*When transaction scored ≥ 0.60:\*\***

\`\`\`json

{

  "event\_type": "DETECTION",

  "transaction\_id": "UUID",

  "account\_id": "UUID",

  "risk\_score": 0.82,

  "confidence": "HIGH",

  "detection\_reason": "velocity\_spike | amount\_anomaly | device\_change | ...",

  "timestamp": "ISO8601 (100ms after transaction time)"

}

\`\`\`

\### **2. MITIGATION Events (Real-Time)**

**\*\*Action taken based on risk\_score:\*\***

\`\`\`json

{

  "event\_type": "MITIGATION",

  "detection\_id": "UUID (reference to DETECTION)",

  "transaction\_id": "UUID",

  "account\_id": "UUID",

  "action": "BLOCK | REVIEW | ALLOW",

  "decision\_reason": "risk\_score=0.82 exceeds 0.80 threshold",

  "timestamp": "ISO8601"

}

\`\`\`

**\*\*Actions:\*\***

\- BLOCK: Transaction denied, not cleared to Payment Network

\- REVIEW: Flagged for manual investigation, held in REVIEW status

\- ALLOW: Approved, proceeds normally

\### **3. Retraining Metadata (Between Simulations)**

**\*\*After simulation + model retraining:\*\***

\`\`\`json

{

  "model\_version": "lightgbm\_v3",

  "created\_at": "ISO8601",

  "created\_from": {

    "bootstrap\_fraud": 2000,

    "baseline\_legitimate": 20000,

    "sim1\_missed\_fraud": 245,

    "sim2\_missed\_fraud": 189,

    "total\_training\_samples": 22434,

    "held\_out\_test\_samples": 222

  },

  "training\_metrics": {

    "precision": 0.87,

    "recall": 0.91,

    "f1": 0.89,

    "roc\_auc": 0.94,

    "false\_positive\_rate": 0.08

  },

  "feature\_importance": [

    {"feature": "velocity\_24h", "importance": 0.18},

    {"feature": "amount\_vs\_history", "importance": 0.16},

    ...

  ]

}

\`\`\`

\### **4. Model Deployment Package**

**\*\*Saved to disk (between simulations):\*\***

\`\`\`

models/

├── lightgbm\_v1.pkl

├── lightgbm\_v1\_scaler.pkl

├── lightgbm\_v1\_metadata.json

├── lightgbm\_v2.pkl

├── lightgbm\_v2\_scaler.pkl

├── lightgbm\_v2\_metadata.json

└── ...

\`\`\`

\---

\## **Data Flow**

```text
INITIALIZATION:

  Raw bootstrap + baseline data
        ↓
  Deterministic partition
        ├── TRAIN
        ├── VALIDATION
        └── FROZEN HELD-OUT TEST
                  ↓
        reserve before training
        ↓
  Fit preprocessing on TRAIN only
        ↓
  Train LightGBM v1 on TRAIN
        ↓
  Use VALIDATION for model/threshold selection
        ↓
  Deploy selected v1

REAL-TIME SIMULATION:

  TRANSACTION
      ↓
  deterministic feature extraction
      ↓
  preprocessing
      ↓
  LightGBM predict_proba
      ↓
  risk_score
      ├── >= 0.80 → BLOCK
      ├── >= 0.60 → REVIEW
      └── < 0.60 → ALLOW
      ↓
  DETECTION + MITIGATION events

BETWEEN SIMULATIONS:

  Simulation results
      ↓
  missed FRAUD
      ↓
  deterministic reservation
      ├── training-eligible
      └── held-out reserve
      ↓
  add ONLY training-eligible data
      ↓
  train candidate
      ↓
  validate candidate
      ↓
  select/deploy candidate using VALIDATION only
      ↓
  final reporting on frozen HELD-OUT TEST only
```

**Invariant:** The HELD-OUT TEST set is reserved before training and never
influences fitting, feature selection, threshold selection, model selection,
or deployment decisions.

## **Internal Components**

\### **1. Feature Extractor**

**\*\*Responsibility:\*\*** Compute 19 base logical features from transaction + context

**\*\*Input:\*\*** Transaction event + Payment World queries

**\*\*Output:\*\*** Preprocessed model input vector of dimension N after categorical encoding

**\*\*Features (detailed in Features section below)\*\***

\### **2. Risk Scorer**

**\*\*Responsibility:\*\*** Compute risk\_score using trained model

**\*\*Interface:\*\***

\`\`\`python

class **RiskScorer**:

  def **\_\_init\_\_**(self, model\_path: str, scaler\_path: str):

    """Load trained LightGBM + scaler."""

  def **score**(self, features: np.ndarray) -> float:

    """

    Compute risk\_score ∈ [0, 1].

    Uses LightGBM probability output.

    """

\`\`\`

**\*\*Latency:\*\*** <100ms (acceptable for simulation)

\### **3. Decision Engine**

**\*\*Responsibility:\*\*** Apply decision thresholds

**\*\*Interface:\*\***

\`\`\`python

class **DecisionEngine**:

  def **decide**(self, risk\_score: float) -> str:

    """

    Apply decision rules.

    Returns: "BLOCK" | "REVIEW" | "ALLOW"

    - risk\_score ≥ 0.80 → BLOCK

    - 0.60 ≤ risk\_score < 0.80 → REVIEW

    - risk\_score < 0.60 → ALLOW

    """

  def **update\_thresholds**(self, block\_threshold=0.80, review\_threshold=0.60):

    """Adjust thresholds between simulations if needed."""

\`\`\`

\### **4. Feature Scaler**

**\*\*Responsibility:\*\*** Normalize features for model input

**\*\*Implementation:\*\*** sklearn.preprocessing.StandardScaler (or similar)

**\*\*Usage:\*\***

\`\`\`python

*# Training:*

scaler.fit(X\_train)  *# Learn mean/std from training data*

*# Inference:*

X\_normalized = scaler.transform(X\_test)  *# Apply learned mean/std*

\`\`\`

**\*\*Persistence:\*\*** Saved with model (\`lightgbm\_v1\_scaler.pkl\`)

\### **5. Model Trainer**

**Responsibility:** Train LightGBM on the TRAIN partition.

**Interface:**

```python
class ModelTrainer:

    def train(
        self,
        X_train: np.ndarray,
        y_train: np.ndarray,
        X_val: np.ndarray,
        y_val: np.ndarray
    ) -> Tuple[LGBMClassifier, Dict]:
        """
        Train using TRAIN data.
        VALIDATION is used for model-development evaluation.
        HELD-OUT TEST is never passed to training or selection.
        """

    def save_model(self, model, preprocessing, version: str, metadata: Dict):
        """Persist model, preprocessing schema, version and metadata."""
```

### **6. Learning Pipeline**

**Responsibility:** Orchestrate retraining between simulations.

**Process:**

```python
class LearningPipeline:

    def retrain_from_simulation(
        self,
        simulation_results,
        previous_model_version: str
    ) -> str:
        """
        1. Extract missed fraud
        2. Reserve held-out portion before adding data to training
        3. Add only training-eligible data to cumulative training data
        4. Train candidate on TRAIN
        5. Evaluate candidate on VALIDATION
        6. Select candidate using VALIDATION only
        7. Save/version selected model
        8. Evaluate selected model on frozen HELD-OUT TEST for final reporting
        9. Return new version
        """
```

## **Features (19 Base Logical Features)

\### **Transaction-Level Features (5)**

\| Feature | Type | Computation | Meaning |

\|---------|------|-----------|---------|

\| txn\_amount | numeric | From TRANSACTION event | Transaction amount ($) |

\| amount\_pct\_balance | numeric | txn\_amount / account.balance | Amount as % of account balance |

\| merchant\_risk\_tier | categorical | Merchant property | Risk category (LOW/MEDIUM/HIGH) |

\| transaction\_category | categorical | From event | Type (PURCHASE/TRANSFER/WITHDRAWAL) |

\| channel | categorical | From event | Channel (WEB/MOBILE/API) |

\### **Velocity Features (5)**

\| Feature | Type | Computation | Meaning |

\|---------|------|-----------|---------|

\| txn\_count\_24h | numeric | COUNT(TRANSACTION where timestamp > now-24h) | Transactions last 24h |

\| sum\_amount\_24h | numeric | SUM(amount where timestamp > now-24h) | $ total last 24h |

\| max\_amount\_24h | numeric | MAX(amount where timestamp > now-24h) | Largest txn last 24h |

\| txn\_count\_7d | numeric | COUNT(TRANSACTION where timestamp > now-7d) | Transactions last 7d |

\| sum\_amount\_7d | numeric | SUM(amount where timestamp > now-7d) | $ total last 7d |

\### **Account Features (3)**

\| Feature | Type | Computation | Meaning |

\|---------|------|-----------|---------|

\| account\_age\_days | numeric | (now - account.created\_at) in days | Account age |

\| balance | numeric | From Account entity | Current balance |

\| account\_type | categorical | From Account entity | Type (CHECKING/SAVINGS/CREDIT) |

\### **Device Features (2)**

\| Feature | Type | Computation | Meaning |

\|---------|------|-----------|---------|

\| is\_new\_device | boolean | device.first\_seen > account.created\_at + 24h | Device not on account at creation |

\| device\_account\_count | numeric | COUNT(ACCOUNT where device\_id=X) | How many accounts use this device |

\### **IP Features (2)**

\| Feature | Type | Computation | Meaning |

\|---------|------|-----------|---------|

\| is\_new\_ip | boolean | ip.first\_seen > account.created\_at + 24h | IP not on account at creation |

\| ip\_account\_count | numeric | COUNT(ACCOUNT where ip\_id=X) | How many accounts use this IP |

\### **Behavioral Features (2)**

\| Feature | Type | Computation | Meaning |

\|---------|------|-----------|---------|

\| amount\_vs\_history\_percentile | numeric | percentile(current\_amount, historical\_amounts) | Where current amount ranks |

\| category\_consistency | numeric | (count matching category last 30d) / (total txns last 30d) | How consistent with user behavior |

\### **Derived Features (for Agentic Attacks)**

Optional extension features, added only when the agentic feature schema is enabled:

\| Feature | Type | Computation | Meaning |

\|---------|------|-----------|---------|

\| has\_agent\_intent | boolean | EXISTS(INTENT for this account) | Account using agent? |

\| intent\_exceeds\_limit | boolean | transaction.amount > intent.max\_amount | Exceeds intent? |

\---

\## **Algorithms/Models**

\### **1. LightGBM Classification**

**\*\*Model Type:\*\*** Gradient Boosting Classifier (GBDT)

**\*\*Hyperparameters (Fixed):\*\***

\`\`\`python

LGBMClassifier(

  n\_estimators=100,

  max\_depth=7,

  learning\_rate=0.05,

  min\_data\_in\_leaf=20,

  num\_leaves=31,

  random\_state=42,

  verbose=-1

)

\`\`\`

**\*\*Rationale:\*\***

\- Fast inference (needed for real-time scoring)

\- Interpretable (feature importance available)

\- Standard fraud detection baseline

\- No tuning (fixed hyperparams for consistency)

**\*\*Training:\*\***

\`\`\`python

*# Binary classification: 0=LEGITIMATE, 1=FRAUD*

*# Classes: LEGITIMATE (majority), FRAUD (minority)*

*# Imbalance: LightGBM handles natively with class\_weight='balanced'*

model.fit(X\_train, y\_train, eval\_set=[(X\_val, y\_val)])

\`\`\`

\### **2. Probability Thresholding**

**\*\*Model Output:\*\*** LightGBM produces probabilities (predict\_proba)

**\*\*Conversion to Risk Score:\*\***

\`\`\`python

risk\_score = model.predict\_proba(features)[:, 1]  *# P(fraud)*

*# risk\_score ∈ [0, 1]*

\`\`\`

**\*\*Decision Thresholds:\*\***

\`\`\`python

def **decide**(risk\_score):

  if risk\_score >= 0.80:

    return "BLOCK"        *# High confidence fraud*

  elif risk\_score >= 0.60:

    return "REVIEW"       *# Suspicious, manual review*

  else:

    return "ALLOW"        *# Approve transaction*

\`\`\`

**\*\*Tuning:\*\*** Thresholds set based on performance-cost tradeoff (not detailed here)

\### **3. Incremental Learning**

**Strategy:** Cumulative learning over simulations without contaminating the held-out evaluation set.

```text
Gen 1:
  Bootstrap + baseline
       ↓
  deterministic TRAIN / VALIDATION / HELD-OUT TEST split
       ↓
  train v1 using TRAIN only

Gen 2+:
  previous training corpus
       +
  newly missed fraud
       ↓
  deterministic reservation
       ├── training-eligible data → cumulative training
       └── held-out reserve → evaluation only
       ↓
  train candidate
       ↓
  VALIDATION-based selection
       ↓
  deploy selected model
```

**Held-Out Test:**

- Frozen and versioned
- Never used for training or model selection
- Contains both FRAUD and LEGITIMATE examples
- Used only for final unbiased evaluation
- MVP claim: **generalization to held-out transaction instances**
- MVP does NOT claim unseen attack-type, genome, or family generalization
- Genome/family holdouts are optional future experiments requiring reservation before training

## **Important Parameters**

\### **Scoring Parameters**

\| Parameter | Type | Value | Meaning |

\|-----------|------|-------|---------|

\| block\_threshold | float | 0.80 | Risk score ≥ this → BLOCK |

\| review\_threshold | float | 0.60 | Risk score ≥ this → REVIEW |

\| allow\_threshold | float | 0.00 | Risk score < review → ALLOW |

\| real\_time\_latency\_ms | int | 100 | Latency added to detection |

\### **Model Parameters**

\| Parameter | Type | Value | Meaning |

\|-----------|------|-------|---------|

\| n\_estimators | int | 100 | Number of trees |

\| max\_depth | int | 7 | Tree depth |

\| learning\_rate | float | 0.05 | Boosting learning rate |

\| min\_data\_in\_leaf | int | 20 | Minimum samples per leaf |

\| random\_state | int | 42 | Reproducibility seed |

\### **Training Parameters**

\| Parameter | Type | Value | Meaning |

\|-----------|------|-------|---------|

\| bootstrap\_samples | int | 2000 | Initial fraud examples |

\| baseline\_samples | int | 20000 | Initial legitimate examples |

\| held\_out\_fraction | float | 0.10 | Held-out test set size |

\| class\_weight | str | "balanced" | Handle class imbalance |

\---

\## **Interfaces with Other Components**

\### **1. Simulation Engine Interface**

**\*\*Called by:\*\*** Simulation Engine during event processing

**\*\*Real-time interaction:\*\***

\`\`\`python

def **detect\_transaction**(transaction\_event: Dict) -> Tuple[str, float]:

  """

  Score transaction and return decision.

  Returns: (action, risk\_score)

  - action: "BLOCK" | "REVIEW" | "ALLOW"

  - risk\_score: numeric [0, 1]

  """

\`\`\`

**\*\*Creates events:\*\***

\- DETECTION (if risk\_score ≥ 0.60)

\- MITIGATION (with action taken)

\### **2. Payment World Interface**

**\*\*Access:\*\*** Read-only queries

**\*\*Queries:\*\***

\- Account(account\_id) → attributes

\- Customer(customer\_id) → attributes

\- Device(device\_id) → attributes

\- IP(ip\_id) → attributes

\- Transaction.filter(...) → transaction history

\### **3. Evaluation Engine Interface**

**\*\*After simulation:\*\***

\`\`\`python

def **get\_detection\_metrics**() -> Dict:

  """

  Return detection accuracy metrics.

  Returns: {

    "precision": float,

    "recall": float,

    "f1": float,

    "false\_positive\_rate": float,

    "generalization\_accuracy": float  # On held-out

  }

  """

\`\`\`

\### **4. Evolution Engine Interface**

**\*\*Between simulations:\*\***

\`\`\`python

def **retraining\_status**() -> Dict:

  """

  Return retraining progress.

  Returns: {

    "previous\_version": str,

    "new\_version": str,

    "training\_samples\_added": int,

    "metrics\_improvement": Dict

  }

  """

\`\`\`

\---

\## **Persistence Requirements**

\### **Trained Models (Required)**

**\*\*File Structure:\*\***

\`\`\`

models/

├── lightgbm\_v1.pkl          # Trained LightGBM classifier

├── lightgbm\_v1\_scaler.pkl   # Feature scaler

├── lightgbm\_v1\_metadata.json # Training metadata

├── lightgbm\_v2.pkl

├── lightgbm\_v2\_scaler.pkl

├── lightgbm\_v2\_metadata.json

└── ...

\`\`\`

**\*\*Model Metadata Contents:\*\***

\`\`\`json

{

  "version": "v1",

  "created\_at": "ISO8601",

  "training\_data": {

    "bootstrap\_fraud": 2000,

    "baseline\_legitimate": 20000,

    "simulation\_misses": []

  },

  "training\_metrics": {

    "precision": "computed_after_training",

    "recall": "computed_after_training",

    "f1": "computed_after_training",

    "roc\_auc": 0.92

  },

  "feature\_count": 19,

  "class\_distribution": {

    "LEGITIMATE": 20000,

    "FRAUD": 2000

  }

}

\`\`\`

\### **Training Data (Required)**

**\*\*Maintained between simulations:\*\***

\`\`\`

training\_data/

├── bootstrap\_fraud.csv       # Initial fraud examples (2000)

├── baseline\_legitimate.csv   # Initial legitimate (20000)

├── sim1\_missed\_fraud.csv     # Sim1 evaded attacks

├── sim2\_missed\_fraud.csv     # Sim2 evaded attacks

└── ...

\`\`\`

**\*\*Held-Out Test Set (Critical):\*\***

\`\`\`

evaluation\_data/

├── held\_out\_fraud\_bootstrap.csv  # 10% of bootstrap (never trained)

├── held\_out\_simulation.csv        # Reserve from each sim (never trained)

└── ...

\`\`\`

\### **Held-Out Test Strategy: Instance vs. Genome vs. Family**

**\*\*Important Distinction:\*\*** Held-out evaluation has multiple levels:

**\*\*A. Held-Out INSTANCES (Primary):\*\***

\- Specific transaction instances NEVER used for training

\- Source: 10% of bootstrap fraud + \~20% of simulations

\- From both KNOWN attack types and genomes that WERE used in training

\- Tests: Blue Team generalization to new transaction patterns from same attacks

\- Quality: Valid and important, but NOT "unseen attack types"

**\*\*B. Held-Out GENOMES/VARIANTS (Optional):\*\***

\- Specific attack genomes/variants NEVER used for ANY training

\- Would require reserving genomes before training begins

\- Example: "Don't train on IDENTITY-SYNTHETIC variants 1-3, reserve variant 4 for test"

\- Tests: True genome-level generalization

\- Implementation: Requires explicit planning during genome design

**\*\*C. Held-Out ATTACK FAMILIES (Optional, if feasible):\*\***

\- Entire attack family (e.g., IDENTITY or PAYMENT domains) reserved from training

\- Would require sufficient attack taxonomy diversity

\- Example: "Train on IDENTITY only, test on PAYMENT only"

\- Tests: Cross-family attack generalization

\- Implementation: Requires project structure to support (see attack-taxonomy.md)

**\*\*Current Implementation (MVP):\*\***

\- Focuses on (A) held-out instances for robustness measurement

\- (B) and (C) are optional future enhancements

\- Terminology in metrics should clarify "generalization to held-out instances" not claim "unseen attack types"

\### **Detection Log (Optional)**

**For audit trail:**

```text
logs/

└── detections_sim{N}.csv
    ├─ transaction_id
    ├─ risk_score
    ├─ decision (BLOCK/REVIEW/ALLOW)
    ├─ detected (risk_score >= 0.60)
    ├─ ground_truth (available only post-simulation)
    └─ ...
```

`decision` and `ground_truth` are different label spaces and MUST NOT be
compared directly. Evaluation derives TP/FP/TN/FN from `detected` versus
`ground_truth`.

## **Metrics Produced**

Blue Team produces **\*\*detection metrics\*\*** used by Evaluation:

\| Metric | Type | When | Used For |

\|--------|------|------|----------|

\| precision | float | After simulation | Detection accuracy |

\| recall | float | After simulation | Detection coverage |

\| f1 | float | After simulation | Balanced accuracy |

\| roc\_auc | float | After simulation | Model discrimination |

\| false\_positive\_rate | float | After simulation | False alarms |

\| generalization\_accuracy | float | Post-training evaluation | Held-out transaction instances |

**\*\*NOT produced by Blue Team:\*\***

\- Fitness scores (Evaluation Engine)

\- Attack success metrics (Evaluation Engine)

\- Fidelity scores (Evaluation Engine)

\- Evolution metrics (Evolution Engine)

\---

\## **Failure/Error Cases**

### **1. Model Loading Fails**

- Log fatal error with model path
- Mark Blue Team model execution as INVALID
- Do NOT generate random predictions
- Do NOT treat affected transactions as valid model predictions
- Follow Simulation Engine error policy for abort/continue behavior

### **2. Feature Extraction Fails**

- Log warning with transaction ID
- Impute missing features only using the training-derived preprocessing policy
- Continue scoring only if the resulting feature vector is valid
- Mark transaction as `feature_imputed`

### **3. Prediction Error**

- Log error with traceback
- Do NOT default to ALLOW, BLOCK, or REVIEW
- Mark result as `scoring_error`
- Do NOT include the invalid prediction as an ordinary model prediction
- Follow Simulation Engine error policy for abort/continue behavior

### **4. Class Imbalance in Retraining**

- Use LightGBM's `class_weight='balanced'`
- Log class distribution warning
- Monitor precision/recall on VALIDATION
- Never modify the HELD-OUT TEST set

### **5. Threshold Adjustment Needed**

- Evaluate candidate thresholds on VALIDATION only
- Select thresholds using the stated performance/cost criterion
- Apply selected thresholds to the next simulation
- Never use HELD-OUT TEST data for threshold selection
- Log threshold changes for auditability

## **Reproducibility Requirements**

\### **Deterministic Feature Extraction**

**\*\*Requirement:\*\*** Same transaction + same Payment World state = identical features

**\*\*Implementation:\*\***

\- Features computed from deterministic queries

\- No randomness in feature extraction

\- Scaler fitted deterministically (no randomness)

\- Same feature order every time

**\*\*Verification:\*\***

\`\`\`python

tx = transaction\_1

features\_1 = extract\_features(tx)

features\_2 = extract\_features(tx)

assert features\_1 == features\_2  *# Must be identical*

\`\`\`

\### **Deterministic Model Training**

**\*\*Requirement:\*\*** Same training data + same hyperparams = identical model

**\*\*Implementation:\*\***

\- Fixed random\_state in LightGBMClassifier

\- Deterministic feature order

\- Deterministic data ordering

\- No randomization in training

**\*\*Verification:\*\***

\`\`\`python

model1 = train(X, y, seed=42)

model2 = train(X, y, seed=42)

assert model1.predict(X\_test) == model2.predict(X\_test)  *# Identical*

\`\`\`

\### **Scoring Reproducibility**

**\*\*Requirement:\*\*** Same model + same features = identical risk\_score

**\*\*Implementation:\*\***

\- LightGBM predict\_proba is deterministic

\- Feature normalization is deterministic

\- Decision thresholds are fixed

\- No online learning during simulation

**\*\*Verification:\*\***

\`\`\`python

score\_1 = model.predict\_proba(features)

score\_2 = model.predict\_proba(features)

assert score\_1 == score\_2  *# Must be identical*

\`\`\`

\### **Audit Trail**

**\*\*For each detection:\*\***

\- Record model version used

\- Record features used

\- Record risk\_score computed

\- Record decision made

\- Record ground\_truth (post-simulation)

\- Compute accuracy

\---

\## **Out-of-Scope Functionality**

❌ **\*\*Blue Team does NOT:\*\***

\- Decide attack success (that's Evaluation Engine)

\- Compute fitness scores (that's Evaluation Engine)

\- Generate attacks (that's Red Team)

\- Mutate genomes (that's Evolution Engine)

\- Train on future events (only historical + current)

\- Receive attack information during live scoring

\- Implement online learning during simulation

\- Adjust decisions based on Red Team strategy

\- Predict attack success probability

\- Manage transaction execution

\- Persist transactions

\- Orchestrate simulation

\---

\## **Key Architectural Distinctions**

\### **Blue Team vs. Red Team**

\- **\*\*Red Team\*\***: Generates attacks, orchestrates campaigns

\- **\*\*Blue Team\*\***: Detects attacks, learns from misses

\### **Real-Time Scoring vs. Between-Simulation Learning**

\- **\*\*Real-Time\*\***: Scored without ground\_truth, decision immediate

\- **\*\*Between-Simulation\*\***: Retrains on labeled misses, improved model for next sim

\### **Detection vs. Evaluation**

\- **\*\*Detection\*\***: Per-transaction decision during simulation

\- **\*\*Evaluation\*\***: Accuracy assessment post-simulation (comparing decisions to ground\_truth)

\### **Held-Out vs. Training**

\- **\*\*Training Set\*\***: Used to fit model

\- **\*\*Held-Out Test Set\*\***: NEVER used for training, only final evaluation

\---

\## **Summary**

The Blue Team is a fraud detection system that scores transactions in real-time using a trained LightGBM model, makes allow/review/block decisions, and learns between simulations from missed attacks. It observes only realistic fraud detection information (no ground\_truth or attack details), maintains full reproducibility, and supports incremental improvement through cumulative learning. The design separates real-time detection from between-simulation learning and enforces a held-out test set to measure true generalization to held-out transaction instances.