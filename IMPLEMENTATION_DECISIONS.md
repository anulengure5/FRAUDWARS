# FRAUDWAR: Remaining Implementation Decisions & Unresolved Ambiguities

**Status:** Design Phase Complete - Ready for Implementation Planning  
**Date:** 2026-08-18

---

## Remaining Implementation Decisions

These decisions are acceptable to make during implementation phase (not blocking).

### Tier 1: High Priority (Should resolve before coding)

#### 1.1 Database Transaction Semantics
**Specification Gap:** Design does not specify database-level consistency strategy

**Decision Required:**
- Pessimistic locking (lock records before update) or Optimistic locking (version checks)?
- Transaction isolation level (SERIALIZABLE, REPEATABLE READ, etc.)?
- Rollback strategy for failed transactions?
- Crash recovery and log durability?

**Impact:** Medium - Affects correctness under concurrent writes  
**When Needed:** Before database schema implementation  
**Current Spec:** None (marked out-of-scope for design)  
**Recommendation:** Specify before starting Payment World implementation

---

#### 1.2 Offline Training Pipeline Details
**Specification Gap:** Design defines training responsibilities but not execution details

**Decision Required:**
- Exact CTGAN training steps (fit on features, hyperparameters)?
- Data preprocessing for CTGAN input?
- Model evaluation criteria (when is model "good enough")?
- How to handle edge cases (insufficient data, convergence failure)?
- Where does training code live (separate script, CLI, library)?

**Impact:** Medium - Affects data quality and reproducibility  
**When Needed:** Before first CTGAN v1 generation  
**Current Spec:** High-level responsibilities defined, details deferred  
**Recommendation:** Document pipeline before implementation starts

---

#### 1.3 Baseline Generation & Customer Profile Creation
**Specification Gap:** Design mentions baseline but doesn't fully specify generation algorithm

**Decision Required:**
- Exact algorithm for generating customer profiles?
- How to ensure profiles are realistic but diverse?
- Seeding strategy for reproducibility?
- How many baseline transactions sufficient (~20,000)?
- Validation criteria for generated baseline data?

**Impact:** High - Affects Blue Team training data quality  
**When Needed:** Before Blue Team model creation  
**Current Spec:** Partial (generator class skeleton in doc 10)  
**Recommendation:** Specify complete algorithm before implementation

---

### Tier 2: Medium Priority (Can resolve during implementation)

#### 2.1 LLM Prompt Template & Validation
**Specification Gap:** Design describes LLM integration but not prompt details

**Decision Required:**
- Exact prompt template for genome mutation suggestions?
- What constitutes "valid" suggestion (bounds, consistency checks)?
- How to rank multiple suggestions?
- Timeout/failure handling if LLM unavailable?
- Cost/latency expectations?

**Impact:** Low - LLM is optional enhancement  
**When Needed:** Before LLM integration phase  
**Current Spec:** High-level description only  
**Recommendation:** Implement deterministic mutations first, add LLM later

---

#### 2.2 Concurrent Attack Simulations
**Specification Gap:** Design allows `num_concurrent > 1` but doesn't specify interactions

**Decision Required:**
- Are attacks in same shared Payment World (compete for balance)?
- Separate virtual worlds (independent simulations)?
- Hybrid approach (shared entities, separate transactions)?
- Transaction ordering with concurrent attacks?
- Detection interactions (does one attack's detection affect another)?

**Impact:** Medium - Affects simulation behavior  
**When Needed:** Before allowing concurrent attacks  
**Current Spec:** None (single simulation assumed in examples)  
**Recommendation:** MVP single-attack-per-simulation, plan concurrent for later

---

#### 2.3 Blue Team Hyperparameter Values
**Specification Gap:** Design specifies architecture but not concrete hyperparameter values

**Decision Required:**
- Exact LightGBM parameters (num_leaves, learning_rate, num_boosting_rounds)?
- Feature selection/importance threshold?
- Detection thresholds (0.60 REVIEW, 0.80 BLOCK) - are these tunable?
- Any adaptive thresholds based on model performance?

**Impact:** Low - Can be tuned empirically  
**When Needed:** Before model training  
**Current Spec:** "Fixed hyperparameters (no tuning)" specified  
**Recommendation:** Use reasonable defaults, tune post-MVP if needed

---

#### 2.4 Edge Cases in Constraint Application
**Specification Gap:** Generation algorithm describes normal cases, not edge cases

**Decision Required:**
- What if `amount_profile=GRADUAL` but time window too short?
- Device reuse conflicts with IP reuse constraints?
- Amount exceeds account balance?
- Merchant category unavailable in target account's history?
- Velocity constraints incompatible with time window?

**Impact:** Low - Can be handled with sensible fallbacks  
**When Needed:** During Generation Engine implementation  
**Current Spec:** Constraint precedence defined, edge cases not  
**Recommendation:** Document fallback strategy during implementation

---

### Tier 3: Low Priority (Can decide flexibly during implementation)

#### 3.1 Model Versioning Format
**Specification Gap:** Design mentions "version increment" but not version scheme

**Decision Required:**
- Sequential (v1, v2, v3...) or semantic (1.0.0, 1.1.0...)?
- For both Blue Team and Generative models?
- Should versions include metadata (timestamp, training data version)?

**Impact:** Low - Purely organizational  
**Recommendation:** Sequential is simpler (v1, v2, v3...)

---

#### 3.2 CTGAN vs. SDV Trade-offs
**Specification Gap:** Design uses CTGAN, mentions SDV as alternative, but no comparison

**Decision Required:**
- When would you switch from CTGAN to SDV?
- What features/performance differ?
- Migration path if needed?

**Impact:** Low - Modularity already planned  
**Recommendation:** Start with CTGAN (simpler), revisit if issues arise

---

#### 3.3 Performance/Scalability Assumptions
**Specification Gap:** Design doesn't specify performance targets

**Decision Required:**
- Target transactions/second?
- Typical simulation duration (hours, days)?
- Number of concurrent simulations?
- Blue Team detection latency acceptable range?

**Impact:** Low - Can be decided post-MVP  
**Recommendation:** Design for correctness first, optimize later

---

#### 3.4 Error Handling Strategy
**Specification Gap:** Design describes failure cases but not complete recovery

**Decision Required:**
- On CTGAN failure, use fallback generator?
- On Blue Team crash, what happens to transactions in flight?
- Partial simulation recovery (resume from checkpoint)?
- Incomplete event log handling?

**Impact:** Low - MVP can have limited error handling  
**Recommendation:** Implement basic error handling, improve during hardening phase

---

## Unresolved Ambiguities

These are minor gaps that won't block implementation but could cause confusion.

### Ambiguity A1: Reference Fraud Curation Criteria

**Specification:** "~2000 hand-curated fraud examples"

**Question:** What exactly makes a fraud example suitable for training?
- Real fraud vs. synthetic fraud?
- Which fraud types (identity, payment, both)?
- Geographic coverage requirements?
- Temporal coverage (recent vs. historical)?

**Current Guidance:** None specific  
**Impact:** Low - Data science decision  
**Recommendation:** Document criteria before bootstrap phase

---

### Ambiguity A2: Baseline Transaction Authenticity

**Specification:** Baseline transactions are "simulation-generated customer behavior"

**Question:** How authentic should baseline be?
- Should it match real-world statistics?
- Or just be "credible enough" for comparison?
- Validation against real fraud/legitimate data?

**Current Guidance:** None specific  
**Impact:** Low - Can tune empirically  
**Recommendation:** Generate conservatively (simple profiles), improve if needed

---

### Ambiguity A3: Fidelity Score Interpretation

**Specification:** Fidelity score ∈ [0, 1], with ranges:
- High: 0.75+
- Moderate: 0.50-0.74
- Low: <0.50

**Question:** How were these thresholds chosen?
- What's the theoretical basis?
- Should they be tuned empirically?
- Are they per-dimension or aggregate only?

**Current Guidance:** Thresholds defined, rationale not detailed  
**Impact:** Low - Can be adjusted based on results  
**Recommendation:** Use as-specified for MVP, tune if results unsatisfactory

---

### Ambiguity A4: Novelty Score Clamping

**Specification:** Novelty score capped at 0.95

**Question:** Why 0.95 instead of 1.0?
- Ensures diversity isn't incentivized to maximum?
- Prevents mutations from dominating fitness?
- Arbitrary choice?

**Current Guidance:** Not explained  
**Impact:** Low - Minor tuning knob  
**Recommendation:** Use as-specified, revisit if convergence issues arise

---

### Ambiguity A5: Generational Convergence Criteria

**Specification:** "Stop if <2% fitness improvement over 3 generations OR max 5 generations"

**Question:** How were these numbers chosen?
- Sensitivity analysis done?
- Will they work across all attack types?
- Should they be adaptive?

**Current Guidance:** Specific values provided, rationale not  
**Impact:** Low - Can be tuned empirically  
**Recommendation:** Use as-specified for MVP, optimize based on results

---

### Ambiguity A6: Attack Success Definition

**Specification:** `attack_success = funds_moved / funds_target`

**Question:** What if funds_target = 0 (no money objective)?
- Special case handling?
- Should all attacks have explicit funding goal?

**Current Guidance:** Fallback to 0 if funds_target > 0 else 0  
**Impact:** Very Low - Edge case  
**Recommendation:** Document edge case handling during implementation

---

### Ambiguity A7: Blue Team Retraining Frequency

**Specification:** "Between simulations" but not exact timing

**Question:** Retrain after every simulation?
- Only if F1 improved?
- Only every N simulations?
- How long should retraining take?

**Current Guidance:** After each simulation implied  
**Impact:** Low - Performance tuning  
**Recommendation:** Retrain after every simulation for MVP

---

### Ambiguity A8: Held-Out Test Set Stratification

**Specification:** "Reserve 10% of bootstrap fraud, 20% of sim attacks"

**Question:** How exactly to stratify?
- Random 10%?
- Stratified by attack type?
- Stratified by outcome (detected vs. evaded)?
- Time-based splits?

**Current Guidance:** Fractions specified, strategy not  
**Impact:** Low - Standard ML practice  
**Recommendation:** Use stratification by attack type (IDENTITY, PAYMENT, AGENTIC)

---

## Summary Table

### Implementation Decisions by Priority

| # | Decision | Priority | Impact | When | Resolution |
|---|----------|----------|--------|------|-----------|
| 1.1 | DB transaction semantics | High | Medium | Before schema | Specify now |
| 1.2 | Training pipeline details | High | Medium | Before CTGAN | Specify now |
| 1.3 | Baseline generation algo | High | High | Before models | Specify now |
| 2.1 | LLM prompts | Medium | Low | Later | Defer |
| 2.2 | Concurrent simulations | Medium | Medium | Later | MVP single only |
| 2.3 | Blue Team hyperparams | Medium | Low | During training | Use defaults |
| 2.4 | Constraint edge cases | Medium | Low | During coding | Handle flexibly |
| 3.1 | Version format | Low | Low | Anytime | Simple sequential |
| 3.2 | CTGAN vs SDV | Low | Low | Post-MVP | Stay with CTGAN |
| 3.3 | Performance targets | Low | Low | Post-MVP | Decide later |
| 3.4 | Error handling | Low | Low | Hardening | Basic for MVP |

### Ambiguities by Impact

| # | Ambiguity | Impact | Guidance |
|---|-----------|--------|----------|
| A1 | Fraud curation criteria | Low | Document before curation |
| A2 | Baseline authenticity | Low | Simple profiles, tune if needed |
| A3 | Fidelity thresholds | Low | Use as-specified |
| A4 | Novelty clamping | Very Low | Use as-specified |
| A5 | Convergence criteria | Low | Use as-specified |
| A6 | Zero funds edge case | Very Low | Document fallback |
| A7 | Retraining frequency | Low | After each simulation |
| A8 | Held-out stratification | Low | Stratify by attack type |

---

## Recommendations

### Before Implementation Starts

✅ **Resolve (from Tier 1):**
1. Database transaction semantics (pessimistic/optimistic locking)
2. Offline training pipeline detailed steps
3. Baseline generation complete algorithm

✅ **Document (from Ambiguities):**
1. Reference fraud curation criteria
2. Held-out test set stratification strategy
3. Blue Team model versioning scheme

### During Implementation

✅ **Can Defer (from Tier 2 & 3):**
1. LLM prompt templates (do after deterministic mutations work)
2. Concurrent simulations (MVP single-attack, plan for v2)
3. Performance optimization (tune post-MVP)
4. Hyperparameter tuning (use defaults initially)
5. Advanced error handling (basic version for MVP)

---

## Final Status

**Architecture:** ✅ Frozen (no changes needed)  
**Specification Gaps:** ✅ Acceptable (all non-blocking)  
**Implementation Blocking Issues:** ✅ NONE  
**Recommended Next Step:** ✅ Implementation Planning Phase

---

## Appendix: Quick Reference

### Must-Decide-Now Questions
1. Database locking strategy?
2. Training pipeline algorithm?
3. Baseline generation approach?

### Should-Decide-Soon Questions
4. LLM integration approach (or skip for MVP)?
5. Concurrent simulation support (or single for MVP)?
6. Blue Team hyperparameter values?

### Can-Decide-Later Questions
7. CTGAN vs. SDV comparison?
8. Performance optimization targets?
9. Advanced error recovery?
10. Version numbering scheme?

---

*For detailed rationale on each decision, see CLEANUP_SUMMARY.md and CONSISTENCY_VERIFICATION_UPDATED.md*
