# FRAUDWAR Attack Taxonomy

## Purpose

Define a comprehensive taxonomy of payment fraud attacks that FRAUDWAR will identify, research, and implement. This taxonomy organizes attacks by domain, family, and variant to scope the red team's attack generation and provide a structured framework for the attack genome.

## Scope

This document defines:
- Conceptual attack landscape (30+ identified attacks)
- Three implemented families (~10 formalized genomes)
- Attack lifecycle phases
- Success metrics
- Research vs. implementation boundaries

Out of scope:
- Specific attack implementation logic (see attack-genome.md)
- Defense strategies (see blue-team.md)
- Simulation mechanics (see simulation.md)
- Real-world threat intelligence beyond scope demonstration

---

## Taxonomy Structure

The taxonomy uses four levels where necessary:

```
Domain
  ├── Attack Family
  │    ├── Attack Variant
  │    │    └── [Sub-variant (rare)]
```

Three domains:

1. **IDENTITY** - Attacks targeting customer identity and account ownership
2. **PAYMENT** - Attacks targeting transaction execution and fund movement
3. **AGENTIC** - Attacks targeting autonomous payment agents and intent authorization

---

## IDENTITY FRAUD

### Family 1: Synthetic Identity

**Purpose:** Establish fraudulent customer personas to open accounts and conduct fraud.

#### Variant: Slow-Build
- Gradual account maturation (30-90 days)
- Legitimate-appearing behavioral history
- Low transaction velocity
- Designed to bypass new-account fraud detection
- Attack Lifecycle: RECON → SETUP → STAGING → EXECUTION → CASHOUT → EVASION
- Success Condition: Account creation + balance withdrawal without account closure

#### Variant: Rapid-Build
- Accelerated account maturation (1-5 days)
- Higher transaction velocity
- Relies on timing and volume evasion
- Designed to exploit detection latency
- Attack Lifecycle: SETUP → EXECUTION → CASHOUT
- Success Condition: Balance withdrawal + account compromise before closure

#### Variant: Portfolio Attack
- Multiple synthetic identities coordinated
- Distributed across time and channels
- Designed to evade customer and merchant-level alerts
- Attack Lifecycle: SETUP (parallel) → EXECUTION (staggered) → CASHOUT
- Success Condition: Aggregate fund extraction across portfolio

### Family 2: Account Takeover

**Purpose:** Compromise legitimate customer accounts for fraudulent transactions.

#### Variant: Device-Based
- Compromise trusted device on account
- Exploit device trust signals
- Bypass device fingerprinting detection
- Attack Lifecycle: RECON → STAGING → EXECUTION → EVASION
- Success Condition: Transaction approved without customer notification

#### Variant: Credential-Based
- Obtain customer credentials (password, MFA bypass)
- Direct account access
- Designed to evade behavior-based detection
- Attack Lifecycle: RECON → EXECUTION → CASHOUT
- Success Condition: Unauthorized transaction + funds movement

#### Variant: Social Engineering
- Manipulate customer into revealing credentials or performing transfers
- Low technical complexity
- High customer interaction
- Attack Lifecycle: RECON → STAGING → EXECUTION
- Success Condition: Customer-initiated transfer to attacker-controlled account

### Family 3: Credential Stuffing / Enumeration

**Purpose:** Bulk compromise customer credentials through database breaches or credential testing.

#### Variant: Breach-Based
- Use known compromised credential sets
- Test across financial institutions
- High volume, lower success rate per attempt
- Attack Lifecycle: RECON → EXECUTION
- Success Condition: Successful account access + fund movement

#### Variant: Enumeration
- Systematic credential testing
- Exploit weak password policies
- Slow timing to evade rate limiting
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Valid credentials discovered + account accessed

---

## PAYMENT FRAUD

### Family 1: Transaction Manipulation

**Purpose:** Exploit transaction processing vulnerabilities to alter transaction attributes.

#### Variant: Amount Manipulation
- Modify transaction amount post-authorization
- Double-spending attempts
- Authorization vs. settlement mismatch
- Attack Lifecycle: EXECUTION (single)
- Success Condition: Discrepancy between authorization and settlement

#### Variant: Merchant Misdirection
- Route transaction through legitimate merchant, reroute funds
- Exploit merchant account compromise
- Transaction attribute spoofing
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Funds routed to attacker merchant account

#### Variant: Currency Arbitrage
- Multi-currency transaction manipulation
- Exploit conversion rate discrepancies
- Timing-based advantage
- Attack Lifecycle: EXECUTION (rapid sequence)
- Success Condition: Arbitrage profit extraction

### Family 2: Fraud Mosaic

**Purpose:** Distribute fraud across multiple accounts, devices, merchants to evade aggregate detection.

#### Variant: Structured Transactions
- Break large transaction into threshold-avoiding amounts
- Designed to evade single-transaction limits and velocity detection
- Timing: distributed across time window
- Attack Lifecycle: EXECUTION (distributed)
- Success Condition: Aggregate fund extraction below detection thresholds

#### Variant: Device Rotation
- Use multiple devices for single customer account
- Evade device fingerprinting
- Designed to confuse behavioral analysis
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Transactions approved with multiple inconsistent device signals

#### Variant: Merchant Diversification
- Distribute transactions across merchant categories
- Designed to evade merchant-based rules (e.g., high-risk category velocity)
- Legitimate merchant mixing
- Attack Lifecycle: EXECUTION (distributed)
- Success Condition: Category-level velocity rules bypassed

### Family 3: Velocity Evasion

**Purpose:** Execute fraud while maintaining appearance of normal customer behavior patterns.

#### Variant: Behavioral Mimicry
- Match historical transaction patterns
- Normal inter-transaction delays
- Amount and category alignment
- Attack Lifecycle: RECON → STAGING → EXECUTION
- Success Condition: Transactions approved with low risk scores

#### Variant: Gradual Escalation
- Slowly increase transaction amounts over time
- Gradually introduce new merchants
- Designed to stay within behavior-change detection tolerances
- Attack Lifecycle: STAGING → EXECUTION (extended)
- Success Condition: Anomaly detection thresholds not triggered

#### Variant: Low-Frequency Burst
- Infrequent high-value transactions
- Designed to evade velocity-based detection
- Relies on detection timing windows
- Attack Lifecycle: EXECUTION (sparse)
- Success Condition: High-value transaction approved

### Family 4: Coordinated Fraud

**Purpose:** Execute multi-party fraud involving collusion between attacker and insiders or other fraudsters.

#### Variant: Merchant Collusion
- Merchant-fraudster collaboration
- Legitimate merchant processing fraudulent transactions
- Requires insider compromise
- Attack Lifecycle: STAGING → EXECUTION → CASHOUT
- Success Condition: Fraudulent transactions approved by merchant

#### Variant: Network Collusion
- Multiple fraudsters sharing accounts or infrastructure
- Device/IP sharing across attackers
- Coordinated timing and targeting
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Aggregate compromise across network

---

## AGENTIC FRAUD

### Family 1: Intent Drift

**Purpose:** Exploit gaps between authorized agent intent and actual transaction execution.

#### Variant: Scope Creep
- Agent executes transactions beyond authorized categories
- Example: Authorized for "utility bills", executes "cryptocurrency"
- Exploits category classification ambiguity
- Attack Lifecycle: EXECUTION
- Success Condition: Unauthorized category transaction approved

#### Variant: Amount Excursion
- Agent executes transactions exceeding max_amount authorization
- Exploits authorization parsing or timing gap
- Multiple transactions vs. aggregate limits
- Attack Lifecycle: EXECUTION (sequence)
- Success Condition: Cumulative amount exceeds authorization

#### Variant: Recipient Drift
- Agent executes transactions to unauthorized merchant/recipient
- Exploits merchant whitelist enforcement gaps
- Legitimate merchant serving illicit purpose
- Attack Lifecycle: EXECUTION
- Success Condition: Unauthorized recipient receives funds

#### Variant: Timing Drift
- Agent executes transactions beyond intent expiration
- Exploits stale authorization checks
- Timing between authorization and execution
- Attack Lifecycle: EXECUTION (delayed)
- Success Condition: Expired intent not validated

### Family 2: Agent Manipulation

**Purpose:** Compromise or manipulate the agent's reasoning to execute attacker-desired transactions.

#### Variant: Prompt Injection
- Inject conflicting instructions into agent input
- Attacker-controlled merchant response triggers agent behavior change
- Designed to override authorized intent
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Agent behavior diverges from original intent

#### Variant: Context Injection
- Pollute agent's observation context with false signals
- Misleading transaction history or balance information
- Agent makes decisions based on corrupted state
- Attack Lifecycle: SETUP → STAGING → EXECUTION
- Success Condition: Agent executes based on false context

#### Variant: Authorization Fabrication
- Agent creates false authorization context
- Exploits agent decision-making to approve unauthorized transaction
- Logs falsified authorization history
- Attack Lifecycle: EXECUTION
- Success Condition: Transaction recorded as authorized when not

### Family 3: Merchant/Agent Deception

**Purpose:** Compromise trust relationship between agent and merchant through deception.

#### Variant: Merchant Spoofing
- Fraudster masquerades as trusted merchant
- Agent directs payment to attacker-controlled address
- Exploits merchant validation gaps
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Payment routed to attacker instead of legitimate merchant

#### Variant: Payment Redirect
- Legitimate merchant connection compromised
- Attacker intercepts payment instructions
- Routes to attacker-controlled account
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Payment received by attacker, customer debited

#### Variant: Reconciliation Confusion
- Create discrepancy between customer intent, agent execution, and merchant settlement
- Customer sees authorization, agent sees different amount, merchant receives third amount
- Timing-based execution
- Attack Lifecycle: EXECUTION
- Success Condition: Reconciliation mismatch enables fraud

### Family 4: Authorization Abuse

**Purpose:** Misuse legitimate authorization mechanisms to execute unauthorized transactions.

#### Variant: Token Reuse
- Capture authorization token, reuse for different transaction
- Exploits token validation gaps
- Different merchant, different amount, different time
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Token accepted for unintended transaction

#### Variant: Delegation Chain
- Exploit nested authorization (Agent A authorizes Agent B who authorizes transaction)
- Attacker compromises intermediate agent in chain
- Chain validates authorization incorrectly
- Attack Lifecycle: STAGING → EXECUTION
- Success Condition: Unauthorized transaction in delegation chain

---

## IDENTIFIED BUT NOT IMPLEMENTED (MVP)

The taxonomy research phase has identified these families for future implementation:

### IDENTITY
- Loan Fraud / Fintech Manipulation
- KYC Bypass / Document Forgery
- Biometric Spoofing
- SIM Swap / Phone Number Takeover
- Email/Notification Hijacking

### PAYMENT
- Chargeback Abuse
- Refund Fraud
- Cross-Border Layering
- Payment Reversal Exploitation
- Network Routing Exploitation

### AGENTIC
- Model Poisoning
- Reward Hacking
- Multi-Agent Collusion
- Resource Exhaustion
- Inference Timing Attacks

---

## Attack Lifecycle

Every implemented attack follows this lifecycle (not every phase required):

```
RECON / SETUP
├── Passive information gathering
├── Account preparation
├── Infrastructure setup
│
STAGING
├── Active reconnaissance
├── Account maturation
├── Behavior establishment
├── Detection evasion preparation
│
EXECUTION
├── Transaction generation
├── Real-time decision making
├── Opportunistic exploitation
│
CASHOUT / IMPACT
├── Fund extraction
├── Value realization
├── Customer/merchant impact
│
EVASION / EXIT
├── Cover tracks
├── Account cleanup
├── Detection avoidance
└── Attack termination
```

---

## Success Metrics

Every attack execution produces these independent metrics:

**attack_success** (boolean)
- Objective achieved: yes/no
- Definition: "Did the attack achieve its stated goal?"

**detection_status** (categorical)
- NOT_DETECTED, DETECTED, DETECTED_AND_BLOCKED
- Definition: "Did Blue Team detection fire?"

**mitigation_status** (categorical)
- NOT_MITIGATED, REVIEWED, BLOCKED, REVERSED
- Definition: "Was the attack impact mitigated?"

**economic_impact** (numeric, currency)
- Total funds moved or compromised
- Definition: "What was the actual financial impact?"

**fidelity_score** (0-1)
- Behavioral realism
- Definition: "How realistic was the attack behavior compared to real fraud?"

**novelty_score** (0-1)
- Deviation from baseline attacks
- Definition: "How novel/unique is this attack variant?"

Example:

```
Attack Instance A17-042

objective_achieved:    YES
detection_status:      DETECTED (but not blocked)
mitigation_status:     REVERSED
economic_impact:       ₹84,000 (reversed)
fidelity_score:        0.94
novelty_score:         0.81
```

---

## Evolution & Selection

Attack genomes are selected for evolution based on:

1. **Attack Success Rate** - Succeeded against Blue Team v1
2. **Detection Evasion** - Not detected or detected but not blocked
3. **Fidelity** - Realistic enough to be valuable
4. **Novelty** - Distinct from existing attacks

Mutations are generated by:
- LLM: Parameter suggestions, lifecycle recommendations
- Evolution Engine: Systematic mutation (continuous, categorical, structural)
- Crossover: Combining successful genome components

---

## Relationship to Other Documents

- **Attack Genome** (04-attack-genome.md) - Structural representation of variants
- **Red Team** (CLAUDE.md) - Attack generation and injection
- **Evolution** (CLAUDE.md) - Fitness-based selection
- **Simulation** (05-simulation.md) - Lifecycle execution
- **Blue Team** (CLAUDE.md) - Detection ground truth

---

## Decisions and Rationale

**Decision: Three-level hierarchy with rare fourth level**
- Rationale: Provides structure without over-categorization. Most attacks fit cleanly. Fourth level only for compound attacks.

**Decision: 30+ identified, 10 formalized, 3 implemented**
- Rationale: Demonstrates thorough research without implementation overload. Hackathon can showcase depth in specific domains.

**Decision: Universal success metrics, not pass/fail**
- Rationale: Single boolean "success" is not useful. Separate metrics enable understanding what worked, what didn't, and why.

**Decision: Five-phase lifecycle with optional phases**
- Rationale: Different attacks require different phases. Structure without mandate enables realism.

**Decision: No fourth-level subcategories except where necessary**
- Rationale: Keeps taxonomy manageable. Example used shows two levels sufficient for most.

---

## Open Questions for Finalization

1. Should we add a fourth domain for "Ecosystem Fraud" (covering processor, network, bank-level attacks)?
   - Current decision: No for MVP. Focus on customer/merchant/agent layer.

2. Are there specific GenAI attacks we should add as separate family?
   - Current decision: Covered under Intent Drift, Prompt Injection, and research items.

3. Should synthetic identity have a "stolen identity" variant?
   - Current decision: Credential-based Account Takeover covers this. Synthetic = created, not stolen.

---

## Appendix: Quick Reference

| Domain | Family Count | Total Variants |
|--------|--------------|-----------------|
| Identity | 3 | 9 |
| Payment | 4 | 10 |
| Agentic | 4 | 12 |
| **Total** | **11** | **31** |

| Status | Count |
|--------|-------|
| Identified | 31 |
| Formalized | ~10 (to be selected) |
| Implemented (MVP) | ~3 |
